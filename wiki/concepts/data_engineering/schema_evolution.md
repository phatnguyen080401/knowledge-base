---
title: Schema Evolution
tags: [data-engineering, metadata, compatibility-contracts, avro, protobuf]
created: 2026-12-07 21:39:03
updated: 2026-12-07 21:44:20
---

# Schema Evolution

Schema evolution is changing the structure of data (adding, removing, renaming, or retyping fields) while data written under older and newer versions of the schema stays readable. Its central vocabulary is the pair **backward** and **forward compatibility**, which say which side of a producer-consumer boundary may change first. It is the data-format counterpart of the compatibility promises in [[concepts/software_architecture/semantic_versioning|Semantic Versioning (SemVer)]].

## Why It Matters

Data outlives the code that wrote it. A Kafka topic retains records written by last month's producer, a lake table holds files from every past schema version, and a fleet of services never upgrades in one instant. At any moment some reader holds a different schema from some writer. Without a rule for which changes are safe, every schema change needs a coordinated stop-the-world deploy or risks a consumer failing on deserialization, often in a team that never saw the change. Compatibility rules turn "can I ship this change?" into a mechanical check that a registry or CI job can run, which is what [[concepts/data_engineering/chapter_7_implementing_data_contracts|Implementing Data Contracts]] enforces at pull-request time.

## Backward vs. Forward Compatibility

Both terms describe a reader with one schema version reading data written under another. The direction names which version is newer.

| Type | Guarantee | Who upgrades first | Typical need |
| --- | --- | --- | --- |
| **Backward** | Readers on the **new** schema can read data written with the **old** schema | Consumers, then producers | Replaying history; reading old files in a table |
| **Forward** | Readers on the **old** schema can read data written with the **new** schema | Producers, then consumers | Producers you cannot hold back while consumers lag |
| **Full** | Both | Either, in any order | Independent teams with independent release cycles |
| **None** | No check | Both at once, coordinated | Development, or a deliberate break onto a new topic or table |

> [!tip] Remembering the direction
> Name it from the reader's point of view. Backward compatibility means new code reads *backward* into old data. Forward compatibility means old code reads data from its *future*.

The upgrade order follows from the guarantee. Under backward compatibility, an old consumer may fail on new data, so every consumer must be on the new schema before any producer emits it. Under forward compatibility, a new consumer may fail on old data, so producers switch first and consumers follow once old data has aged out or been read.

The same terms apply to APIs, with a catch. A REST change called "backward compatible" must not break existing clients. In data terms, the new server must read old clients' requests (backward), *and* old clients must read the new server's responses (forward). Because a request-response API is read in both directions, an API's backward compatibility usually needs full compatibility at the payload level. This is why adding an optional response field is safe but adding a required request field is not ([[concepts/software_architecture/api_integration_protocols|API and Integration Protocols]]).

## A Worked Example

An `Order` event published to Kafka with Avro, version 1:

```json
{
  "type": "record", "name": "Order", "namespace": "com.example",
  "fields": [
    {"name": "order_id",      "type": "string"},
    {"name": "amount",        "type": "int"},
    {"name": "customer_name", "type": "string"},
    {"name": "coupon",        "type": ["null", "string"], "default": null}
  ]
}
```

The team wants version 2 to add a currency, allow amounts above 2^31, rename `customer_name`, and drop the unused `coupon`:

```json
{
  "type": "record", "name": "Order", "namespace": "com.example",
  "fields": [
    {"name": "order_id",  "type": "string"},
    {"name": "amount",    "type": "long"},
    {"name": "full_name", "type": "string", "aliases": ["customer_name"]},
    {"name": "currency",  "type": "string", "default": "USD"}
  ]
}
```

| Change in v2 | v2 reader on v1 data (backward) | v1 reader on v2 data (forward) |
| --- | --- | --- |
| Add `currency` with a default | Pass: fills `"USD"` | Pass: ignores the extra field |
| `amount`: `int` → `long` | Pass: `int` promotes to `long` | **Fail**: cannot narrow `long` to `int` |
| Rename via alias | Pass: alias maps `customer_name` to `full_name` | **Fail**: v1 expects `customer_name`, which has no default |
| Drop `coupon` (had a default) | Pass: ignores it | Pass: fills `null` |

v2 is backward compatible but not forward compatible. A registry in `BACKWARD` mode accepts it, and one in `FULL` mode rejects it. To ship v2 safely, upgrade every consumer to v2 first, then switch producers. To make it full compatible instead, keep `amount` as `int` and `customer_name` as it is, add `amount_long` and `full_name` as new fields with defaults, and stop populating the old ones later. That route is safe in any deploy order, but it leaves two fields with overlapping meaning in the schema permanently.

## Which Changes Are Safe

Under Avro's resolution rules, which Confluent Schema Registry's checks follow, the common changes fall out as below. The logic: a reader that expects a field the data lacks needs a default, and a reader that meets a field it does not know ignores it.

| Change | Backward (new reads old) | Forward (old reads new) |
| --- | --- | --- |
| Add a field **with** a default | Yes: the reader fills the default | Yes: the old reader ignores it |
| Add a field **without** a default | No: old data lacks the field | Yes: the old reader ignores it |
| Remove a field that **had** a default | Yes: the new reader ignores it | Yes: the old reader fills the default |
| Remove a field **without** a default | Yes: the new reader ignores it | No: the old reader requires it |
| Rename a field | Only with an alias in the new reader schema | No, unless the old field had a default |
| Widen a type (`int` → `long`) | Yes: Avro promotes on read | No: an `int` reader cannot read a `long` |
| Make a field nullable (`string` → `["null","string"]`) | Yes: a union reader accepts a `string` | No: a `string` reader cannot read `null` |
| Add an enum symbol | Yes: the new reader knows every old symbol | No, unless the enum declares a `default` symbol |
| Incompatible type change (`int` → `string`) | No | No |

==Adding and removing only fields that carry defaults is the one move that is safe in every direction==, which is why full compatibility in practice means "every field has a default."

Defaults have their own trade-off. A default makes a field safe to add, but the reader can no longer tell "this record predates the field" from "the value really is the default." In the worked example, every v1 order reads back as `"USD"`, which is wrong for any order that was really in euros. When "unknown" must stay distinguishable, use a nullable union with `"default": null`; Avro requires a union's default to match its first branch, so `null` goes first.

## Choosing a Compatibility Mode

Confluent Schema Registry checks each new schema version for a subject (usually one per topic value) against a configured mode: `BACKWARD` (the default), `FORWARD`, `FULL`, their `_TRANSITIVE` variants, or `NONE`. A non-transitive mode compares the new schema only with the **latest** registered version; a transitive mode compares it with **every** earlier version.

| Mode | Allowed changes (Avro) | Deploy order | Trade-off | Fits |
| --- | --- | --- | --- | --- |
| `BACKWARD` | Delete fields; add fields with defaults | Consumers first | Producers wait for the slowest consumer team; an old consumer that misses the upgrade fails at runtime | Few consumers you control, or consumers that must reread old data |
| `FORWARD` | Add fields; delete fields with defaults | Producers first | New consumers cannot rely on reading old data, so rewinding a topic is unsafe | Many external consumers who upgrade on their own schedule |
| `FULL` | Add or delete only fields with defaults | Any order | Strictest: no type widening, no renames, every field needs a default, and defaults blur "missing" with "default" | Independent teams on both sides with no release coordination |
| `*_TRANSITIVE` | Same rules, checked against all versions | As above | A mistake in an old version constrains every future version; the schema accumulates dead fields | Long retention, compacted topics, replay, tables |
| `NONE` | Anything | Lockstep | No protection at all | Development, or a brand-new subject for a deliberate break |

The transitive variants matter because compatibility is not transitive. Suppose v1 has `x: int`, v2 drops `x`, and v3 re-adds `x: string` with a default. Each step passes a backward check against its predecessor, but a v3 reader cannot read v1 data: the stored `int` cannot resolve to `string`. Any consumer that may read arbitrarily old data, such as one replaying a long-retention or compacted topic from the start, needs a transitive mode. Registries are covered as metadata infrastructure in [[concepts/data_governance/metadata_management|Metadata Management]] and as a [[concepts/data_engineering/kafka/apache_kafka|Apache Kafka]] ecosystem component.

## How Formats Implement It

### Avro

Avro always decodes with two schemas: the writer's, which must travel with the data or be fetched by ID from a registry, and the reader's. It matches fields by **name**, uses the reader's default for fields the writer lacked (and fails if there is none), skips writer fields the reader lacks, and applies a fixed set of promotions (`int` → `long`, `float`, or `double`; `long` → `float` or `double`; `float` → `double`; `string` ↔ `bytes`). Renames work through `aliases` on the reader schema, and an enum can declare a `default` symbol for values an old reader does not know.

The trade-off is that the writer schema must always be available. Avro binary carries no field names or tags, so a record is unreadable without its exact writer schema. That is why Avro on Kafka is nearly always paired with a registry, and the registry becomes a dependency of every producer and consumer.

### Protobuf

Protobuf matches fields by **number**, not name, and parsers skip unknown field numbers, which makes added fields forward compatible. A missing field reads as its zero value (`""`, `0`, `false`), which makes added fields backward compatible too, but it cannot be told apart from a real zero unless the field is declared `optional`, which tracks presence.

```proto
message Order {
  string order_id = 1;
  int64  amount = 2;          // was int32: wire-compatible, but see below
  string full_name = 3;       // renamed from customer_name; number unchanged
  reserved 4;                 // was coupon
  reserved "coupon";
  optional string currency = 5;
}
```

- **Renames** are safe in the binary encoding because the number is unchanged. They break the JSON mapping and any code that refers to fields by name.
- **Never reuse a field number.** If a new field took number 4, old readers would decode it as `coupon`, and old data would decode as the new field. Nothing errors; the data is silently wrong. `reserved` makes the compiler refuse reuse.
- **Type changes** among `int32`, `uint32`, `int64`, `uint64`, and `bool` are wire-compatible, but an old `int32` reader truncates a large `int64` value without error. "Wire-compatible" is weaker than "safe."
- **`required` fields** (proto2) cannot be added or removed safely. proto3 drops them for this reason.
- Confluent recommends `BACKWARD_TRANSITIVE` for Protobuf because adding a new message type is not forward compatible.

### JSON Schema

JSON Schema has no read-time resolution step and no defaults applied on decode. Compatibility depends on the content model:

```json
{"type": "object",
 "properties": {"order_id": {"type": "string"}, "amount": {"type": "integer"}},
 "required": ["order_id"],
 "additionalProperties": false}
```

With `"additionalProperties": false` (a closed model), an old validator rejects any field it does not know, so adding a field is not forward compatible. With an open model, any extra field passes, but the schema then says nothing about the type of fields it does not list, so the compatibility check can prove little. This is the trade-off: JSON is self-describing and needs no registry to decode, but its schemas are validation rules, not a resolution contract.

### Table Formats

A table's files are never rewritten when its schema changes, so every query is a new-schema reader over old files. Table evolution is therefore inherently a backward-compatibility problem.

**Iceberg** tracks columns by ID, so these Spark SQL statements are metadata-only and never rewrite data:

```sql
ALTER TABLE db.orders ADD COLUMN currency string;
ALTER TABLE db.orders RENAME COLUMN customer_name TO full_name;
ALTER TABLE db.orders ALTER COLUMN amount TYPE bigint;   -- int → long: an allowed promotion
ALTER TABLE db.orders DROP COLUMN coupon;
```

Because the identity is the ID, a dropped column that is later re-added under the same name gets a new ID and never shows the old values. Only safe promotions are allowed (`int` → `long`, `float` → `double`, widening a decimal's precision); anything else needs a new column or a table rewrite.

**Delta Lake** enforces the table schema on write and rejects a mismatched DataFrame. Additive change is opt-in per write, and renames or drops need column mapping:

```python
(df.write.format("delta").mode("append")
   .option("mergeSchema", "true")          # add new columns from df to the table
   .saveAsTable("orders"))
```

```sql
ALTER TABLE orders SET TBLPROPERTIES (
  'delta.columnMapping.mode' = 'name',
  'delta.minReaderVersion' = '2',
  'delta.minWriterVersion' = '5');
ALTER TABLE orders RENAME COLUMN customer_name TO full_name;
```

The trade-off: enabling column mapping upgrades the table protocol, so older readers and some external engines can no longer read the table. A type change outside what the version supports needs `mode("overwrite")` with `overwriteSchema`, which rewrites the whole table. Newer Delta releases add type widening (`delta.enableTypeWidening`) for some promotions without a rewrite. The ingestion-side policy for new columns arriving in source files is covered in [[concepts/data_engineering/databricks/auto_loader|Auto Loader]].

## Evolving Database Schemas

A relational schema has one live version shared by every service connected to it, so there is no read-time resolution to lean on. A rename such as `ALTER TABLE orders RENAME COLUMN customer_name TO full_name` is instant, but during a rolling deploy the old and new application versions run side by side, and whichever one does not match the column name fails. Instead, a breaking change is split into compatible steps. This is the **expand-and-contract** (parallel change) pattern:

1. **Expand.** Add the new structure alongside the old one; nothing reads it yet.
2. **Migrate.** Deploy writers that write both, backfill existing rows, then move readers to the new structure.
3. **Contract.** Once no reader uses the old structure, drop it in a later migration.

```sql
-- Release 1: expand
ALTER TABLE orders ADD COLUMN full_name text;

-- Release 2: the app writes both columns; backfill in small batches to limit lock time
UPDATE orders SET full_name = customer_name
WHERE full_name IS NULL AND id BETWEEN 1 AND 10000;

-- Release 3: the app reads only full_name

-- Release 4: contract, once nothing reads customer_name
ALTER TABLE orders DROP COLUMN customer_name;
```

Each step is backward and forward compatible with the code deployed on either side of it, so application rollouts and rollbacks never meet a schema they cannot use. The cost is three or four releases instead of one, a window where two columns must be kept in sync (in application code or a trigger), and the discipline to actually run the contract step; skipped contract steps are how schemas fill with dead columns. The same reasoning applies to the serialized state of a streaming job across releases, covered in [[concepts/data_engineering/stateful_vs_stateless_stream_processing|Stateful vs. Stateless Stream Processing]].

## Resolving Breaking Changes

When a change cannot pass the compatibility check, there are five ways through it. They trade safety against effort and against how much history stays readable.

| Strategy | How | Trade-off |
| --- | --- | --- |
| **Make it additive** | Add a new field with a default, populate both, deprecate the old one, stop writing it later | Cheapest and safe in any order, but the old field often lives forever, and consumers must know which field is authoritative |
| **Expand and contract** | The stepwise migration above, applied to a table or a message schema | Safe with rolling deploys and rollback; costs several releases and a dual-write window |
| **New versioned stream or table** | Publish to `orders.v2` (a new registry subject) or `orders_v2`, run both during migration, retire v1 | Clean schema, no legacy fields; consumers must migrate explicitly, storage doubles for a while, and ordering across the two topics is lost |
| **Translate on read (upcasting)** | Consumers, or one shared library, convert v1 records to the v2 shape as they read them | Producers change freely and history stays as written; the conversion logic grows with every version and every reader must run it |
| **Rewrite history** | Reprocess the topic into a new topic, or rewrite the table under the new schema | Afterwards there is one schema and no legacy; costs compute, can need downtime, and breaks consumer offsets and incremental pipelines that see every row change |

```mermaid
flowchart TD
    A["Change fails the compatibility check"] --> B{"Can it be expressed<br/>as an added field?"}
    B -- yes --> C["Make it additive"]
    B -- no --> D{"Do all readers deploy<br/>within your control?"}
    D -- yes --> E["Expand and contract"]
    D -- no --> F{"Must old data be readable<br/>under the new schema?"}
    F -- no --> G["New versioned topic or table"]
    F -- yes --> H["Translate on read,<br/>or rewrite history"]
```

> [!warning] Semantic changes pass every check
> Compatibility checkers compare structure, not meaning. Changing `amount` from dollars to cents, or a timestamp from local time to UTC, keeps the same name and type and passes every mode while corrupting every downstream calculation. A change of meaning is always a new field (`amount_cents`), never an in-place edit.

Never resolve a rejection by switching a shared subject to `NONE` and registering the schema anyway. The check passes, but every consumer that was relying on it breaks at runtime instead of at registration.

## Where to Enforce Compatibility

| Point | Example | Catches a break | Trade-off |
| --- | --- | --- | --- |
| **CI, before merge** | Data contract tests, `buf breaking` for Protobuf, the registry's compatibility-test endpoint | Before it ships, with the author still on the change | Only covers schemas that live in the checked repository |
| **Registration or write time** | Schema Registry on produce, Delta Lake schema enforcement | Before bad data lands | The producer fails in production, and the registry is now a runtime dependency |
| **Read time** | Schema-on-read over raw files, a rescue column for unexpected fields | Never; it tolerates the break | Nothing is blocked, but errors surface late, in someone else's pipeline, often as silent nulls |

Enforcing at the earliest point works best, with registration-time checks as the backstop. Read-time tolerance suits raw landing zones, where losing data is worse than ingesting it messily.

## Common Failures and Fixes

| Symptom | Cause | Fix |
| --- | --- | --- |
| Registry rejects a new schema as incompatible (HTTP 409) | The change breaks the subject's mode, often a new field without a default | Add a default or alias; if the break is intended, use a new subject, not `NONE` |
| Avro consumer fails with a missing-field error | A reader schema expects a field the writer lacked and has no default | Add a default to the reader schema; check reader schemas in CI, not only writer schemas |
| Delta write fails with a schema mismatch | The DataFrame has new or retyped columns | `mergeSchema` for intended additions; fix the upstream cast for type drift. Avoid session-wide auto-merge, which turns upstream typos into new columns |
| Spark fails or returns nulls reading a plain Parquet directory | Files written under different types for the same column | Rewrite the offending partitions, or move to a table format that records the schema per version |
| Protobuf data is quietly wrong, with no error | A field number was reused | Restore the old meaning, mark numbers `reserved`, add `buf breaking` to CI |
| Old Avro consumer fails on a new enum value | The enum has no `default` symbol | Add a default symbol before adding values; in Protobuf, reserve `0` for `UNSPECIFIED` |
| Numbers change scale after a release, with no error | A semantic change in place | Revert, and ship the new meaning as a new field |

## Related Concepts

- [[concepts/software_architecture/semantic_versioning|Semantic Versioning (SemVer)]]: the same compatibility promise expressed as a version number; a schema change that breaks backward compatibility is a MAJOR change to a data contract
- [[concepts/data_engineering/chapter_7_implementing_data_contracts|Implementing Data Contracts]]: a CI-enforced contract that blocks breaking schema changes and steers producers toward additive ones
- [[concepts/data_engineering/kafka/apache_kafka|Apache Kafka]]: the setting where Schema Registry compatibility modes are most often configured, and where retention makes transitivity matter
- [[concepts/data_governance/metadata_management|Metadata Management]]: schema registries and catalogs are where schema versions are stored and compared
- [[concepts/data_engineering/databricks/auto_loader|Auto Loader]]: what happens at ingestion when source files arrive with new columns
- [[concepts/data_architecture/data_architecture|Data Architecture]]: open table formats, whose schema evolution is part of what makes a lakehouse workable
- [[concepts/data_engineering/stateful_vs_stateless_stream_processing|Stateful vs. Stateless Stream Processing]]: state snapshots are long-lived serialized data that must evolve compatibly across job releases
- [[concepts/software_architecture/api_integration_protocols|API and Integration Protocols]]: request-response APIs need compatibility in both directions, and gRPC inherits Protobuf's field-number rules

## References

- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 4: the backward/forward definitions in terms of old and new code, and how Avro, Protobuf, and Thrift handle evolution
- [Apache Avro specification, Schema Resolution](https://avro.apache.org/docs/current/specification/): writer/reader resolution, defaults, promotions, aliases, and enum defaults
- [Confluent Schema Registry: Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html): the compatibility modes, allowed changes per mode, upgrade order, and the Protobuf recommendation
- [Protocol Buffers: Updating a Message Type](https://protobuf.dev/programming-guides/proto3/#updating): field-number rules, `reserved`, and wire-compatible type changes
- [Apache Iceberg: Evolution](https://iceberg.apache.org/docs/latest/evolution/): ID-based column tracking and allowed type promotions
- [Delta Lake: Column Mapping](https://docs.delta.io/latest/delta-column-mapping.html): rename and drop support and the protocol versions they require
