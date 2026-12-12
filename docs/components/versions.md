# Versions

The Chango 3.1.0 release ships the following component versions out of the box. These are the defaults that the admin UI populates when you provision a new cluster; you can override `packageFile` in the REST payload to install a different version that's been staged under the master's `components/` directory.

What changed since 3.0.0 is summarised in the [3.1.0 release notes](../release-notes.md).

## Chango itself

| Artifact | Version |
|---|---|
| Chango master + node manager | **3.1.0** |
| Bundled ZooKeeper | 3.9.2 |
| Admin UI (React + Vite) | 3.1.0 |

## JDKs

Installed on every host by [`ansible install.yml`](../installation/automated.md), or by hand if you went the [manual install](../installation/manual.md) path. Both JDKs land at fixed, version-free paths under `/opt/` and are referenced via `JAVA_HOME` — not added to the system `PATH`.

| Runtime | Version | Path | Used by |
|---|---|---|---|
| Java 17 | Microsoft Build of OpenJDK 17.0.21.1 | `/opt/java-17` | Chango itself and most components — including Spark and Livy |
| Java 25 | Microsoft Build of OpenJDK 25.0.5.1 | `/opt/java-25` | Trino |

There is no Java 11 in 3.1.0: Spark 4.1 and the Livy build that ships with it run on Java 17.

The paths carry no version number, so a later JDK update replaces the contents in place and every component keeps its `JAVA_HOME`. The directory names come from the ansible variables `java17_install_dir` + `java17_dir_name` and `java25_install_dir` + `java25_dir_name` (defaults `/opt` + `java-17` / `java-25`); change them **before** installing — installed components start with the path they were installed with. To confirm which build a process actually runs, ask the binary, not the directory name:

```bash
/opt/java-17/bin/java -version
```

By default `install.yml` also removes other JDK/JRE RPMs from the nodes (`chango_remove_other_java: true`) so that a `java` found on `PATH` cannot start a component on the wrong runtime. If another package depends on that Java, the playbook lists it and stops — set `chango_remove_other_java_force: true` to remove them together, or `chango_remove_other_java: false` to keep them.

## Python

| Runtime | Version | Path | Used by |
|---|---|---|---|
| Python | 3.11 (Rocky 9 AppStream RPMs, shipped in the bundle) | `/usr/bin/python3.11` | PySpark jobs on Spark and Livy (`PYSPARK_PYTHON`) |

PySpark 4.1 needs Python 3.10 or newer. `install.yml` installs Python 3.11 on every node-manager host next to the OS `python3`, which stays as it is. The interpreter path is the `chango.spark.pyspark.python` property in `conf/chango.properties`. Developer machines that run PySpark locally also need Python 3.10 or newer.

## Cloud Chef Labs components

| Layer | Component | Version |
|---|---|---|
| Data Engine / IAM | Ontul | 1.1.0 |
| Workflow | Kiok | 1.1.0 |
| Object Storage | ShannonStore | 1.1.0 |
| Streaming | ItdaStream | 1.1.0 |
| Lakebase | NeoRunBase | 1.1.0 |
| Agent | Mium | 1.1.0 |
| Edge | UI Proxy | 3.1.0 |
| Query Gateway | Trino Gateway | 3.1.0 |

ShannonStore, NeoRunBase, ItdaStream and Mium carry their own license check — see [License Manager](../features/license.md).

## Open-source engines

| Component | Version | Notes |
|---|---|---|
| Trino | 484 | Java 25 |
| Spark | 4.1.4 | Scala 2.13, Hadoop 3, Java 17 |
| Livy (Apache) | built from the Apache Livy main line (commit `d59ebeccac`) | Spark REST job submission; Scala 2.13, Java 17 — no released Livy supports Spark 4 |
| Flink | 2.2.2 | Java 17 |
| Kafka | 4.2.2 | Scala 2.13, **KRaft** (no ZooKeeper) — brokers, KRaft controllers and Kafka Connect all come from this distribution |
| Schema Registry | 8.2.0 | Confluent Community — also supplies the Avro converters Connect uses |
| PostgreSQL | 16 | Rocky 9 native packages |
| Polaris (Apache) | 1.9.1 | Iceberg REST catalog. The bundled build carries the IAM authorization extension (off until enabled — see [Identity & Access Management](../features/iam.md)) |
| nginx | Rocky 9 packages, including `nginx-mod-stream` | Front proxies, including TCP fronts (NeoRunBase pg-wire) |

### Iceberg table format

The Iceberg libraries are 1.12. A Polaris catalog created in 3.1.0 hands **format version 3** to clients that do not ask for one (`Table Format Version`, default `3`, written as `table-default.format-version`). An explicit version on the table or in the client wins, and tables that already exist keep their version — a v2 table stays v2. Clients that cannot write v3 (for example PyIceberg 0.10) create their tables with `format-version` `2`.

## Libraries bundled alongside the engines

Vanilla Spark and Flink ship without S3A and Iceberg support, and an air-gapped
host cannot reach Maven Central to add them. These travel in the bundle and are
dropped into each install's `jars/` (Spark) or `lib/` (Flink) directory.

| Library | Version | Used by |
|---|---|---|
| iceberg-spark-runtime-4.1_2.13 | 1.12.0 | Spark |
| iceberg-flink-runtime-2.2 | 1.12.0 | Flink |
| iceberg-aws-bundle | 1.12.0 | Spark, Flink |
| hadoop-aws | 3.4.2 | Spark — S3A filesystem |
| hadoop-client-api / hadoop-client-runtime | 3.4.2 | Flink |
| AWS SDK v2 `bundle` | 2.29.52 | Spark — S3A's AWS SDK |
| spark-sql-kafka-0-10_2.13 / spark-token-provider-kafka-0-10_2.13 | 4.1.4 | Spark — Structured Streaming Kafka source |
| kafka-clients · commons-pool2 | 3.9.1 · 2.12.1 | Spark — required by the Kafka source |
| spark-avro_2.13 | 4.1.4 | Spark — `from_avro` / `to_avro` |
| flink-sql-connector-kafka | 5.1.0-2.2 | Flink |
| flink-sql-avro-confluent-registry | 2.2.2 | Flink — Avro with the Schema Registry |

## Kafka Connect plugins shipped in the bundle

Connect is useless without a plugin, and an air-gapped Connect worker cannot
download one. These five travel in the bundle and are installed into a cluster's
plugin store on demand from the console — see
[Kafka Connect & Topics](../features/kafka-connect.md).

The version is pinned to the `debezium-embedded` that Ontul's CDC runs, so
a table captured by Ontul and the same table captured by a Connect connector are
read by identical code.

| Plugin | Version | Captures |
|---|---|---|
| debezium-connector-postgres | 3.5.2.Final | PostgreSQL logical replication |
| debezium-connector-mysql | 3.5.2.Final | MySQL / MariaDB binlog |
| debezium-connector-sqlserver | 3.5.2.Final | SQL Server CDC tables |
| debezium-connector-mongodb | 3.5.2.Final | MongoDB change streams |
| debezium-connector-oracle | 3.5.2.Final | Oracle redo logs via LogMiner |

Any other Connect plugin — a sink, a transform, a third-party connector — is
uploaded from the console as a zip, a tar.gz or a bare jar. Nothing about the
bundled five is privileged; they are simply the ones already on the host.

A sixth plugin, `confluent-avro-converter` 8.2.0, is installed automatically on a
Kafka cluster that has a Schema Registry. It is extracted from the Confluent
Community package the registry already needs rather than downloaded separately —
see [Kafka Connect & Topics](../features/kafka-connect.md#converters).

!!! note "Every external binary comes from one place"
    `build-with-comps/download.sh` fetches every third-party artifact from
    `cloudcheflabs/chango-libs`, including the Debezium connectors, the
    Confluent package, the JDKs and the Python 3.11 RPMs — not from Maven Central
    or packages.confluent.io. A bundle build that reaches an upstream we do not
    control can stop reproducing at any time: an artifact gets re-tagged, a path
    moves, a build host gets rate-limited. Confluent also keeps one directory per
    minor and prunes patch releases from it, so a build pinned to 8.2.0 would stop
    resolving the day 8.2.1 lands. The one place this would be noticed is a
    customer preparing an air-gap transfer.

## First-party plugins shipped with engines

| Plugin | Version | Wired into |
|---|---|---|
| chango-trino-authz | 3.1.0 | Trino — Ontul-backed `SystemAccessControl` (queries, DDL, table procedures, `CALL`) |
| chango-spark-authz | 3.1.0 | Spark — Ontul-backed `SparkSessionExtensions` (queries, DDL, `CALL` procedures) |
| chango-flink-authz | 3.1.0 | Flink — Ontul-backed table-level authz |
| Polaris authorization extension | part of the bundled Polaris 1.9.1 build | Polaris — Ontul-backed check of catalog requests made with user tokens |

## Operating system

Chango is tested on **Rocky Linux 9.x** (the install bundle ships ansible RPMs for Rocky 9). Other RHEL-compatible distributions (Alma, RHEL 9) work but are not the validated target. See [Node Preparation](../installation/node-preparation.md) for OS-level prep.

## Overriding the default version

To install a different version of a component (for example, Trino 483):

1. Drop the alternative package tarball into the master's `components/<componentType>/` directory.
2. POST the cluster install request with an explicit `packageFile` field:

```bash
curl -X POST -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' -d '{
  "clusterId": "trino-blue",
  "version": "483",
  "packageFile": "trino/trino-server-483.tar.gz",
  "coordinatorNodes": ["..."],
  "workerNodes": ["..."]
}' $BASE/admin/api/trino
```

Chango does not enforce compatibility across versions — older or newer engine versions may or may not work with the first-party authz plugins shipped at this release. The defaults above are the validated combination.

## The authoritative list

This page is written for reading. The machine-readable version is generated from
the bundle itself and carries a digest and a licence for every artifact:

```bash
column -t -s$'\t' chango-bundle-3.1.0/component-inventory.tsv
```

If the two ever disagree, the inventory is right — it is produced from the files
being shipped, while this page is maintained by hand. See
[Checksums & Bill of Materials](../installation/bill-of-materials.md).
