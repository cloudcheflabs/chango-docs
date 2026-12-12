# Getting Started

You have a chango cluster up — masters running on the hosts in `chango_masters`, a bundled ZooKeeper quorum running on the hosts in `chango_zookeepers` (3 nodes by default), and a node manager on every host. The admin UI is reachable on `:8080`. This page walks through your first login, sanity-checking the topology, and installing the first managed component.

## First login

Open `http://<master-host>:8080/admin/` in a browser. Sign in with `admin / admin`. Chango will require a password change on first login.

You can also drive everything from the REST API:

```bash
BASE=http://<master-host>:8080
TOK=$(curl -s $BASE/admin/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<your-password>"}' | jq -r .accessToken)
```

The rest of this page uses the admin UI; every action has an equivalent REST call.

## Verify cluster topology

From the admin UI's left sidebar, open **Cluster → Nodes**. You should see:

- One **Master** row with `ready = true`, `isLeader = true`.
- One **Node Manager** row per host listed in the inventory, all `ready = true`.

REST equivalent:

```bash
curl -s -H "Authorization: Bearer $TOK" $BASE/admin/api/nodes/masters
curl -s -H "Authorization: Bearer $TOK" $BASE/admin/api/nodes/node-managers
```

If a node is missing, tail its log on the host:

```bash
# master host
tail -f /var/log/chango/master.log
tail -f /var/log/chango/zookeeper.log

# any node manager host
tail -f /var/log/chango/nodemanager.log
```

## Install your first component — PostgreSQL

PostgreSQL is the smallest managed component chango ships, and several other layers (Polaris metastore, Trino resource groups, NeoRunBase coordinator catalog) can reuse the same instance.

1. Sidebar → **Components → PostgreSQL** → **Install**.
2. Pick a target node manager.
3. Set a strong PostgreSQL superuser password.
4. Click **Install**, then **Start**.

The status moves through `INSTALLED → STARTING → RUNNING`. The pid and live CPU / memory show up within seconds.

REST equivalent:

```bash
curl -sm 240 -X POST -H "Authorization: Bearer $TOK" \
  -H 'Content-Type: application/json' \
  -d '{"instanceId":"pg-1","nodeId":"<nm-nodeId>","password":"<strong-password>"}' \
  $BASE/admin/api/postgres

curl -s -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/postgres/pg-1/start
```

The component runs as a system user (`postgres`) and stores its data under `/opt/components/pg-1/data`. Chango remembers the superuser password and reuses it when another component (Polaris, NeoRunBase, …) asks for a chango-installed PG.

## Install a lakehouse stack — ShannonStore + Polaris + Ontul + Trino

For a minimum lakehouse stack, install these in order (after the PostgreSQL above):

1. **ShannonStore** — the bundled S3-compatible object storage, for Iceberg data, Trino exchange and backups. Skip it if you use an existing S3-compatible store.
    - Left menu **`ShannonStore`** → **`Create Cluster`** → **`Install`** tab: `Cluster ID (optional)`, `Master Key (SHANNONSTORE_MASTER_KEY, min 32 chars)` (**`Generate`**, then keep the value safe), `EC Data Shards (k)` / `EC Parity Shards (m)` (default 4 / 2 — at least k+m data nodes), `ZooKeeper nodes` (3), `API Server nodes` (2–3), `Data nodes` (k+m or more; a node may be picked more than once) → **`Provision Cluster`** → **`Start`**.
    - Row **`Nginx Proxy`** — puts a front proxy in front of the API servers. Its address (for example `http://node-1.example.com:19200`) is the S3 endpoint every other component uses.
    - In ShannonStore's own admin screen, create the buckets and a user with an access key for the platform's components (not the root or admin key).
    - No license is needed to start: ShannonStore runs a 30-day evaluation until a key is registered — see [License Manager](../features/license.md).
2. **Polaris** — Iceberg REST catalog (uses the PostgreSQL you installed above and the S3 endpoint and key from step 1). Credential vending (STS) is on by default; tick `Object storage has no STS` only for a store without STS. See [Component Catalog — Polaris](../components/catalog.md).
3. **Ontul** — IAM authority that the engines delegate authorization to. Install it before the engines: a query engine install that detects Ontul refuses to proceed without a token. Then turn on Polaris → `Configure` → **`Ontul Authz`** → **`Enable Ontul Authz & Restart`**, so catalog requests made with user tokens are checked against the same IAM policies.
4. **Trino** — Distributed SQL with exchange manager (object storage), resource groups (PostgreSQL), and authz (Ontul) wired in.

Each component has its own admin UI panel. The dependencies are auto-discovered:

- Trino, Spark, Flink, and the Trino Gateway find Ontul automatically and only ask the operator for a long-lived OTOK token (issued from Ontul's IAM page).
- Polaris and the Trino resource-group manager find the chango-installed PostgreSQL from a dropdown — no need to type host/port/credentials.

See [Component Catalog](../components/catalog.md) for the full per-component install flow.

## Where things live

| Path on each host | What it is |
|---|---|
| `/opt/chango` | Chango master + node manager install dirs |
| `/opt/chango/bin/*.pid` | Chango process pid files (master / zk / nodemanager, one per running instance) |
| `/opt/components/<instanceId>` | Each managed component's install dir |
| `<install_dir>/data` | Chango's RocksDB stores — `master/kms`, `master/iam`, `metadata` (`chango.base.data.dir`, default `./data` relative to the install dir) |
| `/var/lib/chango/zookeeper` | Bundled ZooKeeper's data dir (`chango_data_dir` in ansible) |
| `/var/log/chango` | Chango master + NM + ZK logs |

Per-component logs live under `/opt/components/<instanceId>/logs/` (or the component-specific log path) and are also tailable from the admin UI's Logs panel.

## Day-2 lifecycle

Stop, restart, add another master, add another node manager — done by the operator with the ansible playbooks (`stop.yml`, `start.yml`, `restart.yml`, `add-nodemanager.yml`). After a reboot the platform and its components come back by themselves. See [Cluster Operations](../operations/cluster-operations.md).

## Admin UI tour

The left sidebar has four sections:

- **Cluster** — Nodes (masters + NMs, with `isLeader` / `ready`), Topology view, Backup, IAM.
- **Components** — one page per first-party component (Ontul, kiok, ShannonStore, NeoRunBase, ItdaStream, Mium, Polaris, Postgres) and one per open-source engine (Trino, Trino Gateway, Spark, Flink, Kafka, Schema Registry, UI Proxy). Each page lists every instance with status, metrics, configure / scale / restart drawers, and a Patch History card (for first-party components).
- **Settings → Patches** — cluster-wide patch console: drag-and-drop upload, library (newest first), Apply modal. See [Patch System](../features/patch-system.md).
- **Settings → Self** — chango itself: install path, runtime info, the chango master process's start / stop button.

If you signed in as a non-admin user, every page is read-only — a yellow banner sits at the top, and mutating buttons (Install, Start, Configure, Upload, Backup Now, Generate access key, …) are hidden. See [Role-Based Access (Stage 1)](../features/role-based-access.md).

## Next steps

- [Component Catalog](../components/catalog.md) — what each layer does and how to wire them together.
- [Cluster Topology](../features/topology.md) — multi-master, NM placement, co-location rules.
- [Cluster Operations](../operations/cluster-operations.md) — day-2 actions.
- [Patch System](../features/patch-system.md) — air-gapped jar / UI hotfix workflow.
