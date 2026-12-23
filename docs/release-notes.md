# Release Notes — Chango 3.1.0

Released 2026-12-12. Chango 3.1.0 moves the platform to the Iceberg 1.12 generation of the open-source engines, ships the Cloud Chef Labs products at 1.1.0, and adds bundled object storage, credential vending, product-side licensing and reboot recovery.

!!! info "Updated 2026-12-23"
    The 3.1.0 bundle was rebuilt. Download `chango-3.1.0.tar.gz` again if you fetched it earlier (sha256 `3f490009f17c7ef76a94a5a9f0b48233436f639c14ac8bdb829e140d8aa5a959`).

    - **Secrets are masked by the server.** Component `Configure` screens and their API responses now show `********` for passwords, secret keys, tokens and license keys instead of the value, and the show toggle is gone. Leaving `********` in place when you save keeps the current value; type a new value to change it. Kafka Connect connector configs loaded on the `Connectors` tab are masked the same way. Change S3 keys and tokens on the tabs made for them (`S3 Credentials`, `Ontul Authz`, `Job Log Storage`) as before.
    - **Database → Kafka lineage.** The platform records lineage for Kafka Connect source connectors — Debezium and JDBC source — from the database table to its topic, which joins the Flink edge from the topic to the Iceberg table. ([Lineage & audit](features/lineage-audit.md#kafka-connect-source-connectors))
    - The release tarball no longer carries macOS extended-attribute headers, which made `tar` warn on Linux.

!!! info "Updated 2026-12-21"
    The 3.1.0 bundle was rebuilt again. Download `chango-3.1.0.tar.gz` again if you fetched it earlier (sha256 `68ff525e5b36e3e02972440643b8abb85a6885c76456fa31a6aab1f151b17ed9`, superseded by the 2026-12-23 build).

    - **Ontul query time limit and slot wait.** Ontul 1.1.0 now enforces `ontul.query.default.timeout.ms` (longest run time of a query) and `ontul.query.semaphore.acquire.timeout.seconds` (longest wait for a free slot when the per-user or cluster concurrency limit is reached). New Ontul clusters get `0` (no time limit) and `3600` (wait up to an hour). **Clusters installed earlier may hold `300000` and `30`**: with those, queries over five minutes are stopped and queries that wait more than 30 seconds for a slot are refused. Check both values in Ontul → `Configure` → `ontul.properties` before or right after the upgrade; saving restarts the Ontul cluster.
    - **More Ontul settings in new clusters**, with their defaults written out: worker group, worker query and internal threads, worker query memory share and wait, resource group queue size and synchronisation, master SQL threads, and worker health checks. Change them in the same `ontul.properties` tab.
    - **Ontul masters and workers must run the same version**, and one statement that reads two versions of the same table is refused.
    - **More settings written out with their defaults** — the defaults are the values the products used before, so nothing changes unless you set them. Ontul (`ontul.properties`): worker health-check timeout, how often a waiting query rechecks its slot wait and its worker thread wait, resource group definition cache time, and how many cancelled queries a worker remembers. ItdaStream (`itdastream.properties`): segment and topic metadata cache time and size, segment commit write attempts and backoff, segment registration attempts, metadata migration lock wait, and the internal port selector wait.

!!! info "Updated 2026-12-20"
    The 3.1.0 bundle was rebuilt (sha256 `946084a54a23331a2b31b5246e582505848b57171df68c7ba6470c360c3b8078`, superseded by the 2026-12-21 build).

    - **Spark and Flink jobs authenticate their user.** A job gives its Ontul user **and that user's own token** — Spark `spark.chango.authz.user` + `spark.chango.authz.token`, Flink `OntulAuthzConfig.builder().user(…).token(…)`. Jobs without them, or with someone else's token, are refused; earlier builds could run such jobs unchecked. **Add the token to existing jobs, and recompile Flink jobs that use the plugin**, before you move to this build. ([Phase 2](tutorials/phase-2-spark-iceberg.md), [Phase 5](tutorials/phase-5-kafka-flink-iceberg.md#31-authorized-write-wrap-the-iceberg-sink))
    - **Flink lineage.** A sink can name its source, for example `kafka:events`, and the edge shows on Ontul's `Data Lineage` screen. ([Lineage & audit](features/lineage-audit.md#flink))
    - **Component UI buttons open through the UI Proxy** when it serves that UI. ([UI Proxy](features/ui-proxy.md))
    - **Ontul 1.1.0 was updated too.** Column and row rules also apply to policies whose resource is written without `data:table:`, so some direct catalog reads by external engines that used to pass are now refused; a policy with an invalid mask expression or row condition refuses the query.

## Upgrading from 3.0.0

!!! warning "3.0.0 → 3.1.0 is a new installation"
    3.1.0 is installed from a **new bundle** (`chango-bundle-3.1.0.tar.gz`); it is not applied as a patch on a running 3.0.0 cluster. The engines change major lines underneath, the JDK layout changes, and the platform's internal ports accept only requests encrypted with the cluster key, so 3.0.0 and 3.1.0 nodes do not run in one cluster.

1. **License tokens must be reissued.** 3.1.0 verifies license tokens with a new signing key; tokens issued for 3.0.x are refused. Request 3.1.0 tokens for ShannonStore, NeoRunBase, ItdaStream and Mium before you move. ([License Manager](features/license.md))
2. **Keep the data.** Iceberg tables stay in object storage and the catalog metadata in PostgreSQL — take the platform and PostgreSQL backups on 3.0.0 and keep the 3.0.0 master key.
3. **Install 3.1.0** with the ansible playbooks ([Automated Install](installation/automated.md)); the control node needs 30 GB or more free for the bundle.
4. **Rebuild client jobs** against Spark 4.1.4 / Scala 2.13 and Flink 2.2.2 with the Iceberg 1.12 runtimes. PySpark needs Python 3.10 or newer (the nodes get Python 3.11).
5. Existing Iceberg tables keep their format version. New tables created through a 3.1.0 catalog default to **format v3**; PyIceberg 0.10 writes only up to v2, so tables written by PyIceberg are created with `format-version` `2`.

Full procedure: [Upgrade — 3.0.0 → 3.1.0](operations/upgrade.md#300-310).

## Component versions

| Component | 3.0.0 | 3.1.0 |
|---|---|---|
| Trino | 479 | **484** |
| Iceberg runtimes | 1.6.1 | **1.12.0** (new tables v3 by default) |
| Polaris | 1.4.1 | **1.9.1**, with the IAM authorization extension in the bundled build |
| Spark | 3.5.8 (Scala 2.12, Java 11) | **4.1.4** (Scala 2.13, Java 17) |
| Livy | 0.8.0-incubating (Java 11) | built from the Apache Livy main line for Spark 4 (Java 17) |
| Flink | 1.19.3 | **2.2.2** (Kafka connector 5.1.0-2.2) |
| Kafka | 3.7.2 on ZooKeeper | **4.2.2 on KRaft** |
| Debezium | 2.6.2.Final | **3.5.2.Final** |
| Schema Registry (Confluent Community) | 7.7.1 | **8.2.0** |
| hadoop-aws / AWS SDK | 3.3.4 / SDK v1 | **3.4.2 / SDK v2 2.29.52** |
| PostgreSQL | 16 | 16 |
| JDK | OpenLogic 11 · 17 · 25 | **Microsoft Build of OpenJDK 17.0.21.1 · 25.0.5.1**, no Java 11 |
| Python (PySpark) | OS Python | **Python 3.11** in the bundle |
| Ontul · Kiok · ShannonStore · NeoRunBase · ItdaStream · Mium | 1.0.0 | **1.1.0** |

Details: [Versions](components/versions.md).

## New

### Bundled object storage — ShannonStore

The bundle carries an S3-compatible object store that the platform installs and manages like any other component, for when no S3 store exists yet. Install it from the left menu **`ShannonStore`** → **`Create Cluster`**, put the row's **`Nginx Proxy`** in front of the API servers, and use that proxy address (HTTP) as the S3 endpoint for every other component. Buckets and the platform's access keys are created in ShannonStore's own admin screen. An existing S3-compatible store can still be used instead.

### Polaris credential vending (STS), on by default

New Polaris installs vend temporary, table-scoped S3 keys to clients that ask for them (`X-Iceberg-Access-Delegation: vended-credentials`). Three set-ups work side by side:

| Polaris STS | Client |
|---|---|
| on | fixed access / secret key — the platform engines' default |
| on | vended temporary key per table, no key in the client |
| off (`Object storage has no STS`) | fixed access / secret key |

Settings: install drawer `Credential Vending (STS)`, `Configure` → **`STS`** for the cluster default, `Catalogs` → edit → `Credential vending (STS)` per catalog. Trino, Spark, Flink, DuckDB and PyIceberg can each opt in to vended keys. Clusters installed before 3.1.0 keep vending off until it is turned on.

### Polaris IAM authorization

Requests made to Polaris with user tokens (Spark and Flink jobs, external engines) can be checked against the same Ontul IAM policies as the query engine. Commits are judged by what they do: append → `data:Insert`, delete → `data:Delete`, overwrite / row update → `data:Insert` + `data:Delete`, compaction → `data:AlterTable`. Turn it on with Polaris → `Configure` → **`Ontul Authz`** → **`Enable Ontul Authz & Restart`**; the cluster table's `Ontul Authz` column and an `Ontul Authz is off` warning show the state. ([Identity & Access Management](features/iam.md#engine-coverage))

### Wider engine authorization

- **Trino** — DDL, table procedures (`ALTER TABLE … EXECUTE optimize`, `expire_snapshots`, `remove_orphan_files`, …) and `CALL` procedures are checked; unlisted procedures are refused.
- **Spark** — DDL (create / drop / alter of schemas, tables, views) and Iceberg `CALL` procedures are checked.

### Product-side licensing

ShannonStore, NeoRunBase, ItdaStream and Mium 1.1.0 check their own license: a 30-day evaluation from first start without a key, and once an evaluation or license ends only new writes are refused — reading, exporting and administration continue. Installation is no longer gated. Settings → **`License`** → `Add License` → `Activate License` registers a token; chango hands it to every running cluster of that product without a restart and shows the product's state on each cluster's **`License`** card. ([License Manager](features/license.md))

### Reboot recovery

After a reboot the platform and its components come back by themselves. A systemd unit on the **control node** runs `start.yml`, a heal timer brings back a node that rebooted alone, and the leader master starts the components in dependency order according to each cluster's desired state — a cluster stopped on purpose stays stopped. The ansible directory is copied to the second master as a standby for when the control node is lost. ([Reboot recovery](operations/cluster-operations.md#reboot-recovery))

### Java and Python

- JDKs at fixed paths `/opt/java-17` and `/opt/java-25` (configurable before install), so a JDK update keeps every path.
- Other JDK/JRE RPMs on the nodes are removed by default before install (`chango_remove_other_java`).
- Python 3.11 is installed on node-manager hosts for PySpark (`/usr/bin/python3.11`).

### Kafka on KRaft

Kafka clusters run KRaft controllers instead of ZooKeeper. Cluster-level settings (`default.replication.factor`, `num.partitions`, `min.insync.replicas`, `unclean.leader.election.enable`) go to both brokers and controllers, and internal topics get `min(3, brokers)` replicas with a minimum ISR of `min(2, brokers)`.

### PostgreSQL backups encrypted with the platform KMS

Dumps are encrypted on the node before upload, on by default (`Encrypt with platform KMS before upload`). Encrypted archives end in `.sql.gz.enc` and show `KMS` in the `Archives` table; older plain archives restore as before. ([PostgreSQL Backup & Restore](features/postgres-backup.md))

### NeoRunBase sync principal

For catalogs with credential vending, NeoRunBase's CDC sync and background index builds use an IAM service user created at install (`neorunbase-sync-<cluster>`), managed from the cluster's `Sync principal (vended credentials)` card (`Create Sync Principal` · `Rotate Key` · `Remove`).

### OpenTelemetry export (added 2026-12-16)

The masters and node managers send their own logs, traces and metrics over OTLP/HTTP, off by default:
the settings icon → **`OpenTelemetry Export`**. **`Connect to Ontul`** picks an Ontul cluster of the
platform and fills in the address and a send-only credential; any other receiver can be entered by
hand. Ontul clusters get their telemetry ports and an nginx front from the platform. Included in the
3.1.0 bundle re-published on 2026-12-16; there is no telemetry patch for 3.0.0.
([OpenTelemetry Export](features/opentelemetry-export.md))

### Component telemetry and topic editing (added 2026-12-17)

- **Open-source components send telemetry.** `OpenTelemetry Export` → **`Components`** turns on logs, metrics and
  traces per component (Trino, Spark, Flink, Kafka, Schema Registry, Polaris), and Spark **`Job logs`** for executors;
  each takes effect at the component's next restart. ([OpenTelemetry Export](features/opentelemetry-export.md#components-open-source-engines))
- **Kafka topics show their size and can grow.** The Topics list shows data size, disk with replicas and message
  count; **`Edit`** raises partitions and replication factor. ([Kafka Connect & Topics](features/kafka-connect.md#topics))
- **Process ownership no longer depends on the clock.** After a clock step (for example a host resuming from sleep),
  a node manager that restarts keeps its running components instead of marking them stopped, and automatic start does
  not launch a second copy.

Included in the 3.1.0 bundle re-published on 2026-12-17; there is no patch of these for 3.0.0.

## Changed behaviour in the admin console

- **`UNKNOWN` status.** When a node manager has not answered for 120 seconds, its instances and their clusters show `UNKNOWN` instead of the last stored state.
- **Start is confirmed by ports.** A start reports `ERROR` with the reason when the process exits right after starting, or when none of its ports opens within 90 seconds (`chango.nodemanager.start.ready.timeout.ms`). A process that dies on its own is shown as `ERROR`, not `STOPPED`.
- **Disk check before install and scale-out.** An install stops before unpacking when the volume has less than 2.5 × the package size free, with a message such as `not enough disk on <host>:/opt/components … need about 1.3G … have 168M`, and a failed install leaves no partial directory.
- **Moving an nginx front** to another node keeps the same port and removes the configuration from the previous node. TCP fronts (NeoRunBase pg-wire) use the stream module shipped with the bundle's nginx; a failing configuration is rolled back instead of stopping nginx.
- **Secrets stay off screens and command lines.** Secret `-D` values in instance start commands are masked in the API and the console, the NeoRunBase coordinator receives its PostgreSQL password through the environment, and key values such as `*.license.key` and Ontul's JWT key are shown as `***`.
- **Sessions end when they should.** Deleting an account or changing its password ends its other console sessions (`The password of this account was changed after you signed in.`); a single-sign-on name that matches a local account is refused; UI Proxy sessions are re-validated with the IAM engine every 5 minutes.
- **Install drawers** gained the fields their products need: ItdaStream `S3 Endpoint` and bucket, Mium `State Storage (NeorunBase)` (pre-filled with the NeoRunBase front).
- **Configure values persist.** Values changed with `Configure` on the first-party products are kept in the cluster record, so a later scale-out uses them.
- **Internal ports require the cluster key.** Master (`19999`) and node manager (`19998`) process only requests encrypted with the cluster's internal-protocol key and close connections on anything that is not a chango frame.

## Patches

- The platform, the first-party products, Trino Gateway, UI Proxy, the Polaris server (`server/` directory) and the Trino authorization plugin are patched from Settings → **`Patches`**, with `Restart Mode` **`Rolling`** (one host at a time) or `Parallel`.
- The Spark and Flink authorization plugin jars are placed when the engine cluster is installed, from the master's `components/<engine>-authz/`. ([Upgrade a chango plugin](operations/upgrade.md#upgrade-a-chango-plugin-authz))
