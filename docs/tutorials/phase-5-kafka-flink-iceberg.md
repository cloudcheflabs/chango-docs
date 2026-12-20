# Phase 5 — Kafka → Flink → Iceberg streaming (with Ontul RBAC)

The last four phases were batch — Trino ran SQL on Iceberg tables, Spark wrote them in batches, and Phase 4 maintained them on a schedule. Phase 5 closes the loop with **continuous ingestion**: a Flink streaming job reads JSON events from a Kafka topic, projects + flattens them, and writes the result into an Iceberg table — committing a new snapshot every checkpoint. Ontul RBAC gates the write the same way it gates Trino SELECT in Phase 1 and Spark INSERT in Phase 2, but with one caveat that matters for streaming engines: **Flink authz is table-level only** (Allow / Deny on `data:Select` / `data:Insert`), not row- or column-level. The reason is in the [authz scope memo](../features/iam.md#engine-coverage).

By the end of Phase 5 you will have:

1. A 1-broker Apache **Kafka** cluster (**KRaft** mode, one controller) installed by chango.
2. A Confluent **Schema Registry** running alongside that broker (optional; this tutorial uses plain JSON to keep the surface small).
3. A 1+1 Apache **Flink** standalone session cluster with the `chango-flink-authz` plugin wired in.
4. A **streaming job** (Flink Java uberjar) that consumes from `orders.raw`, parses each JSON record, and `INSERT`s into `iceberg.streaming.orders` via the same Polaris REST catalog the earlier phases used.
5. Ontul **RBAC**: a `flink-streamer` user in a `flink-writers` group with one policy allowing `data:Insert` on the streaming namespace. A job whose Iceberg sink is wrapped with `ChangoAuthzTableLoader` is refused for any other user with a `SecurityException`.

## Topology

| Component | Count | Host |
|---|---|---|
| Kafka KRaft controller | 1 | n1 |
| Kafka Broker | 1 | n2 |
| (optional) Schema Registry | 1 | n2 |
| Flink JobManager | 1 | n1 |
| Flink TaskManager | 1 | n2 |

> Production layouts run 3 KRaft controllers, ≥3 brokers, ≥2 JobManagers (HA), and many TaskManagers. The single-broker / single-TM layout below is the verification-grade minimum that still exercises every authz + Iceberg-sink code path.

## Pre-stop the heavies (single-host lab)

Free what Phase 2/3/4 left running before adding two more JVM-heavy clusters:

```bash
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/kiok/kiok-main/stop  || true
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/spark/spark-main/stop || true
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/trino/trino-main/stop || true
```

Keep ShannonStore, Polaris, PostgreSQL, Ontul, and the Trino Gateway up — Phase 5 read-back uses Trino, but the cluster only needs to be flipped on briefly at the end.

## Variables carried over

```bash
BASE=http://<master-host>:8080
TOK=<chango admin token>
N1=nm-chango-n1-19998
N2=nm-chango-n2-19998

# Ontul (Phase 0)
ONTUL_HOST=<chango-n1>
ONTUL_PORT=<ontul-master adminPort>
ONTUL=http://$ONTUL_HOST:$ONTUL_PORT
ONTUL_TOK=$(curl -sS -X POST $ONTUL/admin/auth/login \
  -H 'Content-Type: application/json' -d '{"username":"admin","password":"<ontul-admin-pw>"}' | jq -r .accessToken)

# ShannonStore (Phase 0)
SS_AK=<access key>
SS_SK=<secret key>
SS_ENDPOINT=http://chango-n2.chango.private:8080

# Polaris (Phase 1)
POLARIS_REST=http://chango-n2.chango.private:8180/api/catalog
CLIENT_SECRET=<polaris-root client secret>
POLARIS_CRED="polaris-root:$CLIENT_SECRET"
```

## 1. Install Kafka (KRaft mode)

### Via the chango admin UI

1. In the sidebar's **Streaming** group click **Kafka**.
2. Click **Install new Kafka cluster**:
    - **Cluster ID** — `kafka-main`
    - **Controller Nodes (KRaft)** — `chango-n1` (an odd count: 1, 3, 5)
    - **Broker nodes** — `chango-n2`
    - **Schema Registry nodes** — `chango-n2` (leave empty if you don't want SR for this tutorial)
3. Click **Install** then **Start**. The card flips to `RUNNING` within ~30 seconds — controller + broker + (optional) SR all come up together.

### Via REST

```bash
curl -sS -X POST $BASE/admin/api/kafka \
  -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' -d "{
    \"clusterId\":           \"kafka-main\",
    \"controllerNodes\":     [\"$N1\"],
    \"brokerNodes\":         [\"$N2\"],
    \"schemaRegistryNodes\": [\"$N2\"]
  }"
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/kafka/kafka-main/start
```

Pin the broker bootstrap endpoint — every Kafka client (the Flink job, the test producer, the console consumer) uses it:

```bash
BROKER_HOST=$(curl -sS -H "Authorization: Bearer $TOK" $BASE/admin/api/kafka | \
              jq -r '.[] | select(.clusterId=="kafka-main") | .instances[]
                     | select(.role=="broker") | .host')
BROKER_PORT=$(curl -sS -H "Authorization: Bearer $TOK" $BASE/admin/api/kafka | \
              jq -r '.[] | select(.clusterId=="kafka-main") | .instances[]
                     | select(.role=="broker") | .config.clientPort // "9092"')
BOOTSTRAP="$BROKER_HOST:$BROKER_PORT"
echo "Kafka bootstrap: $BOOTSTRAP"
```

> **Plaintext listener.** Vanilla Apache Kafka in chango's bundle runs `PLAINTEXT` (no TLS, no SASL) — that is enough for an in-VPC verification setup. For production, install the Kafka cluster on the same node as the chango master only after pinning a SASL config; the chango installer accepts SASL JAAS as part of `KafkaConfigRequest`.

### 1.1 Create the source topic

```bash
sudo -u kafka /opt/components/kafka-main-broker-1/bin/kafka-topics.sh \
  --bootstrap-server $BOOTSTRAP \
  --create --topic orders.raw \
  --partitions 3 --replication-factor 1
# Created topic orders.raw.

sudo -u kafka /opt/components/kafka-main-broker-1/bin/kafka-topics.sh \
  --bootstrap-server $BOOTSTRAP --list
# __consumer_offsets
# orders.raw
```

### 1.2 Produce a handful of JSON events

A 3-line producer is enough to verify the Flink job picks up records right away. Use the kafka CLI on the broker host:

```bash
ssh chango-n2 'sudo -u kafka bash -lc "
cat <<EOF | /opt/components/kafka-main-broker-1/bin/kafka-console-producer.sh \
    --bootstrap-server '$BOOTSTRAP' --topic orders.raw
{\"order_id\":1001,\"customer_id\":42,\"country\":\"KR\",\"total\":12.50,\"ts\":\"2026-05-25T09:00:00Z\"}
{\"order_id\":1002,\"customer_id\":17,\"country\":\"JP\",\"total\":33.00,\"ts\":\"2026-05-25T09:01:30Z\"}
{\"order_id\":1003,\"customer_id\":42,\"country\":\"KR\",\"total\":58.20,\"ts\":\"2026-05-25T09:03:10Z\"}
EOF
"'
```

The records sit on `orders.raw` until a consumer drains them. The Flink job in §3 will be that consumer.

## 2. Install Flink with Ontul authz

### 2.1 Mint an Ontul service token for chango-flink-authz

`chango-flink-authz` is a library the job calls, not a cluster-side hook. When a wrapped Iceberg table is opened, it calls Ontul's `POST /v1/api/authz/check-batch` with `Authorization: Token <OTOK>`. Any valid OTOK works; this tutorial issues one for a dedicated service user:

```bash
curl -sS -X POST $ONTUL/admin/iam/users \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  -d '{"username":"flink-system","password":"<flink-system-pw>"}'

FLINK_OTOK=$(curl -sS -X POST $ONTUL/admin/iam/keys \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  -d '{"username":"flink-system"}' | jq -r .token)
echo "$FLINK_OTOK" > ~/chango-secrets/ontul-otok-flink
```

The token only authenticates the check call. The user whose policies are evaluated is the `user` the job passes in `OntulAuthzConfig` (§3.1) — not the token's owner and not the OS user that runs `flink run`.

### 2.2 Install the Flink cluster

#### Via the chango admin UI

1. In the sidebar's **Lakehouse Engines** group click **Flink**.
2. Click **Install new Flink cluster**:
    - **Cluster ID** — `flink-main`
    - **JobManager nodes** — `chango-n1`
    - **TaskManager nodes** — `chango-n2`
    - **Ontul Authz Endpoint (optional)** — `http://chango-n1.chango.private:18080` (the Ontul master adminPort).
    - **Ontul Authz Token (optional)** — paste `$FLINK_OTOK`.
3. Click **Install** then **Start**. The cluster card flips to `RUNNING` within ~30 seconds.

#### Via REST

```bash
curl -sS -X POST $BASE/admin/api/flink \
  -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' -d "{
    \"clusterId\":            \"flink-main\",
    \"jobmanagerNodes\":      [\"$N1\"],
    \"taskmanagerNodes\":     [\"$N2\"],
    \"ontulAuthzEndpoint\":   \"http://chango-n1.chango.private:18080\",
    \"ontulAuthzToken\":      \"$FLINK_OTOK\"
  }"
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/flink/flink-main/start
```

The chango installer auto-wires:

- The `chango-flink-authz` jar into `lib/` on every JobManager + TaskManager, so jobs compile against it with `provided` scope.
- The endpoint and token under `chango.authz.*` in `conf/config.yaml`. The plugin reads them from there; the job adds its own user and that user's token (§3.1).
- Flink 2.2 JVM `--add-opens` defaults for Java 17.
- A `conf/config.yaml` that binds rest + RPC on `0.0.0.0` and advertises the FQHN — UI Proxy auto-discovers the JobManager UI via the cluster registry.

Pin the JobManager REST endpoint — the Flink CLI uses it to submit jobs:

```bash
JM_HOST=$(curl -sS -H "Authorization: Bearer $TOK" $BASE/admin/api/flink | \
          jq -r '.[] | select(.clusterId=="flink-main") | .instances[]
                 | select(.role=="jobmanager") | .host')
JM_PORT=$(curl -sS -H "Authorization: Bearer $TOK" $BASE/admin/api/flink | \
          jq -r '.[] | select(.clusterId=="flink-main") | .instances[]
                 | select(.role=="jobmanager") | .config.restPort')
JM_REST=http://$JM_HOST:$JM_PORT
echo "JobManager REST: $JM_REST"
```

### 2.3 Reach the JobManager UI through the UI Proxy

Phase 3 hooked the UI Proxy auto-registration into the Flink service, so the JobManager web UI now appears at `http://<ui-proxy-host>:<ui-proxy-port>/` once you log in once with an Ontul user. See [UI Proxy](../features/ui-proxy.md) for the full SSO flow.

## 3. Build the Flink Kafka → Iceberg job

A small Java uberjar — uses the **Flink SQL `kafka` connector + JSON format** to consume the topic, registers the Polaris-backed Iceberg catalog as a Flink SQL catalog, and runs a streaming `INSERT INTO iceberg.streaming.orders SELECT ... FROM kafka_orders`. Flink commits a new Iceberg snapshot every checkpoint interval (10 s here).

> **Why Flink SQL instead of DataStream + `createTemporaryView(DataStream<RowData>, Schema)`** — Flink's `createTemporaryView` cannot derive a typed schema from a `DataStream<RowData>` when the upstream operator is a raw `MapFunction<String, RowData>` (it sees the field as a generic `f0`). The SQL `kafka` connector with `format='json'` handles the deserialization *and* schema declaration in one place, eliminating the issue.

`pom.xml`
```xml
<dependencies>
  <dependency>
    <groupId>org.apache.flink</groupId>
    <artifactId>flink-streaming-java</artifactId>
    <version>2.2.2</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>org.apache.flink</groupId>
    <artifactId>flink-table-api-java-bridge</artifactId>
    <version>2.2.2</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>org.apache.flink</groupId>
    <artifactId>flink-table-planner-loader</artifactId>
    <version>2.2.2</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>org.apache.flink</groupId>
    <artifactId>flink-table-runtime</artifactId>
    <version>2.2.2</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>org.apache.flink</groupId>
    <artifactId>flink-connector-kafka</artifactId>
    <version>5.1.0-2.2</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>org.apache.iceberg</groupId>
    <artifactId>iceberg-flink-runtime-2.2</artifactId>
    <version>1.12.0</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>org.apache.iceberg</groupId>
    <artifactId>iceberg-aws-bundle</artifactId>
    <version>1.12.0</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.17.2</version>
  </dependency>
</dependencies>
```

`OrdersStream.java`
```java
package com.chango.test;

import org.apache.flink.streaming.api.environment.StreamExecutionEnvironment;
import org.apache.flink.table.api.EnvironmentSettings;
import org.apache.flink.table.api.bridge.java.StreamTableEnvironment;

public class OrdersStream {

    public static void main(String[] args) throws Exception {
        String bootstrap  = req(args, "--bootstrap");
        String topic      = req(args, "--topic");
        String restUri    = req(args, "--polaris-rest");
        String credential = req(args, "--polaris-cred");
        String warehouse  = req(args, "--warehouse");
        String s3Endpoint = req(args, "--s3-endpoint");
        String s3Ak       = req(args, "--s3-ak");
        String s3Sk       = req(args, "--s3-sk");

        StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();
        env.enableCheckpointing(10_000); // Iceberg sink commits on every checkpoint
        StreamTableEnvironment tEnv = StreamTableEnvironment.create(env,
                EnvironmentSettings.newInstance().inStreamingMode().build());

        // Polaris REST Iceberg catalog — STS off, static S3 keys.
        tEnv.executeSql(
            "CREATE CATALOG iceberg WITH (" +
            "  'type'='iceberg'," +
            "  'catalog-type'='rest'," +
            "  'uri'='" + restUri + "'," +
            "  'warehouse'='" + warehouse + "'," +
            "  'credential'='" + credential + "'," +
            "  'scope'='PRINCIPAL_ROLE:ALL'," +
            "  'header.X-Iceberg-Access-Delegation'=''," +
            "  'io-impl'='org.apache.iceberg.aws.s3.S3FileIO'," +
            "  's3.endpoint'='" + s3Endpoint + "'," +
            "  's3.access-key-id'='" + s3Ak + "'," +
            "  's3.secret-access-key'='" + s3Sk + "'," +
            "  's3.path-style-access'='true'," +
            "  's3.region'='us-east-1'" +
            ")");
        tEnv.executeSql("USE CATALOG iceberg");
        tEnv.executeSql("CREATE DATABASE IF NOT EXISTS streaming");
        tEnv.executeSql(
            "CREATE TABLE IF NOT EXISTS iceberg.streaming.orders (" +
            "  order_id    BIGINT," +
            "  customer_id BIGINT," +
            "  country     STRING," +
            "  total       DECIMAL(12,2)," +
            "  ts          TIMESTAMP_LTZ(6)" +
            ") PARTITIONED BY (country)");

        // Kafka source — Flink SQL connector handles JSON deserialization
        // AND schema declaration in one place. No DataStream<RowData> +
        // createTemporaryView dance, no schema-inference traps.
        tEnv.executeSql(
            "CREATE TEMPORARY TABLE kafka_orders (" +
            "  order_id    BIGINT," +
            "  customer_id BIGINT," +
            "  country     STRING," +
            "  total       DECIMAL(12,2)," +
            "  ts          TIMESTAMP_LTZ(6)" +
            ") WITH (" +
            "  'connector'='kafka'," +
            "  'topic'='" + topic + "'," +
            "  'properties.bootstrap.servers'='" + bootstrap + "'," +
            "  'properties.group.id'='orders-stream'," +
            "  'scan.startup.mode'='earliest-offset'," +
            "  'format'='json'," +
            "  'json.timestamp-format.standard'='ISO-8601'" +
            ")");

        // Streaming INSERT — Flink submits the job graph and returns; the
        // JobManager keeps the consumer running and commits Iceberg snapshots
        // on every 10 s checkpoint.
        tEnv.executeSql(
            "INSERT INTO iceberg.streaming.orders " +
            "SELECT order_id, customer_id, country, total, ts FROM kafka_orders");
    }

    private static String req(String[] args, String key) {
        for (int i = 0; i < args.length - 1; i++)
            if (args[i].equals(key)) return args[i + 1];
        throw new IllegalArgumentException("missing " + key);
    }
}
```

> **This SQL `INSERT` is not authorization-checked.** `chango-flink-authz` only acts on an Iceberg `TableLoader` that the job wraps with `ChangoAuthzTableLoader`. Flink SQL / Table API writes (`executeSql("INSERT ...")`) and unwrapped loaders reach the table without any Ontul check. Use §3 to see the pipeline work; use §3.1 for a write that Ontul RBAC gates.

Build the uberjar (Maven shade) the same way Phase 2 does — `mvn package` yields `target/orders-stream-1.0.0.jar`.

### 3.1 Authorized write: wrap the Iceberg sink

For an authorized write, write through the DataStream `FlinkSink` and hand it a `TableLoader` wrapped by `ChangoAuthzTableLoader`:

- `ChangoAuthzTableLoader.forSink(base, "<catalog alias>", TableIdentifier, OntulAuthzConfig)` checks `data:Insert`; `forSource(...)` checks `data:Select`.
- The resource is `data:table:<catalog alias>.<schema>.<table>`. Use the catalog name the query engines use (`iceberg` here) so the same policy matches.
- The check runs once when the table is opened (once per loader instance on each TaskManager, and in `main()` if the job opens the table there).
- `OntulAuthzConfig.builder().user(…).token(…)` — the user whose policies are evaluated, and **that user's own token** (`OTOK…` or `accessKey:secretKey`). `build()` checks with Ontul that the token belongs to the user; when either is missing, the token is not valid or it belongs to someone else, the job is not started. The Ontul address and the service token come from the cluster's `config.yaml`.
- `lineageSources(List.of("kafka:<topic>"))` — optional; records where the sink's rows come from on Ontul's **`Data Lineage`** screen.
- `failOpen` is `false` by default: an unreachable Ontul denies.

Add the plugin to `pom.xml` with `provided` scope (the jar is already in Flink's `lib/`; install `<flink>/lib/chango-flink-authz-3.1.0.jar` into the local Maven repository with `mvn install:install-file`):

```xml
<dependency>
  <groupId>com.cloudcheflabs.chango</groupId>
  <artifactId>chango-flink-authz</artifactId>
  <version>3.1.0</version>
  <scope>provided</scope>
</dependency>
```

Sink wiring in `OrdersStreamAuthz.java` (main class `com.chango.test.OrdersStreamAuthz`; the Kafka source and JSON → `RowData` mapping are ordinary DataStream code):

```java
import org.apache.iceberg.catalog.TableIdentifier;
import org.apache.iceberg.flink.CatalogLoader;
import org.apache.iceberg.flink.TableLoader;
import org.apache.iceberg.flink.sink.FlinkSink;
import com.cloudcheflabs.chango.flink.authz.ChangoAuthzTableLoader;
import com.cloudcheflabs.chango.flink.authz.OntulAuthzConfig;

// props: the same REST catalog settings as the CREATE CATALOG in §3
// (uri, warehouse, credential, scope, io-impl, s3.*).
CatalogLoader catalogLoader = CatalogLoader.custom("iceberg", props,
        new org.apache.hadoop.conf.Configuration(), "org.apache.iceberg.rest.RESTCatalog");
TableIdentifier id = TableIdentifier.of("streaming", "orders");

OntulAuthzConfig authz = OntulAuthzConfig.builder()
        .user(req(args, "--authz-user"))      // user whose policies are evaluated
        .token(req(args, "--authz-token"))    // that user's own token (§4.3)
        .lineageSources(java.util.List.of("kafka:" + req(args, "--topic")))
        .build();                             // checked with Ontul here

TableLoader sinkLoader = ChangoAuthzTableLoader.forSink(
        TableLoader.fromCatalog(catalogLoader, id), "iceberg", id, authz);

// Optional: open the table in main() so a denied user fails at submission
// instead of on the TaskManager.
try (TableLoader probe = ChangoAuthzTableLoader.forSink(
        TableLoader.fromCatalog(catalogLoader, id), "iceberg", id, authz)) {
    probe.open();
}

FlinkSink.forRowData(rows)          // DataStream<RowData> parsed from orders.raw
        .tableLoader(sinkLoader)
        .append();
env.execute("orders-stream-authz");
```

The plugin uses Flink's shaded Jackson (`org.apache.flink.shaded.jackson2...`), which Flink's `lib/` provides; the job needs no extra Jackson for it.

A complete reference job — Kafka source, JSON → `RowData` against the table schema, upsert / write-parallelism options and the `--authz-user --authz-token` arguments — is `example/flink/src/main/java/com/example/stream/IcebergSinkJob.java` in the chango examples (`example/flink/submit.py` passes `AUTHZ_USER` / `USER_TOKEN`).

## 4. Wire Ontul RBAC for the streaming write

### 4.1 Create the user + group

```bash
# Create the operator who will submit the job.
curl -sS -X POST $ONTUL/admin/iam/users \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  -d '{"username":"flink-streamer","password":"Stream2026Pw!"}'

# Create the group that will hold the policy.
curl -sS -X POST $ONTUL/admin/iam/groups \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  -d '{"groupName":"flink-writers"}'

curl -sS -X POST $ONTUL/admin/iam/add-user-to-group \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  -d '{"username":"flink-streamer","groupName":"flink-writers"}'
```

### 4.2 Attach a policy that allows INSERT on the streaming namespace

A wrapped sink loader checks `data:Insert` and a wrapped source loader `data:Select`, on `data:table:<catalog>.<schema>.<table>`. The §3.1 job reads from Kafka (not gated by Ontul) and writes to `iceberg.streaming.orders` (gated). The policy below also allows `data:Create` / `data:CreateSchema` for engines that create the table (Trino, Spark); the Flink sink itself only asks for `data:Insert`:

```bash
cat > /tmp/iceberg-streaming-write.json <<'EOF'
{
  "name": "iceberg-streaming-write",
  "document": {
    "Version": "2024-01-01",
    "Statement": [
      {
        "Sid":      "StreamingInsert",
        "Effect":   "Allow",
        "Action":   ["data:Insert", "data:Select", "data:Create"],
        "Resource": "data:table:iceberg.streaming.*"
      },
      {
        "Sid":      "StreamingSchemaDdl",
        "Effect":   "Allow",
        "Action":   ["data:CreateSchema"],
        "Resource": "data:schema:iceberg.streaming"
      }
    ]
  }
}
EOF

curl -sS -X POST $ONTUL/admin/iam/policies \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  --data @/tmp/iceberg-streaming-write.json

curl -sS -X POST $ONTUL/admin/iam/attach-group-policy \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  -d '{"groupName":"flink-writers","policyName":"iceberg-streaming-write"}'
```

> **No row-filter / column-mask for Flink.** The same `Condition` / `Columns` fields Phase 1 used for Trino are ignored by `chango-flink-authz` — the engine's table API does not expose a plan rewrite hook the plugin can use without re-implementing Calcite. The deliberate scope decision is recorded in [the engine-coverage memo](../features/iam.md#engine-coverage); for fine-grained policy on streaming reads you must filter at the source side (e.g. a topic-per-tenant + ACL).

### 4.3 Issue the user's token

On Ontul's **`IAM`** → **`Users`**, press **`New Token`** on the `flink-streamer` row → **`Generate Token`**. It is shown once; keep it where the job is submitted:

```bash
export STREAMER_TOKEN='OTOK…'      # or 'accessKey:secretKey'
```

The service token of §2.1 (`$FLINK_OTOK`) is not used here: a job runs as the owner of its own token.

## 5. Submit the streaming job

Run from any host that has the Flink CLI binary — chango Flink's JobManager install dir ships one:

```bash
ssh chango-n1 'sudo -u flink env JAVA_HOME=/opt/java-17 \
    PATH=/opt/java-17/bin:/usr/bin \
  /opt/components/flink-main-jobmanager-1/bin/flink run \
    --jobmanager '$JM_HOST:$JM_PORT' \
    --detached \
    --class com.chango.test.OrdersStream \
    /tmp/orders-stream-1.0.0.jar \
      --bootstrap     '$BOOTSTRAP' \
      --topic         orders.raw \
      --polaris-rest  '$POLARIS_REST' \
      --polaris-cred  '$POLARIS_CRED' \
      --warehouse     lakehouse \
      --s3-endpoint   '$SS_ENDPOINT' \
      --s3-ak         '$SS_AK' \
      --s3-sk         '$SS_SK'
'
# Job has been submitted with JobID 86fa5e3b…
```

This submits the §3 SQL job (no authorization check). For the §3.1 job, pass `--class com.chango.test.OrdersStreamAuthz` and add the two authz arguments:

```bash
      --authz-user   flink-streamer \
      --authz-token  "$STREAMER_TOKEN"      # flink-streamer's own token (§4.3)
```

The job parses the three test records from §1.2, transforms them, and writes them into `iceberg.streaming.orders`. Because checkpointing is set to 10 s, the **first Iceberg commit lands ~10 s after job start**. Subsequent records from the same Kafka topic land in the next commit.

### 5.1 Monitor

JobManager UI (through UI Proxy):
- **Running Jobs** — the job's bar shows `RUNNING` with non-zero `Records Received`.
- **Checkpoints** — successive completed checkpoints with byte counts.
- **TaskManagers** — slot usage on the worker.

Logs from CLI:
```bash
ssh chango-n2 'sudo journalctl -u flink-main-taskmanager-1 --since "5 min ago"' | grep -E 'Committed|orders.raw|ontul'
```

Look for two key lines:

- `iceberg.streaming.orders ← committed snapshot <id>` (Iceberg sink commit).
- `chango-flink-authz: data:Insert data:table:iceberg.streaming.orders authorized for user flink-streamer` (plugin authz log, §3.1 job only).

## 6. Verify the write through Trino

Flip Trino back on briefly and read the same Iceberg table:

```bash
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/trino/trino-main/start
# (wait until READY)

trino --server $COORD_HOST:$COORD_PORT --user admin --catalog iceberg \
  --execute 'SELECT order_id, country, total FROM streaming.orders ORDER BY order_id'
# count = 3
#
# country | c | s
# --------+---+-------
# JP      | 1 | 33.00
# KR      | 2 | 70.70
#
# order_id | customer_id | country | total
# ---------+-------------+---------+-------
#     1001 |          42 | KR      | 12.50
#     1002 |          17 | JP      | 33.00
#     1003 |          42 | KR      | 58.20
```

Three rows — one per Kafka message, partitioned by country, ready for ad-hoc SQL.

Run the producer from §1.2 again with `order_id` values `1004 / 1005`, wait one checkpoint, and re-query — the new rows appear. The job stays up.

## 7. Verify the DENY path

Submit the §3.1 job (wrapped sink) with a user that lacks the `iceberg-streaming-write` policy:

```bash
curl -sS -X POST $ONTUL/admin/iam/users \
  -H "Authorization: Bearer $ONTUL_TOK" -H 'Content-Type: application/json' \
  -d '{"username":"flink-nobody","password":"Pw2026!"}'
# then issue that user's token as in §4.3 and keep it in NOBODY_TOKEN

ssh chango-n1 'sudo -u flink bash -lc "
/opt/components/flink-main-jobmanager-1/bin/flink run --jobmanager '$JM_HOST:$JM_PORT' \
  --class com.chango.test.OrdersStreamAuthz \
  /tmp/orders-stream-1.0.0.jar \
    --bootstrap     '$BOOTSTRAP' \
    --topic         orders.raw \
    --polaris-rest  '$POLARIS_REST' \
    --polaris-cred  '$POLARIS_CRED' \
    --warehouse     lakehouse \
    --s3-endpoint   '$SS_ENDPOINT' \
    --s3-ak         '$SS_AK' \
    --s3-sk         '$SS_SK' \
    --authz-token   '$NOBODY_TOKEN' \
    --authz-user    flink-nobody
"'
```

The check runs when the table is opened. Because the §3.1 job opens the sink table in `main()`, the submission itself fails and no job is started; the last `Caused by` is:

```
java.lang.SecurityException: user 'flink-nobody' is not allowed to data:Insert data:table:iceberg.streaming.orders (decision=ABSTAIN)
```

Submitted through the JobManager REST API (`POST /jars/<id>/run`), the same failure returns HTTP 400 with this line as the last `Caused by`. Without the `main()` probe, the job is accepted and fails on the TaskManager when the sink opens the table. Either way no data is appended. An unreachable Ontul denies unless the job sets `failOpen(true)`.

The same holds before any policy is looked at: submit the job as `flink-streamer` with another user's token and it stops with `user 'flink-streamer' is not the owner of the token ('…'). The job is not started.`

Submitting the §3 SQL job instead succeeds for any user: it is not checked.

## Phase 5 exit checklist

- [ ] `curl /admin/api/kafka/kafka-main | jq .status` returns `RUNNING`; `kafka-topics.sh --list` shows `orders.raw`.
- [ ] `curl /admin/api/flink/flink-main | jq .status` returns `RUNNING`; JobManager UI reachable through UI Proxy.
- [ ] `flink-streamer` job stays `RUNNING` after submission; TaskManager log shows `committed snapshot <id>`.
- [ ] Trino `SELECT … FROM iceberg.streaming.orders` returns the three test rows; producing a fourth record adds it within one checkpoint.
- [ ] The §3.1 job with `--authz-user flink-nobody` fails with `SecurityException: user 'flink-nobody' is not allowed to data:Insert …` and no rows appear in the table.
- [ ] Ontul **Iceberg Maintenance** page (Phase 4) lists `iceberg.streaming.orders` as a candidate — the 6-hour cycle will now run `expire_snapshots` + `rewrite_data_files` against this streaming output too.

## Stop the streaming engines before the next phase

```bash
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/flink/flink-main/stop
curl -sS -X POST -H "Authorization: Bearer $TOK" $BASE/admin/api/kafka/kafka-main/stop
```

## Troubleshooting

- **`Neither a 'Main-Class', nor a 'program-class' entry was found in the jar file`** — Maven Shade did not write a `Main-Class` into the uberjar's manifest. Two fixes work; pick one:
    - Pass `--class com.chango.test.OrdersStream` to `flink run` (recommended — keeps the jar reusable across entry points).
    - Add a `ManifestResourceTransformer` to the shade plugin config in `pom.xml`:

        ```xml
        <configuration>
          <transformers>
            <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
              <mainClass>com.chango.test.OrdersStream</mainClass>
            </transformer>
          </transformers>
        </configuration>
        ```

- **Iceberg sink throws `java.lang.ClassNotFoundException: org.apache.hadoop.conf.Configuration`** — chango Flink's `lib/` ships `iceberg-flink-runtime` and `iceberg-aws-bundle` but **not** `hadoop-client-runtime` / `hadoop-client-api`. `iceberg-flink-runtime` requires hadoop's `Configuration` class at runtime. Until the chango installer emits them by default, copy the two jars from a chango Spark install (which already has them) into Flink's `lib/` on every JobManager + TaskManager host and restart:

    ```bash
    for INST in jobmanager taskmanager; do
      sudo cp /opt/components/spark-livy-master-1/jars/hadoop-client-runtime-3.3.4.jar \
              /opt/components/flink-main-$INST-1/lib/
      sudo cp /opt/components/spark-livy-master-1/jars/hadoop-client-api-3.3.4.jar \
              /opt/components/flink-main-$INST-1/lib/
      sudo chown flink:flink /opt/components/flink-main-$INST-1/lib/hadoop-client-*.jar
    done
    # restart flink-main via chango admin
    ```

- **`createTemporaryView(rows, Schema)` fails with `Unable to find a field named 'order_id' in the physical data type derived from the given type information` (available fields: `[f0]`)** — `DataStream<RowData>` produced by a raw `MapFunction<String, RowData>` does not carry field-name type information; Flink 1.19's `SchemaTranslator` then refuses the declared schema. The recipe in §3 sidesteps this entirely by reading the topic through the SQL `kafka` connector with `format='json'` — the connector deserializes AND declares the schema in one place.

- **JobManager UI shows `0 TaskManagers`** — TaskManager couldn't reach the JobManager's RPC port. Check `/admin/api/flink/flink-main | jq '.instances[].host'` resolves on the TaskManager host (through your DNS or the `/etc/hosts` entries prepared on every node); the chango installer sets `jobmanager.rpc.address` to the JM's FQHN.
- **Iceberg sink throws `Failed to refresh token …`** — the `--polaris-cred` value (`client_id:client_secret`) is wrong. The credential comes from `GET /admin/api/polaris/polaris-main/credentials` and must be re-fetched after a Polaris re-install.
- **`SecurityException … is not allowed to data:Insert` for a user you intended to allow** — the resource in the message must match the policy: the catalog alias passed to `forSink` (`iceberg`) plus the table identifier. Check the user is in the group and the group has the policy attached (`GET /admin/iam/policies`).
- **`ClassNotFoundException` for `com.fasterxml.jackson...` from `chango-flink-authz`** — an older plugin jar that used unshaded Jackson, which Flink's `lib/` does not contain. The current jar uses Flink's shaded Jackson; replace the jar in `lib/` with the current release.
- **A user without a policy can still write** — the write did not go through a wrapped loader (SQL `INSERT`, Table API, or a plain `TableLoader`). Only `ChangoAuthzTableLoader` is checked.
- **First snapshot never lands** — either checkpointing didn't fire (TM log shows no `Triggering checkpoint`) or the Iceberg sink couldn't reach S3 (look for `S3 endpoint` errors). Verify `--s3-endpoint` reaches ShannonStore from the TM host; the chango admin's Network panel for `shannon-main` lists the live S3 endpoint.
- **Denial says `decision=ABSTAIN` even though I attached a policy** — the policy didn't deserialize (PascalCase field-name pitfall from Phase 1 §5.2.1 applies to every Ontul policy). Re-read the policy via `GET /admin/iam/policies` and confirm `Statement` is populated.
