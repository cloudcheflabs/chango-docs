# Component Catalog

Chango installs, starts, scales, and observes every component below from the same admin UI and REST API. Each component is a first-party Cloud Chef Labs product or a curated open-source engine — chango ships the package, the provisioner, the lifecycle scripts, and the admin UI page for every one of them.

## Data Engine

### Ontul
Cloud Chef Labs' unified distributed engine — batch, streaming, and SQL under one runtime, plus a built-in IAM that other layers (Trino, Spark, Flink, UI Proxy) authenticate against.

- Topology: ZooKeeper + Master + Worker, multi-instance.
- Native IAM surface — users, groups, policies, access keys. Other chango components delegate authorization to Ontul.
- Arrow Flight SQL endpoint alongside the admin REST API.

## Workflow

### kiok
Distributed workflow orchestrator with YAML, Python, and Java job definitions.

- Topology: ZooKeeper + Master + Worker.
- Web UI for job graphs, history, and audit.

## Object Storage

### ShannonStore
S3-compatible erasure-coded object storage. Multi-disk, multi-host, KMS-encrypted at rest, with a built-in admin UI and S3 protocol surface.

- Topology: ZooKeeper + API Server (N) + Data Node (N), erasure-coding `k+m` configurable per cluster.
- Used by other chango layers as the default object store target (Iceberg, Spark event log, Trino exchange manager, ItdaStream tiered storage).

## Streaming

### ItdaStream
Kafka-compatible streaming broker with S3 tiered storage — hot data on local disk, cold data offloaded to an object store (typically ShannonStore).

- Topology: ZooKeeper + Broker + Schema Registry.
- Wire-compatible with existing Kafka clients.

### Kafka (bundled open source)
Vanilla Apache Kafka 4.2 in **KRaft** mode for teams that want the upstream broker rather than ItdaStream. Provisioner shape: KRaft controllers + brokers + Schema Registry + **Kafka Connect** — no ZooKeeper.

Connect is a role of the Kafka cluster rather than a component of its own — one Connect cluster per Kafka cluster, with its plugins managed from the console and Debezium 3.5.2.Final bundled for air-gapped installs. Topics are listed, created and deleted from the same page. See [Kafka Connect & Topics](../features/kafka-connect.md).

### Schema Registry (bundled open source)
Confluent Schema Registry, used by both ItdaStream and Kafka clusters.

## Lakebase

### NeoRunBase
PostgreSQL-wire-compatible distributed database that combines OLTP + vector + full-text + graph in one SQL engine.

- Topology: ZooKeeper + Coordinator + DataNode.
- Coordinator stores its catalog in a PostgreSQL instance — chango can resolve this from a chango-installed PG (recommended) or from an external PG.
- Pgwire on the front, internal NIO between coordinator and data nodes.

### PostgreSQL (native dependency)
First-class PostgreSQL provisioner. Chango can install vanilla PostgreSQL as a managed component, stash the superuser password, and reuse the same instance for any component that needs a PG (Polaris metastore, Trino resource groups, NeoRunBase coordinator catalog).

- Installed from a Rocky 9 RPM bundle rather than a tarball, offline via `dnf`, then `initdb`'d per instance. One instance per node-manager host.
- **RPMs the host already has at an equal-or-newer version are dropped from the install set.** The bundle's dependency closure is resolved on whatever Rocky 9 minor the bundle was built on, so it carries base-OS packages (`libacl`, `libattr`, …) at that minor's versions. Install those on a newer host and `dnf` refuses the whole transaction with a file conflict — and chango's own ansible run is itself enough to cause it, because installing `rsync` pulls a newer `libacl`. Each bundled RPM is tested with `rpm -U --test` and skipped when the host is already at or above it, which is what makes one bundle work across Rocky 9.7 and 9.8 without a per-minor build.
- `--auth-local=peer`, so the `postgres` OS user is the local superuser; remote clients use scram-sha-256.
- The only managed component whose **data** chango backs up — see [PostgreSQL Backup & Restore](../features/postgres-backup.md). Polaris keeps its metastore here, and that metastore is the only record of where Iceberg table metadata lives.

## Agent

### Mium
Cloud Chef Labs' sovereign multi-agent platform. Mium is the Agent layer of the platform — it talks to every other layer natively (Iceberg tables via Trino/Spark, vector + graph via NeoRunBase, streaming via ItdaStream, S3 via ShannonStore, workflows via kiok) without external integration glue.

- Topology: Master + Worker, with a memory backend backed by NeoRunBase.

## Iceberg Catalog

### Polaris
Apache Polaris — the Iceberg REST catalog used by Spark, Trino, and Flink to discover and write Iceberg tables.

- Backed by a PostgreSQL metastore. Chango can resolve this from a chango-installed PG instance (recommended) or point at an external PG.
- Configurable per cluster: PG instance pick · catalog body schema · fallback S3 credentials (Configure → **S3 Credentials**).
- Single server role; scale by running multiple Polaris instances against the same metastore.

**Credential vending (STS) is on by default for new installs.** A client that
asks for it (`X-Iceberg-Access-Delegation: vended-credentials`) gets a temporary
S3 key scoped to the table's location, which Polaris obtains from the object
store with `AssumeRole` using the server's own S3 key. Clients that bring a fixed
key keep working either way, so three set-ups are supported side by side:

| Polaris STS | Client credentials |
|---|---|
| on | fixed access / secret key (the platform engines' default) |
| on | vended, temporary key per table — no key in the client |
| off (`Object storage has no STS`) | fixed access / secret key |

Turn it off at install time only for an object store without STS. After install,
`Configure` → **`STS`** sets the default for catalogs created afterwards; an
existing catalog is changed from `Catalogs` → edit → `Credential vending (STS)`
(`Cluster default` / `On` / `Off`). The bundled ShannonStore provides STS and
applies the session policy that narrows the key to the table path.

**Catalogs carry no S3 keys.** The servers use their own key (Configure →
**S3 Credentials**); tables created through a catalog therefore carry no key in
their properties either.

**The IAM authorization extension.** The bundled Polaris build can check
requests made with user tokens (Spark and Flink jobs, external engines such as
DuckDB or PyIceberg) against Ontul IAM policies — the same policies and actions
as the query engine. Commits are judged by what they do to the data: append →
`data:Insert`, delete → `data:Delete`, overwrite / row update → `data:Insert` +
`data:Delete`, file rewrite (compaction) → `data:AlterTable`. It is off after
install; turn it on with `Configure` → **`Ontul Authz`** → **`Enable Ontul Authz & Restart`**.
The cluster table's `Ontul Authz` column shows the state, and the page warns
`Ontul Authz is off` while Ontul is running and a cluster has it off.

**Table format.** New catalogs hand Iceberg format version 3 to clients that do
not ask for one (`Table Format Version`, default `3`); explicit versions and
existing tables are left as they are.

**Per-catalog principals, and where to read them.** Creating a catalog also
creates a principal scoped to it, recorded as
`catalogPrincipalClientId.<catalog>` / `catalogPrincipalClientSecret.<catalog>`.
Engines and the IAM engine must use *that* pair, not the bootstrap
`polaris-root`, which is not a registered principal and refuses catalog work
with `TopLevelEntity of type PRINCIPAL does not exist` — a message that reads
like wrong credentials.

The secret is stripped from the general cluster listing, so it does not appear
on every settings screen. Read it from the route that exists for it:

```bash
curl -s $A/polaris/<clusterId>/credentials -H "Authorization: Bearer $T"
#   catalogPrincipalClientId.<catalog>  / catalogPrincipalClientSecret.<catalog>
#   icebergRestEndpoint  oauthTokenEndpoint  realm
```

`icebergRestEndpoint` is the proxy address, not a server port — pointing a
client at one server's `:8180` makes the whole catalog disappear when that
server stops.

**`DROP TABLE` needs a property on the catalog.** The query engine always drops
with `purgeRequested=true` and has no way to ask otherwise; Polaris refuses that
unless the catalog carries
`polaris.config.drop-with-purge.enabled`. What the engine reports is

```
Failed to drop table 'events'        (ICEBERG_CATALOG_ERROR)
```

— nothing about purge, the catalog, or a property, so the statement reads as
broken rather than unconfigured. Chango sets the property when it creates a
catalog (the *DROP TABLE may delete the data files* checkbox on the catalog
panel). Turn it off and `DROP TABLE` fails on that catalog, which is the point:
the files outlive the registration.

`DROP TABLE IF EXISTS` on a table that does not exist succeeds either way. That
is why this went unnoticed through several installs — install verification does
exactly that, passes, and the gap waits for something that has to drop a table
that is really there.

**The per-catalog grant is verified, not assumed.** Creating a catalog wires a
principal, a principal-role, the assignment between them, and the
`catalog_admin` grant. Re-assigning an existing principal-role does not come
back `409` — Polaris lets the database error through as a `500` carrying
`duplicate key value violates unique constraint "grant_records_pkey"`. Treating
that as fatal left the catalog created with no grants, and every catalog
operation then answered

```
Principal 'lakehouse_admin' … is not authorized for op LIST_NAMESPACES
```

which reads like wrong credentials. The wiring steps now check the state by
reading it back instead of trusting the status code, and the end state is
verified regardless of how the calls answered.

!!! note "Why only the `table-default.` prefix works"
    A bare `s3.access-key-id` on a catalog is accepted by Polaris and then ignored:
    it never reaches the FileIO that actually talks to the object store. Only
    properties under `table-default.` are handed down. Chango writes the prefixed
    form and translates bare keys on the way in, so a catalog edited through the
    console cannot end up with credentials that look set and do nothing.

## Query / Compute (open source)

### Spark
Apache Spark 4.1, standalone mode, on Java 17. Chango ships a small first-party plugin (`chango-spark-authz`) that authorizes Spark SQL queries, DDL and Iceberg `CALL` procedures against Ontul IAM at table level.

- Topology: Master + Worker.
- Optional: ontul authz wiring, cluster-wide S3 credentials (Configure → **S3 Credentials**), S3-backed event log (history server).

The S3 credentials are the cluster's default for every `s3a://` path its nodes
touch — not only the history server's event logs. They are configured, and
rotated, independently of whether an event log is enabled at all: a cluster with
no history server still needs a key to fetch a cluster-mode driver's uberjar.

### Livy (bundled open source)
Apache Livy, the REST front end for Spark job submission — used by the kiok tutorials to launch Spark work without an SSH hop to the Spark master.

- Installed alongside a Spark cluster rather than as its own component type.
- Built from the Apache Livy main line for Spark 4.1 / Scala 2.13, and runs on **Java 17** like Spark. PySpark sessions use Python 3.11.

### Trino
Trino distributed SQL. Chango ships a `SystemAccessControl` plugin (`chango-trino-authz`) that enforces Ontul IAM policies on every query — table allow / deny, column masking, row filters — and on DDL, table procedures (`ALTER TABLE … EXECUTE`) and `CALL` procedures.

- Topology: Coordinator + Worker.
- Optional: fault-tolerant exchange manager on ShannonStore S3, PostgreSQL-backed resource groups, ontul authz.

### Trino Gateway
The HTTP gateway in front of one or more Trino clusters — for blue / green upgrades and routing.

### Flink
Apache Flink standalone session cluster, with the first-party `chango-flink-authz` library in `lib/`: a job that wraps its Iceberg `TableLoader` with `ChangoAuthzTableLoader` gets the same Ontul table-level checks. Flink SQL / Table API writes are not checked.

- Topology: JobManager + TaskManager.

## Edge

### UI Proxy
Ontul-authenticated reverse proxy in front of component web UIs (Spark Master, Trino, Trino Gateway, Flink JobManager, Polaris). Component UIs are not exposed directly — UI Proxy is the only entry point, and it delegates login to Ontul before forwarding requests.

- Topology: Proxy x N.
- Auto-discovers upstream Web UIs from running chango components.

## Patch eligibility

The first-party components are eligible for the [Patch System](../features/patch-system.md) — `chango-pack patch` builds an air-gapped jar / UI tarball; the admin UI's Settings → Patches page applies it across every host. Patches never touch `conf/` or component data.

| Component | Patch | Notes |
|---|---|---|
| Ontul, Kiok, ShannonStore, NeoRunBase, ItdaStream, Mium | yes | `jar`, `ui`, `both` types supported; `Rolling` or `Parallel` restart. |
| Chango itself | yes | Node managers → follower masters → leader; a UI-only patch restarts nothing. |
| Trino Gateway, UI Proxy | yes | Chango's own code running as a managed component. |
| Polaris | yes | The whole `server/` directory (chango's authorization extension). |
| Trino | plugin only | `plugin/chango-trino-authz/` — the engine's own `lib/` is not patched. |
| Spark, Flink, Kafka (broker / registry / Connect), Postgres | no | Upgrade via blue / green — see [Upgrade](../operations/upgrade.md). Connect *plugins* are replaced from the console at any time, see [Kafka Connect & Topics](../features/kafka-connect.md). |

## What chango does NOT do

- **Run your data queries** — that's Trino, Spark, Flink, Ontul.
- **Store your data** — that's ShannonStore (objects), Kafka / ItdaStream (streams), NeoRunBase / PostgreSQL (rows / vectors / graphs).
- **Author SQL or workflows** — that's the data engines and kiok.

Chango installs and observes all of them.
