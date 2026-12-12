# Cluster Operations

Day-2 operations for the chango cluster itself — the chango master, the bundled ZooKeeper, the node managers. After the initial ansible install, the operator drives lifecycle actions with the playbooks `start.yml`, `stop.yml` and `restart.yml` from the control node (or the shell scripts under `/opt/chango/bin/` on a manual install). After a reboot, the control node's boot-recovery unit brings the platform back and the leader master brings the components back — see [Reboot recovery](#reboot-recovery).

## The two things the operator always supplies

Every chango startup needs two things, both supplied by the operator:

1. **The cluster master key.** Same value across all hosts and across all restarts; keep it in your secret manager. On an ansible install the control node keeps it in `/opt/chango/conf/master.key` (`0600`) and the playbooks hand it to every host; with the shell scripts it is an environment variable on the shell that launches the JVM.
2. **The shell script for the role you are starting**, run as the `chango` user.

Without `CHANGO_MASTER_KEY` in the environment, `bin/start-master.sh` and `bin/start-node-manager.sh` will start the JVM but the KMS init will fail and the process will exit. With the wrong key, the same failure happens but a step later — the RocksDB stores cannot be decrypted.

## Start / stop / restart — chango master + ZK

On the master host:

```bash
# As root or via a sudoers account
export CHANGO_MASTER_KEY=<from your secret store>

# Start ZooKeeper first
sudo -u chango -E /opt/chango/bin/start-zk.sh \
    -Dchango.zk.serverList=<zk-quorum>

# Then the chango master
sudo -u chango -E /opt/chango/bin/start-master.sh \
    -Dchango.zk.serverList=<zk-quorum>
```

The scripts daemonize the JVM with `nohup &` and write the pid to:

- `/opt/chango/bin/zookeeper.pid`
- `/opt/chango/bin/master.pid`

Stop is the inverse (no master key needed for stop):

```bash
sudo -u chango /opt/chango/bin/stop-master.sh
sudo -u chango /opt/chango/bin/stop-zk.sh
```

Restart is stop + start in the same shell with the master key exported.

## Start / stop — chango node manager

On every node manager host:

```bash
export CHANGO_MASTER_KEY=<from your secret store>
sudo -u chango -E /opt/chango/bin/start-node-manager.sh \
    -Dchango.zk.serverList=<zk-quorum>
```

`start-node-manager.sh` refuses to start without a ZooKeeper address from the
environment, `-Dchango.zk.serverList` or `conf/chango.properties`. A
`localhost:2181` (or this host's own name) in the properties file is accepted
when something is actually listening on that port on this host — chango puts a
ZooKeeper on every control-plane node, so that is the normal case. It used to be
refused unconditionally, which is how a self-patch that restarted a node manager
without `CHANGO_ZK_SERVERLIST` left the host with no node manager. (The script
lives in `bin/`, which patches do not carry; it arrives with a new bundle.)

The pid file is `/opt/chango/bin/node-manager.pid`. Stop:

```bash
sudo -u chango /opt/chango/bin/stop-node-manager.sh
```

A node manager restart costs no component downtime — managed component processes (Trino, Spark, …) keep running, and the NM re-attaches to them by reading their pid files when it starts again.

## Reboot recovery

On an ansible install (default `chango_systemd_enabled: true`) the cluster comes back after a reboot in two stages, with nothing to type:

| Stage | Who | What |
|---|---|---|
| ① Platform | the **control node**'s systemd unit `chango-platform-boot` | runs `start.yml` from the ansible directory used for the install: ZooKeeper → masters → node managers on every host |
| ② Components | the leader master, in-process | starts every cluster according to its recorded **desired state**, in dependency order, one at a time, waiting for `RUNNING` |

- The **control node** is where `install.yml` ran (the first master, holding the unpacked bundle). The unit and the master key file (`/opt/chango/conf/master.key`) exist only there.
- At boot the unit checks the key file, waits until every inventory host answers SSH (up to `chango_boot_wait_seconds`, 15 minutes), then runs `start.yml`; on failure it retries after `chango_boot_retry_interval` (2 minutes), `chango_boot_attempts` (3) times in all.
- **When only another node reboots**, the control node's heal timer `chango-platform-heal.timer` (`chango_heal_enabled`, every `chango_heal_interval` = 5 minutes) runs `start.yml`; whatever is already running is skipped, so normally it does nothing. Once that node's node manager is back, the leader starts the instances on it.
- **A host stopped on purpose with `stop.yml` stays stopped.** `stop.yml` records it in `.platform-stopped-hosts` in the control node's ansible directory, and neither the boot unit nor the heal timer starts it. `start.yml --limit <host>` starts it and takes it off the list. Stop platform processes with `stop.yml` — a process stopped with `bin/stop-*.sh` is not on the list and comes back a few minutes later.
- **Desired state** = the last `Start` / `Stop` a person issued (screen, API, or a `Configure` restart). A cluster stopped on purpose stays stopped after a reboot.
- Order (`chango.autostart.order`): relational DB → catalog → object storage → IAM engine → lakebase → query engine → gateway → messaging (controllers, brokers, registry, Connect) → streaming → distributed processing → stream processing → workflow → agent → UI proxy.
- The leader waits for every node manager that hosts components (`chango.autostart.node.wait.ms`, 5 minutes). It does the same when leadership changes. If one cluster fails 3 times in a row within 30 minutes (`chango.autostart.max.attempts`, `chango.autostart.retry.window.ms`), autostart gives up on it and records `GAVE_UP`; `Start` (or `Stop`) on that cluster from the screen resets the count.

**Check it.** On screen: the settings icon → **`Topology`** shows `Masters (n)` and `Node Managers (n)` matching the hosts, and each component's cluster table shows `RUNNING` (or `STOPPED` for what was stopped on purpose). On the hosts:

```bash
# control node
sudo systemctl status chango-platform-boot --no-pager            # Active: active (exited)
sudo journalctl -u chango-platform-boot -b --no-pager | grep chango-platform-boot
#   chango-platform-boot: all inventory hosts answer ssh
#   chango-platform-boot: platform started (attempt 1). …
sudo journalctl -u chango-platform-heal --since '1 hour ago' --no-pager | grep chango-platform-heal

# leader master — log path is chango_log_dir
sudo grep 'autostart:' <chango_log_dir>/chango.log | tail -40
#   autostart: all 3 node manager(s) hosting components are ready
#   autostart: polaris/polaris-1 — starting cluster
#   autostart: spark/spark-2 — SKIP_STOPPED (desired STOPPED)
#   autostart: done in 184 s — started 9, failed 0, skipped 3

curl -s $BASE/admin/api/autostart -H "Authorization: Bearer $TOK" | python3 -m json.tool
#   lastPass.items[] — type · target · action · result
#   recentNodeRecoveries[] · gaveUp[] · retrying[]
```

| `action` | Meaning |
|---|---|
| `START_CLUSTER` · `START_MEMBERS` | started (`result` is `started` / `failed`) |
| `SKIP_STOPPED` | desired state is stopped — someone stopped it on purpose |
| `SKIP_RUNNING` | already running |
| `SKIP_BUSY` | someone was starting or stopping it at that moment |
| `SKIP_NO_NODE` | its node is not back yet — started when the node manager rejoins |
| `GAVE_UP` | repeated failures — `Start` (or `Stop`) it from the screen to re-enable |

**If the control node's key file is gone**, the unit stops with the reason and does not retry (`Active: failed … status=78/CONFIG`, journal: `master key file /opt/chango/conf/master.key does not exist — the platform is not started automatically.`). Run `ansible-playbook -i inventory.yml start.yml` — it asks for the key — and the leader then starts the components.

### Turning it off

| Switch | Where | Effect |
|---|---|---|
| Boot recovery | `chango_systemd_enabled: false` in `group_vars/all/99-site.yml`, then `start.yml` | removes the unit and the heal timer from the control node |
| Heal timer only | `chango_heal_enabled: false` (interval `chango_heal_interval`, e.g. `"10min"`), then `start.yml` | the boot unit stays; a node that reboots alone stays down until `start.yml --limit <host>` |
| Standby copy | `chango_standby_copy: false` (target `chango_standby_host`, blank = the second master), then `start.yml` | the copy is no longer refreshed |
| Component autostart | `chango.autostart.enabled = false` in each master's `conf/chango.properties` (or `chango_extra_properties`), then `restart.yml` | the platform comes up, components stay stopped |

```bash
sudo systemctl list-unit-files 'chango-*' --no-pager
#   chango-platform-boot.service  enabled
#   chango-platform-heal.service  static
#   chango-platform-heal.timer    enabled
```

### When the control node is lost

While the other hosts are up the platform keeps running: with two or more masters leadership moves to a survivor, and ZooKeeper keeps a majority. Roles spread over several nodes keep serving, and nginx fronts drop dead backends within 120 seconds. Instances that existed only on the lost node stop until it returns.

If another node reboots in the meantime, start it from the **standby copy** that install and start keep on the second master (same path, marked by `.standby-copy`, no key file). Type the master key from your secret store:

```bash
# on the second master, as the install account, in the same path as on the control node
cd <bundle>/chango-<version>/ansible
cat .standby-copy
ansible-playbook -i inventory.yml start.yml --limit 'node-2.example.com,node-3.example.com'
#   master key file path [Enter = default]:          ← Enter
#   or type the master key (Enter to use the file):  ← the key from your secret store
```

Put only live hosts in `--limit`, at least one master among them. When the control node returns, run `start.yml` there once — running processes are skipped and the standby copy is refreshed. If it never returns, make the standby host the new control node: delete `.standby-copy` there, recreate the key file (`/opt/chango/conf/master.key`, `0600`), and run `start.yml` — the unit and timer move there and the copy goes to the next master.

!!! tip "Spread single-instance roles"
    PostgreSQL, the Spark master, the Flink JobManager and the workflow master each run as one instance. Put them on different nodes, and run the roles that can scale (Polaris servers, Ontul masters, Kafka brokers, Trino workers) on two or more nodes, so losing one node does not stop them all.

### Starting by hand

With boot recovery off, on a manual install, or for a cluster autostart left as `failed` / `GAVE_UP`: bring up the platform, then the components in dependency order.

```bash
# 1. control plane — from the control node
cd <bundle>/chango-<version>/ansible
ansible-playbook -i inventory.yml start.yml -e master_key_path=/opt/chango/conf/master.key

# 2. components — in dependency order
for c in "components/pg-1" "polaris/polaris-1" "ontul/ontul-1"          "trino/trino-1" "trino/trino-2" "trino-gateway/tg-1"          "kafka/kafka-1" "spark/spark-1" "flink/flink-1"          "kiok/kiok-1" "ui-proxy/uiproxy-1"; do
  curl -s -X POST "$BASE/admin/api/$c/start" -H "Authorization: Bearer $TOK"
done
```

Order matters. Something started before what it depends on comes up and dies
seconds later.

`restart.yml` is `stop.yml` followed by `start.yml`, and it checks the master
key **before** stopping anything. The path given with `-e master_key_path=…` is
read **on the control node** (where the playbook runs) and handed to every host;
if it cannot be read there, the playbook stops with nothing stopped and suggests
the path the install writes, `-e master_key_path=/opt/chango/conf/master.key`.
Without `-e`, `start.yml` prompts for the key.

!!! note "`UNKNOWN` while a node manager is away"
    When a node manager has not answered status checks for 120 seconds
    (`chango.master.node.unknown.grace.ms`), its instances — and their clusters —
    are shown as `UNKNOWN` instead of the last stored state, until it answers
    again. This is display only; nothing is written.

Check the inventory before you use it. A bundle ships several, and one that was
copied from another environment will have the wrong addresses:

```bash
hostname -I                                    # what this host actually is
grep ansible_host <bundle>/ansible/inventory*.yml
```

## Rolling restart

For an HA cluster (more than one master), restart followers first, then the leader.

```bash
export CHANGO_MASTER_KEY=<from your secret store>

# 1. On each follower host, in turn:
sudo -u chango /opt/chango/bin/stop-master.sh
sudo -u chango -E /opt/chango/bin/start-master.sh -Dchango.zk.serverList=<zk-quorum>
# wait until the master is back to `ready = true` in the admin UI before moving on

# 2. Finally, the leader:
sudo -u chango /opt/chango/bin/stop-master.sh
sudo -u chango -E /opt/chango/bin/start-master.sh -Dchango.zk.serverList=<zk-quorum>
```

Leadership hands off to one of the followers on stop; when the old leader comes back up the **sticky-leader** mechanism re-elects it without a leadership toggle. The leader writes a `master-leader-preferred:<expiresAt>` hint to ZK during its graceful stop; any follower that receives `takeLeadership` while the hint is fresh yields back during the `deferenceWindowMs` window so the original leader can reclaim leadership on restart. See [Sticky Leader Election](../features/sticky-leader.md) for the two mechanisms (cold-start deference + hot-restart sticky-back) and the ZK znodes.

Node managers can be restarted in any order — the order does not affect cluster availability.

## Add another node manager

The bundle ships `ansible/add-nodemanager.yml` for this. It does the same `node-prep` + Java 17/25 + nginx + Python 3.11 + chango distribution + first-boot start as the initial install, but **never stages the master key on disk** — the playbook prompts you for it interactively and passes it through to first-boot start in memory only. The new host joins the cluster and registers in ZooKeeper; the admin UI sees it within seconds.

### Recommended — `ansible add-nodemanager.yml`

1. Add the new host to your existing inventory under `chango_nodemanagers:`.

2. Run the playbook limited to the new host (from the ansible controller, with the chango tarballs staged the same way as initial install):

   ```bash
   ansible-playbook -i inventory.yml add-nodemanager.yml --limit <new-host>
   ```

3. The playbook prompts for `CHANGO MASTER KEY` — type the same value you used at first install (you should be holding it in your secret manager). The key is `private` (not echoed) and never persisted on disk on the new host.

That is it. The new NM is registered + ready when the playbook returns. Verify with the REST snippet at the bottom of this page.

### Manual fallback

If you cannot use ansible (air-gapped maintenance host with no controller, recovering one offline node, etc.):

1. **Prepare the host** per [Node Preparation](../installation/node-preparation.md).
2. **Install Java 17 and 25** at `/opt/java-17` and `/opt/java-25` (17 for chango self and most components including Spark/Livy, 25 for Trino if this NM might host a Trino coordinator/worker), and Python 3.11 for PySpark — see [Manual Install](../installation/manual.md#2-install-java-17-and-java-25).
3. **Copy the chango distribution** onto the new host (the same lean tarball used at install).
4. **Create the `chango` user** and base directories:

   ```bash
   sudo groupadd -r chango || true
   sudo useradd -r -g chango -s /bin/bash -d /opt/chango -M chango || true
   sudo install -d -o chango -g chango /opt/chango /var/lib/chango /var/log/chango
   ```

5. **Extract chango** under `/opt/chango` and chown to chango.
6. **Grant passwordless sudo** for the chango user:

   ```bash
   echo 'chango ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/chango
   sudo chmod 0440 /etc/sudoers.d/chango
   ```

7. **Start the node manager** with the cluster master key in the environment:

   ```bash
   export CHANGO_MASTER_KEY=<from your secret store>
   sudo -u chango -E /opt/chango/bin/start-node-manager.sh \
       -Dchango.zk.serverList=<zk-quorum>
   ```

## Add another chango master

Multi-master mode is for control-plane HA. The bundle ships `ansible/add-master.yml` to do this end-to-end — it runs `node-prep` + Java 17/25 + chango install + first-boot start on the new host, prompts for the master key interactively (never writing it to disk on the new host), and is the recommended path. There is a manual fallback for environments where ansible is not an option.

### Recommended — `ansible add-master.yml`

**Prerequisite — extend the bundled ZooKeeper quorum first** (see "ZK quorum" below for the exact edits). The quorum must already contain the new server line before you start the new master.

1. Add the new host to your inventory under `chango_masters:` with a distinct `chango_master_zk_id`.
2. Run the playbook limited to the new host:

   ```bash
   ansible-playbook -i inventory.yml add-master.yml --limit <new-master-host>
   ```

3. Type the same `CHANGO MASTER KEY` you used at first install when prompted (or set `CHANGO_MASTER_KEY` in the controller's environment for non-interactive runs — the prompt uses that as its default).

The new master joins the live ZK quorum and shows up in the admin UI's **Cluster → Nodes** within seconds.

### Manual — a second master on a *new* host

If you cannot use ansible:

Same steps as the manual NM install above up through "Grant passwordless sudo" (which already covers Java 17 and 25), then:

```bash
export CHANGO_MASTER_KEY=<from your secret store>
export JAVA_HOME=/opt/java-17

# Start bundled ZooKeeper on the new host (extend the quorum — see "ZK quorum" below)
sudo -u chango -E /opt/chango/bin/start-zk.sh \
    -Dchango.zk.serverList=<extended-quorum>

# Start chango master
sudo -u chango -E /opt/chango/bin/start-master.sh \
    -Dchango.zk.serverList=<extended-quorum>
```

### A second master on the *same* host

Chango masters are multi-per-host. To run two on the same host, pick distinct admin / internal ports for the second one:

```bash
export CHANGO_MASTER_KEY=<from your secret store>

sudo -u chango -E /opt/chango/bin/start-master.sh \
    -Dchango.master.admin.port=8090 \
    -Dchango.master.internal.port=20000 \
    -Dchango.zk.serverList=<zk-quorum>
```

`bin/chango-common.sh` automatically suffixes the pid file with the admin port (`master-8090.pid`), so the two instances coexist without colliding on the pid.

### ZK quorum

Adding a master means extending the bundled ZooKeeper quorum (an odd-count ensemble — 1, 3, 5). This is a manual step today:

1. Edit `/opt/chango/conf/zk/zoo.cfg` on **every** existing master host to add the new server (`server.<id>=<host>:<peerPort>:<leaderPort>`).
2. Write `<id>` into `/var/lib/chango/zookeeper/myid` on the new master host.
3. Restart `chango-zk` on every master host, rolling.
4. Then start the new master.

For a single-master cluster you do not need to touch ZK quorum config — the ZK ensemble is already a one-node quorum.

## Verifying

After any start, sanity-check from the admin UI's Cluster → Nodes page (or REST):

```bash
TOK=$(curl -s http://<master>:8080/admin/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<pw>"}' | jq -r .accessToken)

curl -sH "Authorization: Bearer $TOK" http://<master>:8080/admin/api/nodes/masters
curl -sH "Authorization: Bearer $TOK" http://<master>:8080/admin/api/nodes/node-managers
```

Every entry should show `ready = true`. Exactly one master should show `isLeader = true`.

## Resetting a cluster

To wipe a chango cluster back to first-boot state (test / demo / disaster):

```bash
# On every chango host — stop everything
sudo -u chango /opt/chango/bin/stop-node-manager.sh
sudo -u chango /opt/chango/bin/stop-master.sh         # master hosts only
sudo -u chango /opt/chango/bin/stop-zk.sh             # master hosts only

# Wipe RocksDB stores and ZK data on the master hosts
sudo rm -rf /var/lib/chango/{kms,iam,metadata,zookeeper}/*

# Start fresh — first start re-creates the default admin/admin user
export CHANGO_MASTER_KEY=<from your secret store>
sudo -u chango -E /opt/chango/bin/start-zk.sh -Dchango.zk.serverList=<zk-quorum>     # master
sudo -u chango -E /opt/chango/bin/start-master.sh -Dchango.zk.serverList=<zk-quorum> # master
sudo -u chango -E /opt/chango/bin/start-node-manager.sh -Dchango.zk.serverList=<zk-quorum>  # every host
```

Component install dirs under `/opt/components/` are not removed by this — wipe them separately if you want a clean component slate too.

This is destructive; for HA, do the wipe on every master at the same time, otherwise a still-running follower will push stale state back when the wiped master rejoins.

## Cluster readiness

The admin REST API refuses non-auth routes until the cluster is "ready":

- The leader is elected, has decrypted its KMS / IAM / metadata stores, and has written `/chango/leader-ready`.
- Every non-leader master has done a mandatory pull from the leader (KMS + IAM + metadata + patch library), marked itself ready under `/chango/nodes/masters/<id>`, and `/chango/cluster-ready = true` has been written by the leader.
- ZooKeeper quorum is reachable.

Until then, requests return `503` with a JSON body identifying which precondition is unmet. The admin UI shows a "cluster starting" splash.

The readiness gate timeout is `chango.cluster.readiness.timeout.ms` (default 120 000). On master startup, the master logs `Cluster ready` once the gate opens; if it stays closed past the timeout the master exits with a non-zero status. You will see it in `/var/log/chango/master.log` and the pid file goes stale — re-run `bin/start-master.sh` after fixing the underlying issue.

See [Cluster Readiness](../features/cluster-readiness.md) for the full flow (leader / non-leader paths, every ZK znode, per-master ready flag) and [Leader Forwarding](../features/leader-forward.md) for how follower masters relay mutating admin traffic to the leader once readiness opens.

## Config endpoint and instance state

`POST /admin/api/<comp>/<id>/config` (and any file-write endpoint on a component instance) is refused only while the instance is `STARTING` or `STOPPING`, or when its node manager cannot be reached — both `400 Bad Request`. `RUNNING`, `STOPPED`, `ERROR` and `INSTALLED` instances accept it; a stopped process reads the new file at its next start. That is what lets a cluster whose configuration broke its own startup be repaired from **Configure** instead of reinstalled. See [Config Change Gate](../features/config-runtime-only.md).

For values you need from the very first start (heap size, custom properties), use the install-time `properties` map + per-role JVM config — not the config endpoint.
