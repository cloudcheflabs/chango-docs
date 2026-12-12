# Port Allocator

Every chango component instance needs ports — admin, internal, web UI, gossip — and many components ship more than one role (ZooKeeper + master + worker, …). The port allocator picks free, in-band, host-aware port blocks at install time so no two instances on the same host ever collide.

## What it solves

Without an allocator, every component would have to hard-code its ports. That fails as soon as:

- Two clusters of the same component land on the same host (e.g. two Trino clusters for blue / green).
- A second component reuses a port the operator has already given to another (Ontul ZK on `:2181`, Mium ZK on `:2181` on the same host).
- Chango itself uses a port a component would otherwise grab (the bundled `chango-zk` already owns `:2181` on every master host).

The allocator centralises this. Every component provisioner calls `PortAllocator.Session.allocate(host, band, count)` instead of picking a port itself, and the allocator returns a free, contiguous, in-band block.

## Bands

A **band** is a named (base, range) tuple for a specific role of a specific component. For example:

| Band | Default base | Used for |
|---|---|---|
| `shannonstore-zk-client` / `-peer` / `-leader` | 2181 / 2888 / 3888 | ShannonStore bundled ZK |
| `shannonstore-api-nio` | 9090 | ShannonStore API server — S3 |
| `shannonstore-api-admin` | 8888 | ShannonStore API server — admin |
| `shannonstore-data-nio` | 9500 | ShannonStore data node |
| `polaris` | 8180 | Apache Polaris (Iceberg REST catalog) |
| `postgresql` | 5432 | Managed PostgreSQL |
| `trino-coordinator` / `trino-worker` | 8480 / 8580 | Trino |
| `trino-gateway` | 8680 | Trino Gateway |
| `spark-master` / `spark-worker` | 8780 / 8880 | Spark. The history server and Livy allocate from `spark-master` too — see below |
| `flink-jobmanager` / `flink-taskmanager` | 8980 / 9080 | Flink. Four and three consecutive ports per instance — see below |
| `kafka-broker` | 9092 | Kafka brokers **and that cluster's Kafka Connect workers** |
| `kafka-controller` | 9093 | Kafka KRaft controllers |
| `schema-registry` | 8081 | Confluent Schema Registry |
| `itdastream-broker` | 9092 | ItdaStream |
| `ontul-zk-client` / `-peer` / `-leader` | 2181 / 2888 / 3888 | Ontul bundled ZK |
| `ontul-master` / `ontul-worker` | 18080 / 18200 | Ontul |
| `neorunbase-coordinator` / `-datanode` | 18090 / 18260 | NeoRunBase |
| `kiok-master` / `kiok-worker` | 18400 / 18500 | kiok |
| `mium-master` / `mium-worker` | 18600 / 18700 | Mium |
| `ui-proxy` | 9180 | UI Proxy |
| `kafka-registry-nginx` | 19081 | nginx in front of Schema Registry |
| `itdastream-registry-nginx` | 19181 | nginx in front of ItdaStream registry |
| `shannonstore-nginx` | 19200 | nginx in front of ShannonStore |
| `ontul-nginx` / `ontul-flightsql-nginx` | 19220 / 19240 | nginx in front of Ontul HTTP / Flight SQL |
| `neorunbase-nginx` / `neorunbase-pgwire-nginx` | 19260 / 19280 | nginx in front of NeoRunBase admin / pgwire |
| `trino-gateway-nginx` | 19300 | nginx in front of Trino Gateway |

A role does not have to own a band. Kafka Connect takes its REST port from
`kafka-broker`, the band of the cluster it belongs to, because a 200-wide window
holds far more than the brokers on one host and a band per role would mean another
firewall rule for every role added. Widening `chango.component.port.kafka-broker.range`
widens it for Connect too.

Every component that bundles its own ZooKeeper (Ontul, kiok, NeoRunBase, ItdaStream, Mium, ShannonStore) has its own `-zk-client` / `-zk-peer` / `-zk-leader` bands at 2181 / 2888 / 3888. They share the same bases and are separated by host occupancy, not by band — see [host-awareness](#host-awareness) below.

Chango's own ports are fixed rather than allocated: `8080` (master admin + UI), `19999` (master internal), `19998` (node-manager internal), and `2181 / 2888 / 3888` for the control-plane ZK quorum.

Defaults live in `PortAllocator.DEFAULT_BASE`; every band's base and range is overridable in `chango.properties` (`chango.component.port.<band>.base` / `.range`).

When `allocate(host, band, 3)` is called, the allocator scans the band from `base` to `base + range`, picking the first contiguous 3-port block that is not already in use on that host.

## Every socket a role opens comes from its band

A band entry is not one port per instance. A role that opens several sockets
reserves a consecutive block, and the provisioner writes each number into the
component's own configuration. Anything left unwritten is chosen by the
runtime, which means it lands outside the band a site firewall was built from.

| Role | Ports | What they are |
|---|---|---|
| Flink JobManager | 4 from `flink-jobmanager` | rpc, REST, blob server, metrics query service |
| Flink TaskManager | 3 from `flink-taskmanager` | rpc, data, metrics query service |
| Spark master | 2 from `spark-master` | rpc, web UI |
| Spark worker | 2 from `spark-worker` | rpc, web UI |
| Spark history server | 1 from `spark-master` | web UI |
| Livy | 1 from `spark-master` | REST |

Two of these were wrong until recently and the shape of the failure is worth
knowing, because neither announced itself.

**Flink chose five ports itself.** `blob.server.port`,
`taskmanager.rpc.port`, `taskmanager.data.port` and the two metrics query
service ports default to `0`, so the kernel picked. On a live cluster the
JobManager listened on 8980, 8981 and two kernel-chosen ports, and each
TaskManager on three — none of them the port chango had allocated for it. It
worked, because the cluster firewall carries a blanket peer rule. Where a site
opens the documented ports and nothing else, JobManager ↔ TaskManager traffic
is cut and both bands look fully populated.

**The Spark history server and Livy had no band at all.** They asked for
`spark-history-server` and `livy`, neither of which was declared, so both fell
through to the allocator's fallback base and took 30000 and 30001 — a range in
no row of the port document, and consecutive enough that after one reboot the
history server came up on 30001 and Livy could not bind. They allocate from
`spark-master` now: already published, already firewalled, 200 ports wide
against the two the master itself takes. Declaring new bands would have meant
amending a port document already handed to customers.

Clusters installed before these changes keep the ports recorded at install.
Only a fresh install or a scale-out moves.

## Spark job ports {#spark-job-ports}

Spark drivers and executors are started per application, outside the
allocator. Left unset, they bind random ports that a firewall cannot allow, and
the driver UI's default `4040` falls inside the `*-zk-leader` band (3888-4087).
The platform therefore writes fixed bases into every Spark cluster's
`spark-defaults.conf`:

```
spark.driver.port               20000
spark.driver.blockManager.port  20100
spark.blockManager.port         20200
spark.ui.port                   20300
spark.port.maxRetries           99
```

| Range | Socket | Direction |
|---|---|---|
| 20000-20099 | driver RPC | server ↔ server, both directions |
| 20100-20199 | driver BlockManager | server ↔ server, both directions |
| 20200-20299 | executor BlockManager | server ↔ server, both directions |
| 20300-20399 | driver web UI | operator |

Each application takes the next free port from the base; `spark.port.maxRetries 99`
keeps it inside the 100-port range. The Spark daemons (master, worker, history
server, Livy) are started with `-Dspark.port.maxRetries=0`, which overrides the
file, so their own allocated ports are unaffected. `node-prep` reserves
`20000-20399` from the ephemeral pool.

**Existing clusters.** Spark page → `Configure` → `spark-defaults.conf` tab →
`Add a key that is not listed` for each of the five keys → `Apply & Restart Cluster`.
The REST equivalent is `POST /admin/api/spark/<id>/config` with
`{"properties":{...}}`. The values are kept in the cluster record. Livy sessions
opened before the restart keep their random ports — recreate them.

## Host-awareness

Two instances on **different** hosts can have the same port. The allocator scope is per-host — every host has its own occupied-port set. This is what makes the small-cluster layout (master + NM + several components on a single host) work: ports collide within a host but not across hosts.

Occupancy of a host comes from three sources:

1. **Managed component instance config** — every `port`-shaped field in the persistent `ComponentInstance` record on that host (`webuiPort`, `adminPort`, `rpcPort`, …).
2. **Chango itself** — the master admin / internal port and the chango-bundled ZK ports (`2181 / 2888 / 3888`) are reserved on every master host. The node manager's internal port is reserved on its host.
3. **In-flight reservations** — the allocator session reserves ports it has handed out for the duration of a single provision call, so a multi-role install (ZK + master + worker) does not hand the same port to two of its own roles.

The "chango-itself" reservation is what prevents the most common foot-gun: installing a component ZK (Ontul, Mium, ItdaStream) on the same host as a chango master used to silently collide on `:2181`. Now the component's ZK is automatically pushed to the next free port in its band — typically `:2182 / :2889 / :3889`.

## Sessions

Provisioners allocate ports inside a **session** (`PortAllocator.Session`). A session is one provision-or-scale operation; ports it hands out are remembered for the life of that session so a later `allocate` in the same call does not reuse them. Once the operation persists the new `ComponentInstance` records, the session ends — subsequent operations see the freshly-persisted ports through source 1 (managed component config) above.

## The kernel can hand out a band port as an ephemeral one

A band keeps chango's own components from colliding. It does not stop the
kernel from handing one of those ports to an **outbound connection** as its
source port.

Storage tuning commonly widens the ephemeral range to the whole space:

```
net.ipv4.ip_local_port_range = 1024 65535      # what the MinIO guide recommends
```

On a host shared with components, every port chango hands out is then eligible.
When the kernel picks one, the component that owns it fails to bind:

```
java.net.BindException: Address already in use                    ← Flink JobManager, 8980
ERROR Leaving listener thread for address cp-1:3890 after 3 errors ← ZooKeeper election
```

And `ss -ltnp` is **empty** seconds later, because the squatter was a transient
client socket. Restarting works. So it reads as an environment flake, gets
written off, and comes back at the next cluster start — which is exactly how it
behaved here until the ephemeral range was the thing someone looked at.

`node-prep` reserves the bands from the port table:

```bash
cat /proc/sys/net/ipv4/ip_local_reserved_ports
#   2181-2380,2888-3087,3888-4087,5432-5631,8080-8379,8480-9379,
#   18080-18699,18890,19081-19519,19998-20399
```

`19998-20399` is `19998-19999` (platform internal) and `20000-20399`
([Spark job ports](#spark-job-ports)) merged by the kernel. The list is the
ansible variable `chango_node_prep_reserved_ports`, written to
`/etc/sysctl.d/99-chango.conf`. To add `20000-20399` on an existing install, see
[Node Preparation](../installation/node-preparation.md#adding-the-spark-job-ports-to-an-existing-install).

A reservation blocks **automatic** allocation only; an explicit bind still
works, which is what components do. The role reads the value back from `/proc`
and asserts, because a rejected value leaves the file on disk and the play
green — old kernels and over-long lists both fail that way.

"Open in the firewall" and "reserved from the ephemeral pool" are different
things and both are needed. The firewall decides what may come in; this decides
what this host will not use on its way out.

## Failure mode

If a band is fully exhausted on a host the allocator throws `IllegalStateException` with a message like:

```
no free 3-port block for band 'ontul-master' on host 10.0.0.11 within [18080, 18280)
```

This is a deliberately loud failure — collapsing into "let's overlap" silently is much worse. The fix is either:

- Move the new instance to a less-loaded host, or
- Widen the band in `chango.properties` (`chango.component.port.ontul-master.range = 500`), or
- Delete an unused component instance that has been sitting on the host.

## A component that moves its own port

The allocator decides where an instance listens. A component that *re-decides
on its own* breaks that, and the result lands on its neighbour rather than on
itself.

Spark is the case in point: a daemon that cannot bind its assigned port moves to
the next one (`spark.port.maxRetries`, default 16) and comes up looking healthy.
After a whole-cluster restart a history server did exactly that — it took the
port assigned to Livy, so Livy could not start, while the history server
reported success.

chango now passes `-Dspark.port.maxRetries=0` to every Spark role. Failing in
place is reported in the instance's status and log; taking a neighbour's port
surfaces as a different component's outage, which is much harder to trace.

When a port looks wrong, compare the assignment with the actual bind rather than
trusting either alone:

```bash
curl -sS $BASE/admin/api/components -H "Authorization: Bearer $TOK" \
  | jq -r '.[] | select(.clusterId|startswith("spark")) | "\(.instanceId) \(.config)"'
sudo ss -ltnp | grep -E ':3000[01]'
```

## Component nginx ports

The `*-nginx` bands start at 19200 and their bases are spaced 20 apart, so each component's proxy has a predictable place to look for.

Note what that does **not** mean: the bases are 20 apart but the default range is 200, so the nominal windows overlap. Collisions still cannot happen — occupancy is derived by scanning every live instance on the host, not by trusting band boundaries — but a component's nginx can legitimately land outside the 20-port stretch after its base if the host is busy.

For a firewall rule, that leaves two honest options:

- Open each band from its base for the full range (`19200–19399` for ShannonStore's). Wide, but no re-request when a component is added.
- Pin the windows first, by narrowing the range so they really are disjoint:

    ```properties
    chango.component.port.shannonstore-nginx.range = 20
    chango.component.port.ontul-nginx.range       = 20
    ```

    Then the band is exactly the stretch the rule names, and an exhausted band fails loudly at install time instead of quietly using a port nobody opened.

Either way, the ports actually allocated are recorded in each instance's config and readable from the admin UI or `GET /admin/api/clusters/<id>` — which is the list to hand a security team as installed-state evidence, rather than the bands above.
