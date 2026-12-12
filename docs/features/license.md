# License Manager

Four managed components are paid products: **ShannonStore** (object storage),
**NeoRunBase** (lakebase), **ItdaStream** (streaming) and **Mium** (agent).
From 3.1.0 each of them **checks its own license**. Chango does not gate
installation — the License Manager is where you register the license tokens;
chango hands each token to the product and shows the state the product
reports.

## Licensed components

| Component | License | Product setting that receives the key | Role that receives it |
|---|---|---|---|
| **shannonstore** | Yes | `shannonstore.license.key` | API servers |
| **neorunbase** | Yes | `neorunbase.license.key` | Coordinators |
| **itdastream** | Yes | `itdastream.license.key` | Brokers |
| **mium** | Yes | `mium.license.key` | Masters |
| ontul, kiok | No | — | — |
| postgres, polaris, trino, trino-gateway, kafka, schema-registry, spark, flink, ui-proxy | No | — | — |

## How the products decide

| State | What works |
|---|---|
| No key — **evaluation** | Everything, for **30 days** from the product's first start |
| Key installed — **licensed** | Everything, until the key's expiry (or with no end for a permanent key) |
| Evaluation ended / license expired | **New writes and new jobs are refused.** Reading, exporting and administration keep working, so data stays reachable while a key is obtained |

The products warn ahead of the end of the evaluation or license. Entering a key
lifts the restriction **without a restart**.

## Register a license

**Screen:** the settings icon in the header → **`License`** → **`Add License`**.
Paste the token into the field (`paste your license token (base64payload.base64sig)`)
and click **`Activate License`**.

- The **`Active Licenses`** table gains a row for that component
  (`Component` · `Type` · `Customer` · `Issued` · `Expires` · `Status`).
- The key goes straight into every running cluster of that product, without a
  restart. The result is shown per cluster: `Clusters — ss-1: applied`, or
  `not applied — <reason given by the product>`.
- Registering a key for the same component again replaces it.
- A forged or damaged token is refused with `license signature does not match`.

You can register tokens **before** installing the product — new installs then
receive the key in their configuration from the first start — or afterwards.

**API (secondary):**

```bash
curl -s -X POST $BASE/admin/api/license -H "Authorization: Bearer $T" \
     -H 'Content-Type: application/json' -d '{"token":"<token>"}'
#   response: clusters[] — the per-cluster result
```

## See the state of a cluster

**Screen:** the component in the left menu → select the cluster → **`License`** card.

| Shown | Meaning |
|---|---|
| `Evaluation` · `Days left` | Running without a key; days remaining |
| `Licensed` · `Licensed to` · `Expires` | A key is in effect |
| `Evaluation ended` / `License expired` | New writes are refused — register or replace the key |
| `Not reachable` | The product's status API did not answer |

The card reads the product's own status API through chango, so it shows what
the product decided.

**`Apply License Key`** — appears on the card when a key is registered but the
cluster is not yet `Licensed`; it pushes the registered key to that cluster now.
Chango also retries on its own: every 30 seconds it offers the registered key to
clusters that do not have it yet.

**API (secondary):**

```bash
curl -s $BASE/admin/api/license/status/shannonstore/ss-1 -H "Authorization: Bearer $T"
curl -s -X POST $BASE/admin/api/license/apply/shannonstore/ss-1 -H "Authorization: Bearer $T"
```

## Install and Configure

A registered key is also written into the product's setting (table above) on
every new install and on `Configure` → `Apply`. A value you type yourself into
the properties table of the configure screen takes precedence. Key values are
shown as `***` on screens and in API responses and are not written to logs.

## Token shape

```
<base64url(payload-json)>.<base64url(RSA-SHA256(payload))>
```

Payload (compact JSON):

```json
{
  "component":  "shannonstore",
  "type":       "eval",
  "customer":   "Example Corp",
  "issuedAt":   1717200000000,
  "expiresAt":  1719792000000
}
```

A token is issued for one component. Each product checks that the token names it
and refuses another product's token with the reason (for example
`issued for 'mium', not for ShannonStore`).

!!! warning "3.1.0 uses a new signing key"
    Chango 3.1.0 and the 1.1.0 products verify tokens against a **new public
    key**. Tokens issued for 3.0.x are not accepted by 3.1.0 — request
    reissued tokens from Cloud Chef Labs before you move to 3.1.0. 3.0.x
    installations keep accepting their existing tokens.

## Deactivate

**`Deactivate`** on a row of `Active Licenses` removes the key from chango's
License Manager (`DELETE /admin/api/license/<component>`). A product that has
already received the key keeps it; the product's own license screen is where a
key is managed inside the product.

## Cluster-wide replication

The leader's `LicenseManager` is the sole writer to its KMS-encrypted RocksDB
under `<chango.base.data.dir>/master/license/`. Every activate/deactivate
broadcasts `LICENSE_SYNC_PUSH` (opcode 241) to every follower + NM; the
periodic leader-pull also calls `LICENSE_FETCH_REQ` (242) at startup and on
the configured interval, so a follower restart never loses the cache. Reads are
local on every node; writes are leader-forwarded automatically.

KMS key id: `license` (separate from `iam` / `metadata-encryption`).
