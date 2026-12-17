# OpenTelemetry Export

Chango's masters and node managers can send **their own logs, traces and metrics** to an
OpenTelemetry receiver over **OTLP/HTTP** — Ontul Telemetry, or any other receiver. It is
**off by default**, and the log files stay as they are.

The quickest way is to pick an **Ontul cluster installed on this platform**: chango fills in the
address and creates the credential, so nothing is copied by hand.

## What is sent

| Signal | From | Examples |
|---|---|---|
| Logs | every master and node manager | the lines of `chango.log` at or above the chosen level |
| Traces | one trace per request | admin API request → (follower → leader) → the node manager's start / stop / restart / delete; calls to the products (Ontul IAM, licensing) carry `traceparent` |
| Metrics | every master and node manager, at the chosen interval | `http.server.request.duration`, `chango.component.operation.duration` |

Service names are `chango-master` and `chango-node-manager`. Start commands, SQL and secrets are
not put into spans.

## Connect to an Ontul cluster

### 1. Turn Ontul telemetry on (once)

1. Left menu **`Ontul`** → the cluster → **`Configure`** → in the `ontul.properties` table set
   **`ontul.telemetry.enabled`** to `true` → **`Apply & Restart Cluster`** (the whole cluster restarts).
2. In the Ontul console, **`Observability`** → **`Logs`**: choose the catalog and schema to store into
   and press **`Start collecting`**. With two or more workers, choose S3 for the Exchange storage
   first (Ontul **`Storage`** screen).

Chango assigns the ports:

| Port | Where | Band / rule |
|---|---|---|
| OTLP/HTTP of each Ontul master | `-Dontul.telemetry.http.port` | `ontul-telemetry`, from 18300 |
| Receiver on each Ontul worker | worker internal port + offset | `chango.ontul.telemetry.worker.port.offset`, default 150 |
| Telemetry front (nginx) | the cluster's **Nginx Proxy** node | `ontul-telemetry-nginx`, from 19420 |

Senders use the **front** port. Clusters installed before these ports existed get them at their
next start.

### 2. Connect

**Screen:** the settings icon in the header → **`OpenTelemetry Export`** → **`Connect to Ontul`** →
choose the **`Ontul cluster`** → **`Connect`**.

Chango then:

1. asks the cluster's telemetry front for `/health`;
2. creates in Ontul a user that may only send — **`chango-telemetry`**, policy
   **`chango-telemetry-write`** (`telemetry:Write` on `telemetry:signal:*`) — and issues its key;
3. saves the address and the key (`Authorization: Token <token>`) and turns the export on for all
   nodes, without a restart;
4. sends one test line.

| Message | Meaning |
|---|---|
| `Connected to <cluster>. All nodes send to http://<node>:19420 from now on.` | Done |
| `Ontul telemetry does not answer at … (connection refused)` / `(HTTP 502)` | Step 1 is not done yet — nothing was saved or created |
| `… has no telemetry front yet …` | The cluster has no Nginx Proxy, or has not been started since the ports were assigned |

The panel then shows `Connected to <cluster> as chango-telemetry (key AKIA…) since …`.
Pressing **`Connect`** again issues a new key and revokes the previous one in Ontul.

### 3. Check

- The node table on the same screen: every master and node manager `sending`, no `PROBLEM`.
- In Ontul:

```sql
SELECT service_name, count(*) FROM <catalog>.<schema>.logs
WHERE service_name LIKE 'chango-%' GROUP BY service_name;
```

The `spans` and `metrics` tables are checked the same way.

## Components (open-source engines)

The same receiver can also take the logs, metrics and traces of the open-source components:
Trino, Spark, Flink, Kafka, Schema Registry and Polaris. Each component and each signal is turned on
separately, and everything is off by default. Nothing is sent while **`Send telemetry`** above is off.

The node manager attaches the OpenTelemetry Java agent when it starts a component, so **a change
takes effect when that component next restarts**. Components that are not turned on get no agent.
PostgreSQL is not covered.

**Screen:** the settings icon → **`OpenTelemetry Export`** → **`Components`**

1. On a component's row, choose **`Logs`**, **`Metrics`**, **`Traces`**. Spark also has
   **`Job logs`**: the logs and metrics of the executors that run jobs.
2. Press **`Save components`**. The message `Saved. <n> running instance(s) take it at their next restart.`
   appears, and the **`Waiting for a restart`** column lists the instances that still need one.
3. On that component's page, press **`Restart`** on the instance row. It leaves
   `Waiting for a restart` once it is back. A component installed afterwards sends from its first start.

| Component | `service_name` |
|---|---|
| Trino | `trino-coordinator`, `trino-worker` |
| Spark | `spark-master`, `spark-worker`, `spark-history`, `livy`, `spark-executor` (Job logs) |
| Flink | `flink-jobmanager`, `flink-taskmanager` |
| Kafka | `kafka-controller`, `kafka-broker`, `kafka-connect` |
| Schema Registry | `schema-registry` |
| Polaris | `polaris` |

Every record carries `service.namespace`, `service.instance.id` (the instance), `chango.cluster.id`,
`chango.component.type` and `host.name`. Metrics are the JVM metrics, plus `kafka.*` for brokers
and controllers and the Connect metrics for Connect. The share of traces and the metrics interval
follow `Share of traces (0 – 1)` and `Metrics every (seconds)` above.

The agent goes only to each component's **server JVM**, through the option variable of its start
script: `KAFKA_OPTS` (brokers, controllers, Connect), `SCHEMA_REGISTRY_OPTS`, `JVM_ARGS` (Flink),
`POLARIS_JAVA_OPTS`, `LIVY_SERVER_JAVA_OPTS`, a marked block at the end of Spark's `conf/spark-env.sh`
(`SPARK_DAEMON_JAVA_OPTS`), and `JAVA_TOOL_OPTIONS` for Trino. Tool JVMs that a start command runs first
(Kafka's storage format, the Spark launcher) do not get it.

**Spark job logs.** With `Job logs` on, the Spark install's `conf/spark-defaults.conf` gets a marked block
that gives executors `spark.executorEnv.JAVA_TOOL_OPTIONS -javaagent:… -Dotel.javaagent.configuration-file=/opt/chango/telemetry/spark-executor-<cluster>.properties`;
that file is on every worker node, readable only by the run account (`0600`). Turning it off removes both.
The block applies to drivers that read that install's `spark-defaults.conf` (`spark-submit`, Livy); a
driver with its own configuration passes the same value with `--conf`.

**Secrets.** The agent's settings, including the receiver address and credential, are in
`<install dir>/.otel/agent.properties`, readable only by the run account (`0600`). They are not in the
process environment or command line. Turning a component off and restarting it removes the agent and the file.

**Check**

```bash
ps -o args= -p <pid> | tr ' ' '\n' | grep javaagent
```

```sql
SELECT service_name, count(*) FROM <catalog>.<schema>.logs
WHERE service_name NOT LIKE 'chango-%' GROUP BY service_name;
```

```text
 service_name      | count
-------------------+-------
 flink-jobmanager  |   194
 flink-taskmanager |   208
 kafka-broker      |   472
 kafka-controller  |   524
 polaris           | 34328
 spark-executor    |   124
 spark-master      |    62
 spark-worker      |    73
 trino-coordinator |   950
 trino-worker      |   774
```

## Another receiver

Fill **`Endpoint`** (for example `http://otel.example.com:4318`) and **`Token`**, switch
**`Send telemetry`** on and press **`Save`**. The token is sent as `Authorization: Token <token>`;
a value with a space (`Bearer …`) is sent as it is. **`Send a test line`** sends one line without
saving.

Also on the screen: what to send (`Logs` · `Traces` · `Metrics`), `Least severe log level`,
`Share of traces (0 – 1)`, `Metrics every (seconds)`.

## Secrets

The token is stored encrypted and never appears on the screen, in API answers or in logs. Only
administrators can open the screen or call the API.

## API

| Method | Path | |
|---|---|---|
| `GET` | `/admin/api/telemetry-export` | settings and the state of every node |
| `PUT` | `/admin/api/telemetry-export` | save settings |
| `POST` | `/admin/api/telemetry-export/test` | send one line, without saving |
| `GET` | `/admin/api/telemetry-export/ontul` | the Ontul clusters and which one is connected |
| `POST` | `/admin/api/telemetry-export/ontul` | `{"clusterId": "<cluster>"}` — connect |

`GET` returns `components` (per component: `signals`, `instances`, `restartNeeded`);
`PUT` takes `{"components":{"kafka":{"logs":true,"metrics":true}}}`.

## Settings in `chango.properties`

| Key | Default | |
|---|---|---|
| `chango.otel.export.*` | off | defaults before anything is saved on the console |
| `chango.ontul.telemetry.worker.port.offset` | `150` | Ontul worker receiver = internal port + this |
| `chango.ontul.telemetry.probe.timeout.ms` | `5000` | how long Connect waits for `/health` |
| `chango.otel.components.agent.jar` | `./telemetry/opentelemetry-javaagent-2.34.0.jar` | the agent the node managers attach |
| `chango.otel.components.config.dir` | `.otel` | the directory, under each install, of the agent's settings file |
