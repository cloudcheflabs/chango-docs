# Automated Install (Ansible)

This page brings up a chango cluster with the ansible playbooks shipped in the bundle. Use it for any multi-host install you intend to keep running. Scaling the cluster out later (adding a master or a node manager) also uses ansible — `add-master.yml` and `add-nodemanager.yml`.

The end state is identical to the [manual install](manual.md): masters running on the chosen master hosts, a bundled ZooKeeper quorum on the chosen ZK hosts (master and ZK groups may overlap but no longer have to), a node manager on every host that runs component workloads, and — on the control node only — the master key file and the boot-recovery unit that brings the platform back after a reboot (see [Cluster Operations — Reboot recovery](../operations/cluster-operations.md#reboot-recovery)).

## What ansible does — and what it does not

The bundle ships these playbooks:

| Playbook | Purpose |
|---|---|
| `install.yml` | First-time cluster bootstrap — node prep + Java 17/25 + nginx + Python 3.11 + chango distribution + first-boot start on every host, then the boot-recovery unit on the control node and a standby copy of the ansible directory on the second master. |
| `add-master.yml` | Add a chango master to an existing cluster. |
| `add-nodemanager.yml` | Add a node manager to an existing cluster. |
| `remove-nodemanager.yml` | Remove a node manager (`--limit <host>` is required). |
| `start.yml` / `stop.yml` / `restart.yml` | Start (ZooKeeper → master → node manager) or stop (the reverse) the chango processes on every host — not the managed components. See [Cluster Operations](../operations/cluster-operations.md). |
| `uninstall.yml` | Stop chango and remove it from every host — see [Uninstall](#uninstall-uninstallyml). |

Upgrades are not ansible's job — see [Upgrade](../operations/upgrade.md) and the [Patch System](../features/patch-system.md).

The **control node** is the host you run the playbooks from — the first master, where the bundle is unpacked. It is the only host that keeps the master key on disk: `install.yml` writes it to `/opt/chango/conf/master.key` (`0600`, `chango_master_key_file`), and `start.yml`, `restart.yml` and the boot-recovery unit read it from there and hand it to every other host in memory. No other host holds a key file or a systemd unit. At first install ansible also stages a one-time copy at `/opt/chango/.master-key-bootstrap` on the master host; move the value into your secret manager and delete that file. To keep no key file at all, set `chango_write_master_key_file: false` — the platform then does not come back by itself after a reboot, and `start.yml` asks for the key.

## Topology (default — 2 masters + 3 ZK + 3 NMs)

The default install layout is HA-from-day-one: **2 chango masters + 3-node ZooKeeper quorum + 3 node managers** on three hosts. Master and ZK groups are independent — master count is decoupled from ZK count so the quorum sizing is not driven by HA-master sizing.

| Host | chango_masters | chango_zookeepers | chango_nodemanagers |
|---|---|---|---|
| host1 | ✓ (zk_id=1) | ✓ (zk_id=1) | ✓ |
| host2 | ✓ (zk_id=2) | ✓ (zk_id=2) | ✓ |
| host3 | — | ✓ (zk_id=3) | ✓ |

Why this default:
- **2 masters** — leader-election + failover (a single-master cluster has no HA). One leader, one warm follower.
- **3 ZK nodes** — a write-quorum of 2 (majority of 3), so any single host loss keeps the cluster operational. A 2-node ZK quorum needs both nodes alive and is worse than a single node for availability.
- **3 NMs** — every host that should run component workloads (Trino workers, Ontul masters/workers, Shannon data nodes, etc.). NM is singleton-per-host.

Hosts can also be added later via `add-master.yml` / `add-nodemanager.yml` (see the bottom of this page). The chango-zookeeper role does not have a dedicated `add-` playbook — see the *Adding a ZK node later* section.

Each host's `chango_master_zk_id` and `chango_zk_id` is a distinct positive integer. When a host is in both groups (host1, host2 in the table above) the two ids may be the same value (the master role's id only matters to chango's own master election; the ZK id is the actual ZooKeeper quorum `myid`). Keep them aligned for sanity — it makes the inventory easier to read.

## The install artifact: download → bundle → ansible

Chango is a closed-source product. You never clone a repository — you **download a signed release tarball** from the cloudcheflabs distribution, **assemble a bundle** from it on a machine with internet access, then **carry that bundle to the cluster** and let ansible install it. The whole pipeline is three steps:

```
download  chango-3.1.0.tar.gz                 (lean — chango software only, a few hundred MB)
   │
   ▼  bash build-with-comps/build-with-comps.sh   (downloads JDKs + every component package)
bundle    chango-bundle-3.1.0/                 (a directory holding two tarballs)
          ├── chango-3.1.0.tar.gz              → node-manager hosts (lean)
          └── chango-with-comps-3.1.0.tar.gz   → master host (chango + JDKs + components)
   │       (also tarred as chango-bundle-3.1.0.tar.gz for air-gapped transfer)
   ▼  ansible-playbook -i inventory.yml install.yml
install   masters + ZK quorum + node managers, all first-booted
```

Why two tarballs: node managers only need the chango runtime (the master ships component binaries to them over the internal NIO protocol at component-install time), while the master also carries the JDKs and the component packages that ansible installs and that the master later distributes. `build-with-comps.sh` produces both. The lean tarball is packed inside the package, in the node-manager role's `files/` directory; the with-comps tarball stays **next to** the unpacked package in the bundle directory — a tarball cannot contain itself, and nesting the previous build there only added 5.5 GB of unread copy to the media and to every master's disk. `install.yml` looks in both places (the role's `files/` and the bundle directory two levels above `ansible/`), so there is no manual copying.

## 1. Download the lean release and build the bundle

Do this on a machine **with internet access** — typically the future master host, or a staging box if the cluster is air-gapped. Download the lean release tarball from the cloudcheflabs distribution (no git, no registry login):

```bash
curl -L -O https://github.com/cloudcheflabs/chango-pack/releases/download/chango-archive/chango-3.1.0.tar.gz
tar -xzf chango-3.1.0.tar.gz
cd chango-3.1.0
```

Now assemble the bundle. `build-with-comps.sh` downloads the two JDKs (Java 17 for chango and most components including Spark and Livy, Java 25 for Trino), the nginx and Python 3.11 RPMs, and every component package (Spark, Livy, Flink, Kafka, Debezium, Schema Registry, Trino, Polaris, PostgreSQL, ansible-core, plus the cloudcheflabs components ShannonStore / NeoRunBase / ItdaStream / Ontul / Kiok / Mium), then packs everything into one place:

```bash
bash build-with-comps/build-with-comps.sh
```

When it finishes you have, **next to** the `chango-3.1.0/` directory:

```
chango-bundle-3.1.0/
├── chango-3.1.0.tar.gz              # lean — for node-manager hosts
├── chango-with-comps-3.1.0.tar.gz   # + JDKs + components — for the master host
├── checksums.sha256                 # digests of the two tarballs above
├── component-inventory.tsv          # products: version, digest, licence, source
├── component-inventory.json         #   the same, CycloneDX
└── sbom/                            # libraries inside chango's own jars
chango-bundle-3.1.0.tar.gz           # the directory above, tarred, for air-gapped transfer
chango-bundle-3.1.0.tar.gz.sha256    # its digest — outside the archive on purpose
```

Leave the media as it unpacks — the two tarballs and `chango-bundle-3.1.0.tar.gz` side by side is the layout `install.yml` expects. The bundle discovery stops instead of guessing in two cases:

- **nothing found** — it names the two places it looked (`roles/<role>/files` and the bundle directory); run ansible from inside the unpacked media;
- **more than one file matches and their contents differ** — it lists every full path with its `sha1`. The same file found in both places is normal and passes; two *different builds* under the same name (an earlier delivery left one directory up is the common case) used to be resolved by silently picking one. Remove the one you do not mean to install.

The lean pattern `chango-*.tar.gz` does not match `chango-with-comps-*.tar.gz` or the media tarball `chango-bundle-*.tar.gz` sitting beside it.

The checksums and the two bills of materials are what a customer's import-approval process asks for. Verify the media before opening it:

```bash
sha256sum -c chango-bundle-3.1.0.tar.gz.sha256
```

See [Checksums & Bill of Materials](bill-of-materials.md) for the rest — what each file covers, why the digests stop where they do, and which licences are worth flagging before a security review rather than during one.

The download is idempotent — re-running `build-with-comps.sh` skips files already present, so an interrupted build resumes cheaply. Force a re-download by deleting the target file first.

### Bundling only the components you need

The full bundle is about 7 GB compressed because it carries every component in the catalogue. A deployment that installs a subset has no reason to move all of it across an air gap.

Stage only what you need under `components/`, then skip the download entirely:

```bash
CHANGO_SKIP_DOWNLOAD=1 bash build-with-comps/build-with-comps.sh
```

The installer verifies that every expected component directory extracted non-empty — a guard against a truncated multi-gigabyte extract, which otherwise surfaces much later as a component that cannot be installed. Tell it what to expect so a deliberate subset is not mistaken for a broken extraction:

```yaml
# inventory.yml
all:
  vars:
    chango_expected_components:
      - postgresql
      - shannonstore
```

Leave it unset for a full bundle; the default lists the whole catalogue.

## 2. Carry the bundle to the controller and extract it

If the controller is the same connected machine you built on, skip to step 3. For an **air-gapped cluster**, copy the single bundle tarball across the boundary, then extract the with-comps tarball (it carries the full `ansible/` layout with role `files/` pre-staged) on the controller:

```bash
# on the air-gapped controller
tar -xzf chango-bundle-3.1.0.tar.gz
tar -xzf chango-bundle-3.1.0/chango-with-comps-3.1.0.tar.gz
cd chango-3.1.0
```

The lean `chango-3.1.0.tar.gz` inside the bundle is what the playbook pushes to the node-manager hosts — you do not extract it by hand.

!!! note "Disk on the control node"
    The control node needs room for the bundle on top of its normal sizing: the bundle tarball (about 7 GB), the unpacked bundle directory (about 14 GB), and the component packages each master unpacks under `/opt` (about 10 GB). Keep **30 GB or more** free for this. The bundle tarball can be deleted after the install; keep the unpacked bundle directory — its `ansible/` is used for start, stop, node additions and reboot recovery.

## 3. Install ansible-core on the controller

The bundle ships ansible RPMs for offline install:

```bash
mkdir -p /tmp/ansible-bundle
tar -xzf components/ansible/ansible-core-rocky9-x86_64.tar.gz -C /tmp/ansible-bundle
cd /tmp/ansible-bundle
sudo dnf install -y --disablerepo='*' ./*.rpm
ansible --version
```

If the controller has internet access, `sudo dnf install -y ansible-core` is equivalent.

## 4. Prepare the inventory

Copy the example and edit it:

```bash
cd ansible
cp inventory.yml.example inventory.yml
```

The shipped `inventory.yml.example` is already the 2-master + 3-ZK + 3-NM default. Edit `ansible_host` per host and you have a production inventory:

```yaml
all:
  vars:
    ansible_user: rocky
    ansible_ssh_private_key_file: ~/.ssh/your-key.pem
    ansible_python_interpreter: /usr/bin/python3
    ansible_ssh_common_args: '-o StrictHostKeyChecking=no'
  children:
    chango_masters:
      hosts:
        chango-host1:
          ansible_host: 10.0.0.11
          chango_master_zk_id: 1
        chango-host2:
          ansible_host: 10.0.0.12
          chango_master_zk_id: 2
    chango_zookeepers:
      hosts:
        chango-host1:
          ansible_host: 10.0.0.11
          chango_zk_id: 1
        chango-host2:
          ansible_host: 10.0.0.12
          chango_zk_id: 2
        chango-host3:
          ansible_host: 10.0.0.13
          chango_zk_id: 3
    chango_nodemanagers:
      hosts:
        chango-host1:
          ansible_host: 10.0.0.11
        chango-host2:
          ansible_host: 10.0.0.12
        chango-host3:
          ansible_host: 10.0.0.13
```

Notes:

- `ansible_host` is the **private IP** of each node. Chango uses private IPs for all internal connectivity.
- `chango_master_zk_id` distinguishes masters in chango's own leader-election bookkeeping; `chango_zk_id` is the ZooKeeper quorum `myid`. Both are distinct positive integers within their respective groups. When a host appears in both groups (host1 / host2 above), aligning the two ids makes the inventory easier to read but is not required.
- `chango_zookeepers` is the group that drives `zoo.cfg` membership. Adding or removing a host from the ZK quorum is a property of *this group*, not the masters group.
- A host that appears in `chango_zookeepers` but not in `chango_masters` (host3 above) runs ZK + NM only — chango master is not started there. Useful when you want a 3-node ZK quorum without paying for a third master.

### Single-host (eval / dev)

If you really want a single-box install (eval, lab, vagrant), drop both masters / zk count to 1 — put the same host into all three groups. `inventory-vagrant.yml` is shipped pre-wired for that.

## 5. Generate the cluster master key

Once, on the controller. At this point no JDK is installed yet (the playbook installs Java in step 6), so generate the key with `openssl`:

```bash
export CHANGO_MASTER_KEY=$(openssl rand -base64 48 | head -c 48)
```

Treat this value as a root credential — it is the root of trust for every secret chango stores, including the master keys of the managed products (Ontul, ShannonStore, …) it later installs.

Once the cluster is up (Java is now present), the shipped CLI gives you two things over the raw value:

```bash
export CHANGO_MASTER_KEY=<from your secret store>

# Confirm every master holds the SAME key without exposing it — run on each master:
/opt/chango/bin/chango-cli.sh master-key fingerprint

# Retrieve a managed product's own master key (gated by this fingerprint + the
# root-owned admin socket) — e.g. after installing Ontul or ShannonStore:
/opt/chango/bin/chango-cli.sh master-key list
/opt/chango/bin/chango-cli.sh master-key show --cluster <cluster-id>
```

Move the value into a real secret manager (Vault, AWS Secrets Manager, a hardware-backed password manager) immediately after first install. You must re-supply this **exact** value on every master / NM restart and at every later scale-out.

## 6. Run the install playbook

```bash
ansible-playbook -i inventory.yml install.yml
```

Besides address, bundle and firewall checks up front, the playbook runs these plays in order:

1. **`node-prep`** — SELinux disabled + ulimit + sysctl on every host (masters + ZK + NMs).
2. **`java17`** — extracts Java 17 to `/opt/java-17` on every host (chango self + most components, including Spark and Livy). Other JDK/JRE RPMs on the host are removed first unless `chango_remove_other_java: false`.
3. **`java25`** — extracts Java 25 to `/opt/java-25` on every host (Trino's runtime).
4. **`nginx`** — installs the bundled nginx RPMs (with the stream module) on every host; the front proxies need them.
5. **`python311`** — installs Python 3.11 (`/usr/bin/python3.11`) on node-manager hosts for PySpark; the OS `python3` is left alone.
6. **`chango-nodemanager` — extract only** — installs chango on the NM hosts with `chango_nodemanager_firstboot: false`, so the distribution is unpacked but the NM is **not** started yet. NM hosts **never** get the master key bootstrap file. Extracting here means the later plays (`chango-zookeeper`, `chango-master`) only add their role-specific files on top.
7. **`chango-zookeeper`** — renders `zoo.cfg` from the `chango_zookeepers` group + writes `myid` + first-boot starts ZK on each ZK host. Has to run after NM extraction and before master (which connects to ZK on startup).
8. **`chango-master`** — installs chango on the master hosts (idempotent over the NM extraction), writes the master key file on the control node (0600), starts master once with `CHANGO_MASTER_KEY` from the controller's environment. The master immediately connects to the ZK quorum that play 7 brought up.
9. **`chango-nodemanager` — first-boot start** — re-runs the NM role with `chango_nodemanager_firstboot: true`, now that the ZK quorum and a master leader exist, and starts every node manager. Each NM registers itself and shows up in the admin UI.
10. **Boot-recovery unit** — on the control node, installs `chango-platform-boot.service` and `chango-platform-heal.timer` (`chango_systemd_enabled`, `chango_heal_enabled`, both default `true`). See [Reboot recovery](../operations/cluster-operations.md#reboot-recovery).
11. **Standby copy** — copies the ansible directory (inventory, `group_vars`, `99-site.yml`; not the key file) to the same path on the second master (`chango_standby_copy`, default `true`), for when the control node is lost. Install ansible-core and SSH key access on that host too; the play recap reports `ansible: MISSING` or `ssh <host>: FAILED` when they are not there.

Expected runtime: 5 – 10 minutes for a 3-host cluster (component extraction dominates).

### Why the node-manager start is a separate, final play

A node manager that starts *before* the ZK quorum and the master leader exist cannot register itself. It notices the mismatch and self-shuts-down with `Expected state [STARTED] was [STOPPED]`, leaving the cluster reporting `nodeManagers: 0` and forcing the operator to restart every NM by hand after the install finished "successfully".

Splitting the NM role into **extract** (play 6) and **start** (play 9) removes that ordering hazard: `install.yml` on its own brings up masters *and* registered node managers, with no operator follow-up. The split is driven by the `chango_nodemanager_firstboot` variable, so one role serves both plays.

`add-nodemanager.yml` leaves that variable at its default (`true`) — when you add a host later the cluster is already running, so extract-and-start in a single pass is the correct behaviour there.

### How the master tarball reaches every master

The with-comps tarball is large (about 7 GB with the JDKs and every component package in it). Ansible's `unarchive` module deliberately does not push a file that size over its own connection, so the master role uses `remote_src: yes` — which requires the tarball to already be **on the master host**. When the controller *is* the master that is trivially true; on a 2-master HA install the second master has no copy, and without staging the extract fails with *"Source does not exist"*.

When the control node is itself a master, its extract reads the tarball straight from the bundle directory — no copy is made. For every other master the role stages it first: an `rsync` task, delegated to the controller and run once per master host, ships `roles/chango-master/files/chango-with-comps-<version>.tar.gz` into the ssh user's home directory on that master (writable without sudo), and the extract / re-extract / cleanup tasks all point at that per-host copy. The staged copy is deleted at the end of the role to reclaim disk.

Two practical requirements:

- **`rsync` must exist on the controller and on every master host.** It is present in a stock Rocky 9 install; if you trimmed the image, `dnf install -y rsync` before running the playbook.
- **The transfer uses the inventory's ssh key file** (`ansible_ssh_private_key_file`) directly rather than ansible's connection plugin, so that variable must point at a real, controller-readable key. An ssh-agent-only setup with no key file will not satisfy this task.

The idiomatic choice would be `ansible.posix.synchronize`, but the shipped bundle carries only `ansible-core` with no extra collections — calling `rsync` directly keeps the air-gapped install dependency-free.

The last task of the master play is an operator-note debug block printing the bootstrap file path on the master host. Read it carefully — that is the one moment a chango-controlled file holds the master key. Move the value into your secret manager, then:

```bash
sudo shred -u /opt/chango/.master-key-bootstrap
```

The running processes hold the key in memory only. Later starts read it from the control node's `/opt/chango/conf/master.key` (or ask for it when that file is absent) — see [Cluster Operations](../operations/cluster-operations.md).

## 7. Verify

```bash
curl -s http://<master>:8080/admin/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"admin"}'
```

A response containing `accessToken` means chango is up. Default login is `admin` / `admin`; the first login forces a password change.

Web UI: `http://<master>:8080/admin/`

## Adding a master later — `add-master.yml`

Use this when you grow the cluster beyond the 2-master default — e.g. a third master in a new failure domain — or to replace a master after a hardware loss.

If you do **not** also want to add a ZK node, the existing 3-node ZK quorum stays as-is; the new master just connects to that quorum. The `add-master.yml` playbook only touches the new master host's chango distribution + first-boot start.

```bash
# 1. Append the new master to inventory.yml under chango_masters: with a distinct
#    chango_master_zk_id (e.g. 3 if you already had 1 and 2).
# 2. Run, limited to the new host:
ansible-playbook -i inventory.yml add-master.yml --limit <new-master-host>
```

The playbook prompts for `CHANGO MASTER KEY` — type the same value you used at first install. The key is `private` (not echoed) and is passed through to first-boot start **in memory only**; the bootstrap file is not created on the new host.

CI / non-interactive use: set `CHANGO_MASTER_KEY` in the controller's environment; the prompt uses that as its default and the playbook runs without an interactive shell.

## Adding a ZK node later

There is no `add-zookeeper.yml` playbook today — ZK quorum changes are inherently a careful, manual roll. Default 3-node quorum handles a single host loss, so most operators never need to grow it. When you do (e.g. a 5-node quorum for a second AZ failure domain):

1. Append the new host to `inventory.yml` under `chango_zookeepers:` with a distinct `chango_zk_id`.
2. On **every existing ZK host**, append the new `server.<id>=<host>:2888:3888` line to `/opt/chango/conf/zk/zoo.cfg` (the playbook will render the same file on the new host).
3. Write `<id>` into `/var/lib/chango/zookeeper/myid` on the new host (an empty install does this automatically — but if you are re-introducing a known id, set it first).
4. Roll-restart `start-zk.sh` / `stop-zk.sh` on each existing ZK host one by one, waiting for the quorum to re-form before moving on. See [Cluster Operations](../operations/cluster-operations.md).
5. Run the install playbook scoped to the new host so its chango distribution, `zoo.cfg`, and `myid` land properly:
   ```bash
   ansible-playbook -i inventory.yml install.yml --limit <new-zk-host> --tags chango-zookeeper
   ```
   (The `chango-zookeeper` role only renders config + starts ZK; safe to re-run on existing hosts as well.)

Shrinking a quorum (3 → 1) is allowed only when you have isolated downtime — chango treats it like any other roll. Never go from 3 → 2; majority is now both nodes and you have worse availability than 1.

## Adding a node manager later — `add-nodemanager.yml`

Use this for any horizontal scale-out — more capacity for component instances, a new failure domain, a replacement after a hardware loss.

```bash
# 1. Append the new node to inventory.yml under chango_nodemanagers:.
# 2. Run, limited to the new host:
ansible-playbook -i inventory.yml add-nodemanager.yml --limit <new-nm-host>
```

Same prompt behavior as `add-master.yml`. The playbook installs `node-prep` + Java 17/25 + chango on the new host and runs first-boot start with the master key in env only. The NM registers itself in ZooKeeper and shows up in the admin UI within seconds.

### Host names are node FQDNs

Name every host in the inventory by the node's own FQDN — the value of
`hostname -f` on that node (`cp-4.chango.private`, not `cp-4`). Two things
depend on it:

- `--limit` matches **inventory names only**. `--limit cp-4` against an
  inventory that says `cp-4.chango.private` matches nothing.
- The node manager's id is derived from the host name:
  `nm-<hostname with every character other than letters, digits, '_' and '-' turned into '_'>-<internal port>`,
  e.g. `nm-cp-4_chango_private-19998`. `remove-nodemanager.yml` uses the same
  rule to find what the master has on that host.

## Removing a node manager — `remove-nodemanager.yml`

```bash
export CHANGO_ADMIN_PASSWORD=<console admin password>   # read by the playbook; keeps it out of shell history
ansible-playbook -i inventory.yml remove-nodemanager.yml --limit <nm-host-fqdn>
```

Before it touches the host, the playbook logs in to the master and asks which
component instances live on that node. It **stops** — and removes nothing —
when:

| Stops because | What to do |
|---|---|
| `--limit` was not given | name the host; without it the whole group would be removed |
| it could not log in or read the node and component lists | start the master, check the password, rerun |
| instances are still on the host (they are listed in the message) | scale them in from the console, then rerun |

Removing a host while instances remain on it used to succeed: the master kept
those instances in its records, and they never answered again (a Spark worker
listed but doing nothing). `-e force=true` skips the checks; use it only when
the master is gone for good.

After the checks it stops the node manager and removes, on a host that runs a
node manager only:

- the chango install directory and `/etc/sudoers.d/chango` — the root rights the node manager had
- `/etc/chango/certs/` — the certificates Trust Store registrations placed there
- the OS trust anchors `chango-*.pem` (followed by `update-ca-trust extract`)
- the `chango-*` aliases in the platform JDKs' `cacerts` (`/opt/java-17`, `/opt/java-25`)
- chango's nginx drop-ins (`/etc/nginx/conf.d/chango_*.conf`)

Logs are kept. Before these were added, a removed host kept root rights for the
`chango` user and kept trusting the private CA.

On a host that **also runs a master or a chango ZooKeeper**, the install
directory is not the node manager's alone — ZooKeeper's `zoo.cfg` and start
script and the master's `lib/` and `conf/` live in it. There the playbook keeps
`/opt/chango` and removes only the node manager's share: `data/nm`,
`data/components` and `bin/node-manager.pid`; sudoers and trust stay too,
because the master or ZooKeeper still uses them. An earlier version removed the
whole directory regardless, which left that ZooKeeper or master unable to start
at its next restart.

What else stays on the host — none of it grants access or runs anything, and
removing it is left to the operator because other software may share it:

| Stays | Why |
|---|---|
| the JDKs `/opt/java-17` and `/opt/java-25` | other software on the host may use them |
| the OS users `chango` and the component users (`spark`, `flink`, …) — no sudo rights, no processes | removing a user also decides what happens to files it owns |
| `/etc/security/limits.d/chango.conf`, `/etc/sysctl.d/99-chango.conf` (file limits, reserved port band) | host tuning, harmless without the platform |
| empty `/opt/components` and `/etc/chango` | |
| the log directory (`chango_log_dir`) | kept on purpose, for after-the-fact review |

Re-running `add-nodemanager.yml` on such a host works — it was verified by
adding, removing, re-adding and removing the same node again.

## Uninstall — `uninstall.yml`

```bash
cd <bundle>/chango-3.1.0/ansible          # the copy in the delivered bundle — not /opt/chango/ansible
ansible-playbook -i inventory.yml uninstall.yml
```

`uninstall.yml` first runs `stop.yml` itself, so you do not stop processes by
hand. Delete the managed components first (from the console or
`DELETE /admin/api/<comp>/<id>`, with `purgeData=true` if their data should go
too) — the playbook does not touch component install directories.

| Removed | Not removed |
|---|---|
| `chango_install_dir` (`/opt/chango`, with chango's RocksDB stores under `data/`) on every host | Component install directories — delete the components first |
| `chango_log_dir`, and the legacy `/var/log/chango` when the log dir was moved | Log directories the components wrote |
| ZooKeeper's data dir (`chango_zk_data_dir`) and transaction-log dir (`chango_zk_data_log_dir`) on every `chango_zookeepers` host | Data in object storage |
| chango's nginx drop-ins (`/etc/nginx/conf.d/chango_*.conf`, then `nginx -s reload`) and `/etc/sudoers.d/chango` — on node-manager-only hosts too | The JDKs under `/opt` and the `chango` OS user |
| The trust chango placed: `/etc/chango/certs/`, the OS anchors `chango-*.pem` (then `update-ca-trust extract`), the `chango-*` aliases in the chango JDKs' `cacerts` | |

!!! danger "The master key file goes with the install directory"
    Archives made by [Backup](../features/backup.md) open only with the cluster
    master key. Make sure you hold it elsewhere before uninstalling.

Four things changed, each because a teardown left state the next install
inherited:

- **It refuses to run from inside the directory it deletes.** The installed
  tree carries a copy of `ansible/`, and running from there deleted the
  playbook's own working directory: the control node died with
  `FileNotFoundError`, the play stopped, and the log directory, nginx and
  sudoers drop-ins were left on **every** host while the install directory was
  already gone. The playbook now checks its location before touching anything
  and tells you to run the bundle's copy.
- **ZooKeeper data is removed**, on the `chango_zookeepers` group — which was
  not targeted at all before, so a ZooKeeper host that is not a master was
  skipped entirely. Left behind, the snapshot, transaction log, `myid` and
  epochs gave the next install the old znode tree — registrations of components
  that no longer exist, old patch levels — encrypted with a master key that had
  just been deleted, so it could be neither read nor cleaned. The transaction-log
  directory is removed separately, since it usually sits on its own disk.
- **Every path is validated** before it is deleted; a value of `/` is refused.
- **The trust chango placed is withdrawn, and sudoers goes on every host.** The
  master trusts every PEM in `/etc/chango/certs`, so a reinstall on the same
  hosts trusted a CA nobody had registered — the Trust Store page was empty
  while uploads to the private-CA store succeeded. And the sudoers drop-in was
  removed only on master hosts, leaving `NOPASSWD:ALL` for `chango` on
  node-manager-only hosts.

## Next

- [Getting Started](getting-started.md) — first login + first managed component.
- [Cluster Operations](../operations/cluster-operations.md) — day-2 lifecycle (stop / restart / verifying).
