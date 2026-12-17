# Kafka Connect & Topics

A Kafka cluster installed by chango can also run **Kafka Connect**, with its
plugins managed from the console — including Debezium, which ships in the chango
bundle. The same screen lists, creates and deletes **topics**.

## One Connect cluster per Kafka cluster

Connect is a fourth role on an existing Kafka cluster, alongside the KRaft
`controller`, `broker` and `registry`. It is not a separate component, and there is no second
Connect cluster to create.

That is a design decision rather than a simplification. A Connect cluster is
identified by its `group.id` and by three internal topics — `config.storage.topic`,
`offset.storage.topic`, `status.storage.topic`. Two Connect clusters on one Kafka
that share any of them overwrite each other's connector configurations, with no
error at either end. Deriving all four from the Kafka cluster id removes the
question instead of asking an operator to get it right:

```
group.id              = connect-<kafkaClusterId>
config.storage.topic  = connect-configs-<kafkaClusterId>
offset.storage.topic  = connect-offsets-<kafkaClusterId>
status.storage.topic  = connect-status-<kafkaClusterId>
```

These are provisioner-owned and cannot be edited.

Install several Kafka clusters and each gets its own Connect, bound to its own
brokers. Adding nodes adds **workers** to that one Connect cluster; connector
tasks spread across them.

!!! note "No separate download"
    `connect-distributed` ships inside the Apache Kafka distribution, so a Connect
    worker installs from the same tarball as a broker. Nothing extra is fetched.

### Ports

Connect's REST port comes from the existing **`kafka-broker` band**, not a band of
its own. Connect belongs to one Kafka cluster, so keeping its port in the same
200-wide window as that cluster's brokers means one firewall rule per Kafka
cluster rather than one per role. Widening
`chango.component.port.kafka-broker.range` widens it for Connect too — that
coupling is intended. See [Port Allocator](port-allocator.md).

### Converters

When the Kafka cluster has a Schema Registry, Connect defaults to Avro against it.
Without one it defaults to JSON with schemas off. Either can be overridden per
connector.

**The Avro converter is installed for you**, as a plugin named
`confluent-avro-converter`. It has to be: `io.confluent.connect.avro.AvroConverter`
is not in the Apache Kafka distribution a Connect worker installs from — it ships
only inside the Confluent Community package, under `share/java/kafka-serde-tools`.
A worker instantiates its key and value converters while starting up, so
configuring Avro without those jars produces a worker that does not come up at
all, and the reason is a `ClassNotFoundException` several screens into a log.

The whole `kafka-serde-tools` directory goes in rather than a hand-picked subset.
The converter's transitive dependencies are not declared anywhere readable, and
three jars that happen to work today are how a converter starts failing on a
schema shape nobody tested.

It is a plugin like any other, which is the point: it goes through the same store,
so a worker added later gets it the same way it gets Debezium.

The Confluent package stores most of those jars as **tar links** to a shared
directory, and a few under names longer than the 100 bytes a plain tar header
holds. Extraction follows the links and reads the long-name records (GNU and
pax), so the plugin holds every jar of `kafka-serde-tools` 8.2.0. If a converter in the
plugin store is incomplete (a connector on the default Avro converter fails its task
with `NoClassDefFoundError`), clicking **Install bundled Debezium** once detects it
and installs the converter again; restart the failed tasks afterwards.

## Plugins

**The master holds the authoritative copy; the workers get pushed copies.**

Pushing an upload straight at the workers and keeping nothing is the obvious
design, and it breaks on the first scale-out: a worker added later installs from
the Kafka package with none of the plugins the others picked up since, so
connectors run until a task happens to land on it and then fail with a missing
connector class. Keeping the set on the master makes a scale-out a replay of it.

```
master:  <base.data.dir>/master/connect-plugins/<kafkaClusterId>/<pluginId>/
worker:  <installPath>/plugins/<pluginId>/        ← plugin.path points at the parent
```

Each plugin gets **its own directory**, which is not cosmetic: Connect gives every
directory under `plugin.path` its own classloader. Flattening two connectors into
one directory is how a dependency clash becomes a `NoSuchMethodError` that neither
connector produces on its own.

### Adding Connect to a running cluster does not start it

Installing the role leaves every worker `INSTALLED`. The REST port stays shut
until you ask for a bring-up:

```bash
curl -X POST "http://master:8080/admin/api/kafka/<id>/connect/restart" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{}'
#   {"status":"ok","started":2,"restarted":0}
```

The call starts workers that are down and restarts the ones that are up; the
counts in the response are what it actually did.

Two plugin listings exist and they answer different questions. `GET
…/connect/plugins` is **the archive chango holds** — it answers even when no
worker is running. The worker's own `/connector-plugins` is **what was
loaded**. Judging "the connector is installed" from the first one is how an
unstarted Connect cluster looks healthy.

### Installing or removing restarts the workers

Connect scans `plugin.path` **once, at startup**. A plugin copied to a running
worker is on disk and invisible — which looks exactly like the upload having
failed. chango therefore restarts every Connect worker after a plugin changes,
and the console says so before you click.

The brokers are not involved; only the Connect workers restart.

### Bundled Debezium

Debezium **3.5.2.Final** ships in the chango bundle, for MySQL, PostgreSQL,
SQL Server, MongoDB and Oracle. One click installs it with no internet access — the
deployments that most need change data capture are the air-gapped ones, and
Confluent Hub is not reachable from them.

The version is pinned to the one Ontul's flow embeds (`debezium-embedded
3.5.2.Final`), so a CDC pipeline assembled through chango's Connect and one
assembled inside Ontul produce the same records. A different connector version
would not fail; it would quietly change the envelope, which is worse.

It installs with the Connect role when *Install the bundled Debezium connectors*
is left ticked, and afterwards from the Plugins tab:

```bash
# all five
curl -X POST "http://master:8080/admin/api/kafka/<id>/connect/plugins/default" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{}'

# or name the ones you want
… -d '{"connectors":["postgres","mysql"]}'
```

The Oracle connector reads changes through LogMiner, its default. Preparing the source database is the DBA's
work, not chango's — `ARCHIVELOG` mode, supplemental logging and a LogMiner user,
as in the Debezium 3.5 Oracle connector's *Setting up Oracle*. Connect connects to the database when a
connector is saved, so an unreachable one is refused with Connect's own reason
(`Connector configuration is invalid … Unable to connect: Failed to resolve Oracle
database version`) and no connector is created. A cluster whose Connect role was
installed before Oracle joined the bundle gets it from **Install bundled Debezium**.

### Uploading your own

The console accepts a `.zip`, a `.tar.gz` or a bare `.jar`. The archive is
unpacked on the master, checked to contain at least one jar, and pushed to every
worker.

```bash
curl -X POST "http://master:8080/admin/api/kafka/<id>/connect/plugins?pluginId=my-connector" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/octet-stream' \
  --data-binary @my-connector-1.0.0.zip
```

`name` and `version` may be passed as query parameters too; they are recorded
with the plugin and shown in the console. `pluginId` is required, because it is
the directory name on every worker and therefore the identity chango replays on a
scale-out.

A wrapper directory inside the archive is collapsed: Connect looks exactly one
level under `plugin.path`, and a plugin nested one deeper is simply not found —
reported as a connector class that does not exist.

A bare jar is accepted as a jar and not unpacked. A jar *is* a zip, so an unpacker
that trusts the magic bytes turns one into a directory of class files that Connect
cannot load; the archive is checked for a jar entry inside before it is treated as
a bundle.

!!! warning "Installed is not the same as loaded"
    The Plugins tab also shows **what the workers actually loaded**, read back from
    Connect. The two lists differ exactly when something went wrong, which is when
    you are looking at them.

## Connectors

Connector configuration is **proxied to Connect and stored nowhere by chango**.
Connect keeps it in `config.storage.topic`; a second copy here would drift the
moment anything touched Connect directly — a `kafka-connect` CLI, another
console, a connector that reconfigured itself.

```
GET/POST/PUT/DELETE  /admin/api/kafka/<id>/connect/connectors[/<name>[/...]]
GET                  /admin/api/kafka/<id>/connect/connector-plugins
```

Connect's own errors pass through unchanged. They name the failing field
("Connector configuration is invalid and contains the following 1 error(s)"),
and rewrapping them in a chango error loses the part that matters.

From the console each connector row offers **pause**, **resume**, **restart**
and **delete**, plus **config** — which loads the connector's live
configuration into the editor below, so an edit starts from what is actually
running rather than from what someone pasted last.

Expanding a row shows its **tasks**: state, the worker each is assigned to, and
the failure trace when there is one. A failed task can be restarted on its own,
without disturbing the ones that are fine.

### A registered connector is not a running one

The connector and its tasks have separate states, and only the pair means the
pipeline is moving:

```
connector=RUNNING  tasks=['RUNNING']     flowing
connector=RUNNING  tasks=['FAILED']      registered, nothing flowing
connector=RUNNING  tasks=[]              tasks not assigned yet
```

The second line is the one that misleads, because registration returned 200 and
the connector row is green. A Debezium PostgreSQL source reaches it on a
least-privilege replication account: the default
`publication.autocreate.mode=filtered` makes the connector maintain the
publication itself, and PostgreSQL requires **table ownership** to do that.

```
ConnectException: Unable to update filtered publication dbz_publication
                  for "public"."orders"
```

Create the publication as the superuser and hand it over, then set the mode to
`disabled` and name it:

```sql
CREATE PUBLICATION dbz_publication FOR TABLE public.orders;
ALTER PUBLICATION dbz_publication OWNER TO cdc;
```

```json
"publication.autocreate.mode": "disabled",
"publication.name": "dbz_publication"
```

Deleting a connector does **not** drop its replication slot. The orphaned slot
holds WAL that nothing consumes, and the source database fills up:

```sql
SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn))
  FROM pg_replication_slots;
SELECT pg_drop_replication_slot('ex_orders_slot');
```

### Logs

Kafka Connect has **no per-connector log API**. Two things exist, and the
console shows both, labelled by where they came from:

| Source | Scope |
|---|---|
| The task `trace` on the status endpoint | This connector, by name — the actual failure |
| The Connect worker's log file | Every connector on that worker, interleaved |

Presenting only the worker log under a heading like "connector logs" would
leave an operator wondering why other connectors' lines are in it. Presenting
only the traces would hide everything that is not a task failure. The worker
picker defaults to a worker actually running one of this connector's tasks —
a worker running none of them has nothing to say about it.

## Topics

List, create and delete from the Kafka page.

- **Internal topics are shown and marked**, not hidden. Connect's own
  configuration lives in one, and a console that hides it cannot answer "where
  did my connector go". Deleting one is refused.
- **A replication factor above the broker count is refused**, with that fact in
  the message. Kafka's own error names the topic and not the cause, and on a
  single-broker development cluster this is the mistake people actually make.

**Size and edit (added 2026-12-17).** Each topic shows its data size, the disk it takes with all
replicas, and its message count (end offset minus start offset), with a total line; a topic being
moved shows `reassigning N`. The pencil (**`Edit`**) raises **`Partitions`** and **`Replication Factor`**;
the **`Change topic`** confirmation lists the change before **`Apply`**. Only increases are
accepted: lowering either value, a replication factor above the broker count, internal topics and the
partitions of `connect-configs-*` are refused with the reason. New replicas keep the existing order and
go first to the brokers holding fewest replicas of that topic. API:
`PATCH /admin/api/kafka/<cluster>/topics/<topic>` `{"partitions": 4, "replicationFactor": 3}`.
Timeouts are `chango.kafka.admin.request.timeout.ms` (10000), `chango.kafka.admin.api.timeout.ms` (15000),
`chango.kafka.topic.metadata.wait.ms` (30000) and `chango.kafka.topic.metadata.poll.ms` (250).

Topic operations go through the Kafka admin client from the master, not a
subprocess on a node manager. One client library is a far smaller surface than a
generic "run this command on a node" capability.

## Walkthrough

1. Install a Kafka cluster (ZK + brokers, Schema Registry optional).
2. Open the cluster → **Kafka Connect** → *Workers* → pick nodes → **Install
   Kafka Connect**. Leave *Install the bundled Debezium connectors* ticked for CDC.
3. *Plugins* — confirm the workers loaded what you installed.
4. *Connectors* — create one. For Debezium against PostgreSQL:

   ```json
   {
     "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
     "tasks.max": "1",
     "database.hostname": "pg.internal",
     "database.port": "5432",
     "database.user": "debezium",
     "database.password": "…",
     "database.dbname": "inventory",
     "topic.prefix": "inventory"
   }
   ```

5. **Topics** — the connector's topics appear as it starts emitting.

## See also

- [Port Allocator](port-allocator.md) — why Connect has no band of its own.
- [Component Lifecycle](../architecture/component-lifecycle.md) — how a role is installed, scaled and removed.
