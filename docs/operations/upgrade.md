# Upgrade

Chango supports these upgrade paths:

| Path | When to use | Touches |
|---|---|---|
| **New bundle — reinstall** | Moving between platform releases, e.g. **3.0.0 → 3.1.0** (below) | Everything — a new installation |
| **Patch system** (recommended for jar / UI fixes within a release) | Chango itself, the first-party components (Ontul, Kiok, ShannonStore, NeoRunBase, ItdaStream, Mium, Trino Gateway, UI Proxy), the Polaris server, and the Trino authorization plugin — same version line, swap jars and / or admin UI in place. | `lib/*.jar`, `admin-ui/dist/**`, `plugin/<name>/*.jar`; Polaris: its `server/` directory. Never `conf/`, never RocksDB. |
| **Blue / green** (described below) | A different version of an open-source engine (Trino, Spark, Flink, Kafka, PostgreSQL, …). | Brand-new install dirs alongside the old cluster. |

## 3.0.0 → 3.1.0

3.1.0 is a **new bundle installed fresh** — it is not applied as a patch on a running 3.0.0 cluster. The component line changes underneath (Spark 3.5 → 4.1, Flink 1.19 → 2.2, Kafka 3.7 on ZooKeeper → 4.2 on KRaft, Polaris 1.4 → 1.9, JDK 11 removed — see [Versions](../components/versions.md)), and the platform's internal ports only accept requests encrypted with the cluster key, so 3.0.0 and 3.1.0 nodes cannot run side by side in one cluster.

1. **Request reissued license tokens.** 3.1.0 verifies license tokens with a new key; tokens issued for 3.0.x are refused. Ask Cloud Chef Labs for 3.1.0 tokens for ShannonStore, NeoRunBase, ItdaStream and Mium before the move ([License Manager](../features/license.md)).
2. **Keep your data where it is.** Iceberg tables live in object storage and the catalog's metadata in PostgreSQL. Take a platform backup and PostgreSQL backups on the 3.0.0 cluster ([Backup & Restore](../features/backup.md), [PostgreSQL Backup & Restore](../features/postgres-backup.md)) and keep the 3.0.0 master key.
3. **Install 3.1.0** from the new bundle — [Automated Install](../installation/automated.md) — and the components you use, pointing the catalog and engines at the same object storage and buckets.
4. **Check client builds.** Jobs compiled against Spark 3.5 / Scala 2.12 or Flink 1.19 are rebuilt against Spark 4.1.4 / Scala 2.13 and Flink 2.2.2 with the Iceberg 1.12 runtimes, and PySpark needs Python 3.10 or newer.
5. Existing Iceberg tables keep their format version; tables created through a 3.1.0 catalog default to v3.

## Patch system (recommended for fixes within a release)

The operator builds an air-gapped tarball with `chango-pack patch`, uploads it on the admin UI's settings icon → **`Patches`** page, and applies it from the **`Patch Library`** with **`Apply…`** — the leader fans out per-host backup + swap + restart, with rollback from the same screen. `Restart Mode` is **`Rolling`** (one host at a time, the component keeps serving) or `Parallel` (every host at once, a short interruption).

```bash
/opt/chango/bin/chango-pack patch \
    --component ontul \
    --version   1.1.0 \
    --type      jar \
    --jars      /path/to/ontul/lib \
    --out       dist/ontul-patch-1.1.0.tgz
```

The patch contract is strictly jar / UI — configuration files and RocksDB state are never touched. Patches are recorded on the cluster and replayed on nodes added by a later scale-out. A patch of chango itself restarts node managers, then follower masters, then the leader; a UI-only patch restarts nothing.

See [Patch System](../features/patch-system.md) for the full surface, including the rollback flow and the `.bak/<patchId>/` layout.

## Upgrade a managed component (blue / green)

Components don't support in-place version upgrades — chango installs each component cluster as an immutable set of instance dirs (`/opt/components/<instanceId>/...`). The supported flow is to bring up a fresh cluster of the new version alongside the old one and cut over.

Example — moving Trino from 484 to a later release (here 485):

1. **Stage the new tarball** on the master host:

   ```bash
   # On master
   sudo cp /path/to/trino-server-485.tar.gz /opt/chango/components/trino/
   sudo chown chango:chango /opt/chango/components/trino/trino-server-485.tar.gz
   ```

2. **Install the new cluster** from the admin UI, picking version 485 and a new cluster id (`trino-green`). Wire it up the same way as the old one — same exchange manager, same resource-group PG, same Ontul authz token. The new cluster picks fresh ports automatically (PortAllocator).

3. **Cut over** clients to the new cluster. If the Trino Gateway is in front, change the gateway's routing target; otherwise point JDBC / spark-sql at the new coordinator URL.

4. **Stop and delete** the old cluster from the admin UI once you're confident.

The same pattern works for Spark, Flink, ItdaStream, NeoRunBase, ShannonStore, and the rest — the components are designed to coexist on the same host fleet, each with their own ports and install dirs.

### Why blue / green and not rolling

A rolling upgrade of a JVM cluster (Trino, Spark, …) requires careful coordination of the engine's own state machine (running queries, exchange data, catalog state) that chango as a control plane doesn't try to know about. Blue / green is simpler, safer, and gives you a working escape hatch — the old cluster keeps running until you delete it.

## Upgrade a chango plugin (authz)

The first-party authorization plugins ship in the bundle under the master's `components/<engine>-authz/` and are placed into each engine instance when its cluster is installed.

- **Trino** — `chango-trino-authz` lives under the engine's `plugin/` directory, so a component patch carries it: `chango-pack patch --component trino --type jar --plugin chango-trino-authz=<dir>`. Also copy the new jar into the bundle's `components/trino-authz/`, so clusters installed later get it too.
- **Spark and Flink** — `chango-spark-authz` and `chango-flink-authz` sit next to the engine's own jars. A new plugin jar arrives with a chango release in `components/spark-authz/` / `components/flink-authz/` and is placed by the next install of that engine cluster.

## JDKs

The JDKs live at `/opt/java-17` and `/opt/java-25` — paths without a version number, which `conf/chango.properties` (`chango.nodemanager.component.java.homes`), the ansible start tasks and every component's start command point at. A JDK update replaces the **contents** of these directories and keeps the paths, so no configuration changes. Stop every JVM that uses the JDK first (components, then `stop.yml`), replace, then start again. Certificates registered through the Trust Store live in the JDK's own `cacerts` (`chango-*` aliases) — register them again from the Trust Store screen after the replacement. Check the result on the running process, not the directory name:

```bash
/opt/java-17/bin/java -version
sudo -u <run-as user> /opt/java-17/bin/jcmd <pid> VM.system_properties | grep java.runtime.version
```
