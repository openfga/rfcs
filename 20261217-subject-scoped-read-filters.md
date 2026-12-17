# Meta

- Name: Subject-Scoped Read Filters
- Start Date: 2026-12-17
- Author(s): @li2266
- Status: Draft
- RFC Pull Request: (leave blank)
- Relevant Issues:
  - [openfga/roadmap#33](https://github.com/openfga/roadmap/issues/33) — Improved Filtering for Read API; lists "By user" among the cases that need it
  - [openfga/roadmap#34](https://github.com/openfga/roadmap/issues/34) — Async Bulk Delete API; blocked by roadmap#33
  - [openfga/openfga#463](https://github.com/openfga/openfga/issues/463) — read tuples specifying only user
  - [openfga/community#250](https://github.com/openfga/community/issues/250) — get all tuples related to a user without specifying relation or object
  - [openfga/openfga#1223](https://github.com/openfga/openfga/issues/1223) — delete tuples for a user-object pair without relation; closed into roadmap#34
  - [openfga/openfga#1930](https://github.com/openfga/openfga/issues/1930) — test-store tuple cleanup and per-entity deletion; closed into roadmap#34
  - [openfga/openfga#2342](https://github.com/openfga/openfga/issues/2342) — multi-item request whose final bullet asks to delete all tuples for a user or object
- Supersedes: N/A

# Summary

Allow `Read` to accept a `tuple_key` that has a `user` (and optionally a `relation`) but no `object`. One paginated query then returns every stored tuple whose `user` is exactly that value, across all object types. This is the "By user" case in roadmap#33 and the enumeration step that bulk deletion (roadmap#34) is waiting on.

PostgreSQL and MySQL serve the query from the existing `idx_user_lookup` index, with no schema change. SQLite gets the equivalent index. A datastore that cannot serve the query says so through a new capability method, and the request fails with `unimplemented`.

Pagination keeps today's ULID order. That is cheap for a subject with a few hundred tuples and slow for one with very many, such as `user:*`. [Drawbacks](#drawbacks) gives the measurements.

# Definitions

- **Subject**: the value of a tuple's `user` field. It is an object (`user:anne`), a typed wildcard (`user:*`) or a userset (`group:eng#member`).
- **Subject-scoped Read**: a `Read` request whose `tuple_key` has a subject, optionally a `relation`, and no `object`. Matching is exact: `group:eng` does not match `group:eng#member`. Tuples in which the value appears as the object are not returned; `Read` with an `object` already returns those.

# Motivation

`Read` rejects any `tuple_key` that has no object type. Two roadmap items need that restriction lifted for subjects.

1. **Inspection and offboarding ([roadmap#33](https://github.com/openfga/roadmap/issues/33)).** Listing every tuple for a user, service account or group takes one `Read` per object type in the model today. If a type was removed from the model and its tuples were left behind, a client that walks the latest model misses them. A client can instead read the whole store and filter, at the cost of paging through every tuple.
2. **Bulk deletion ([roadmap#34](https://github.com/openfga/roadmap/issues/34)).** roadmap#34 lists roadmap#33 as a blocker. Once `Read` returns a subject's tuples across types, clients and the `fga` CLI can delete them with `Write` and `on_missing: "ignore"`, without waiting for a server-side job scheduler.

# What it is

`Read` accepts one more shape of `tuple_key`. A `tuple_key`, when present, must have one of:

- an object type, plus an object id or a `user` (today's rule); or
- no object, and a subject (new).

| `tuple_key` | Today | Proposed | Datastore without support |
| :---- | :---- | :---- | :---- |
| `{user: "user:anne"}` | `400` | `200` | `404`, code `unimplemented` |
| `{user: "group:eng#member", relation: "viewer"}` | `400` | `200` | `404`, code `unimplemented` |
| any other shape | — | unchanged | unchanged |

The last column is the HTTP response. gRPC callers receive `UNIMPLEMENTED`. [Datastore capability](#2-datastore-capability) explains both.

For each persona:

- **Application developers** can list or remove everything granted to a subject without looping over the model's types.
- **Platform operators** can audit or purge a subject with the existing `fga` CLI and SDKs.
- **Custom datastore authors** declare whether their datastore can serve the query.

Suppose a store contains these three tuples:

- `organization:acme#member@user:anne`
- `document:roadmap#editor@user:anne`
- `document:spec#viewer@group:eng#member`

## Example 1: Read all tuples for a subject

`Read(user: "user:anne")` returns `organization:acme#member@user:anne` and `document:roadmap#editor@user:anne`, although they belong to different object types.

## Example 2: Filter by subject and relation

`Read(user: "group:eng#member", relation: "viewer")` returns `document:spec#viewer@group:eng#member`.

## Example 3: Find everything that refers to a subject

To find everything that refers to `user:anne`, a client makes two reads. `Read(user: "user:anne")` returns the tuples that grant something to her. `Read(object: "user:anne")`, which works today, returns the tuples about her. For a group, the client also reads each userset it has used, such as `group:eng#member`.

# How it Works

## 1. Request validation

In [`ReadQuery.Execute`](https://github.com/openfga/openfga/blob/main/pkg/server/commands/read.go#L70-L77), a `tuple_key` with no object is accepted when its `user` is a subject. Any other `tuple_key` with no object is rejected with the existing `400` validation error, as today.

No proto validation changes. `ReadRequestTupleKey.object` may already be empty, and `ReadRequestTupleKey.user` must already match `^[^\s]{1,511}:[^\s]{1,511}$`. Only the `rpc Read` description in `openfga_service.proto` changes, because it says `tuple_key.object` is mandatory.

Store-level authorization of `Read` is unchanged.

## 2. Datastore capability

A datastore that is partitioned by object type may have no index that leads with the subject, and would have to scan the store. Each datastore therefore declares whether it supports the query, through one new method on the existing [`storage.RelationshipTupleReader`](https://github.com/openfga/openfga/blob/main/pkg/storage/storage.go#L162) interface:

```go
type RelationshipTupleReader interface {
    Querier(consistency openfgav1.ConsistencyPreference) adapter.Querier
    SupportsSubjectRead() bool // new
    // ... other existing methods
}
```

The four built-in datastores return `true`.

When the method returns `false`, `Read` returns `codes.Unimplemented` without calling the datastore. HTTP callers get what [`NewEncodedError`](https://github.com/openfga/openfga/blob/main/pkg/server/errors/encoded_errors.go#L99-L120) produces for that code today: status `404` with `{"code":"unimplemented"}`.

Adding a method breaks external implementations of the interface at compile time. `Querier` was added to the same interface in the same way in v1.23.0 ([openfga/openfga#3316](https://github.com/openfga/openfga/pull/3316)). The break is deliberate: a datastore that has not been updated cannot accept the query silently and scan.

## 3. Storage

- **PostgreSQL and MySQL.** `postgres.go` and `mysql.go` already treat object type, object id and relation as optional predicates. The query is:

  ```sql
  SELECT store, object_type, object_id, relation, _user, condition_name, condition_context, ulid, inserted_at
  FROM tuple
  WHERE store = $1 AND _user = $2 [AND relation = $3] [AND ulid >= $4]
  ORDER BY ulid
  LIMIT $5; -- page_size + 1
  ```

  `(store, _user)` and `(store, _user, relation)` are the leading columns of `idx_user_lookup`, added in [openfga/openfga#2661](https://github.com/openfga/openfga/pull/2661). The index is `(store, _user, relation, object_type, object_id collate "C")` on PostgreSQL and `(store, _user, relation, object_type, object_id)` with `utf8mb4_bin` collation on MySQL. No new index is needed. That matters because [openfga/openfga#2772](https://github.com/openfga/openfga/pull/2772) declined to add an index for each filter combination.

- **SQLite.** No existing index leads with the subject. A new migration adds an equivalent index on `(store, user_object_type, user_object_id, user_relation, relation, object_type, object_id)`.
- **Memory.** `memory.go` already matches an empty `Object` with an exact `User`.

A conformance test in `pkg/storage/test` asserts exact matching on every datastore: a read for `group:eng` must not return `group:eng#member` tuples.

## 4. Cost

Let `M` be the subject's tuples, `K` the object types in the model, and `P <= 100` the page size. Round trips fall from up to `K + ceil(M / P)` plus a model read to `ceil(M / P)`.

`idx_user_lookup` finds the subject's tuples but is not ordered by ULID. Each page therefore reads all `M` index entries and their rows, filters on the cursor, and sorts. Reading every page costs `O(M^2 / P)` row reads.

The table shows eight plans on PostgreSQL 16.13 with OpenFGA `main` at `b97ce66`. The database holds about 1.36 million tuples in 38 stores. The target store holds 1,000,000 of them plus the two test subjects, across 10 object types. Each query uses `LIMIT 101`, and `ANALYZE` ran after seeding. Timings are omitted because the runs used one local machine.

| | Subject (tuples) | `relation` | Page | Index used | Rows read → returned | Buffers |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| A1 | `user:anne` (250) | | first | `idx_user_lookup` | 250 → 101 | 131 |
| A2 | | | late | `idx_user_lookup` | 250 → 50 | 131 |
| A3 | | `viewer` | first | `idx_user_lookup` | 125 → 101 | 66 |
| A4 | | `viewer` | late | `idx_user_lookup` | 125 → 25 | 66 |
| B1 | `user:*` (100,000) | | first | `idx_tuple_ulid` | 1,257,380 → 101 | 101,912 |
| B2 | | | late | `idx_tuple_ulid` | 101 → 101 | 7 |
| B3 | | `viewer` | first | `idx_tuple_ulid` | 1,257,481 → 101 | 101,916 |
| B4 | | `viewer` | late | both (`BitmapAnd`) | 50,200 index entries → 100 | 914 |

- **A1–A4.** Every page reads all of the subject's tuples, or all with that relation. The cost is the same on the first page and on a late one.
- **B1, B3.** For a subject this common, the planner walks `idx_tuple_ulid` instead. Here the `user:*` tuples have the highest ULIDs in the table, so the first page passes every other tuple in every store before its first match. This is the worst case for that plan: the planner expected the matches to be spread through the table.
- **B2, B4.** These late pages cost far less, but only because nothing follows the `user:*` tuples in `idx_tuple_ulid`. If other tuples had been written after them, the last page would walk all of those under the same plan. B4 also still reads all 50,000 `idx_user_lookup` entries for the relation.

<details>
<summary>Setup and raw EXPLAIN output</summary>

- **Base data**: 1,257,029 tuples in 38 stores, 1,000,000 of them in the target store. With the two test subjects the table holds 1,357,279.
- **`A1–A4`**: `user:anne` with 250 tuples: 125 `viewer` and 125 `editor`, 25 per type, ULIDs `01M8...0001..0250`.
- **`B1–B4`**: `user:*` with 100,000 tuples: 50,000 `viewer` and 50,000 `editor`, 10,000 per type, ULIDs `01M9...000001..100000`, which sort after every other tuple.

```sql
EXPLAIN (ANALYZE, BUFFERS, TIMING OFF, SUMMARY OFF)
SELECT store, object_type, object_id, relation, _user, condition_name, condition_context, ulid, inserted_at
FROM tuple
WHERE store = '01M7DPY9MC73RC01FBNYKE4D2M'
  AND _user = $user
  -- optional: AND relation = 'viewer'
  -- optional: AND ulid >= $cursor
ORDER BY ulid
LIMIT 101;
```

```
--- A1: M=250 (user:anne), Page 1, without relation ---
 Limit  (cost=60.65..60.73 rows=30 width=134) (actual rows=101 loops=1)
   Buffers: shared hit=131
   ->  Sort  (cost=60.65..60.73 rows=30 width=134) (actual rows=101 loops=1)
         Sort Key: ulid
         Sort Method: top-N heapsort  Memory: 47kB
         Buffers: shared hit=131
         ->  Index Scan using idx_user_lookup on tuple  (cost=0.55..59.92 rows=30 width=134) (actual rows=250 loops=1)
               Index Cond: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:anne'::text))
               Buffers: shared hit=131

--- A2: M=250 (user:anne), Late Page (ulid >= row 201), without relation ---
 Limit  (cost=60.00..60.01 rows=2 width=134) (actual rows=50 loops=1)
   Buffers: shared hit=131
   ->  Sort  (cost=60.00..60.01 rows=2 width=134) (actual rows=50 loops=1)
         Sort Key: ulid
         Sort Method: quicksort  Memory: 31kB
         Buffers: shared hit=131
         ->  Index Scan using idx_user_lookup on tuple  (cost=0.55..59.99 rows=2 width=134) (actual rows=50 loops=1)
               Index Cond: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:anne'::text))
               Filter: (ulid >= '01M80000000000000000000201'::text)
               Rows Removed by Filter: 200
               Buffers: shared hit=131

--- A3: M=250 (user:anne, 125 viewer), Page 1, with relation=viewer ---
 Limit  (cost=8.58..8.59 rows=1 width=134) (actual rows=101 loops=1)
   Buffers: shared hit=66
   ->  Sort  (cost=8.58..8.59 rows=1 width=134) (actual rows=101 loops=1)
         Sort Key: ulid
         Sort Method: quicksort  Memory: 41kB
         Buffers: shared hit=66
         ->  Index Scan using idx_user_lookup on tuple  (cost=0.55..8.57 rows=1 width=134) (actual rows=125 loops=1)
               Index Cond: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:anne'::text) AND (relation = 'viewer'::text))
               Buffers: shared hit=66

--- A4: M=250 (user:anne, 125 viewer), Late Page (ulid >= row 201), with relation=viewer ---
 Limit  (cost=8.59..8.59 rows=1 width=134) (actual rows=25 loops=1)
   Buffers: shared hit=66
   ->  Sort  (cost=8.59..8.59 rows=1 width=134) (actual rows=25 loops=1)
         Sort Key: ulid
         Sort Method: quicksort  Memory: 28kB
         Buffers: shared hit=66
         ->  Index Scan using idx_user_lookup on tuple  (cost=0.55..8.58 rows=1 width=134) (actual rows=25 loops=1)
               Index Cond: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:anne'::text) AND (relation = 'viewer'::text))
               Filter: (ulid >= '01M80000000000000000000201'::text)
               Rows Removed by Filter: 100
               Buffers: shared hit=66

--- B1: M=100,000 (user:*), Page 1, without relation ---
 Limit  (cost=0.43..140.87 rows=101 width=134) (actual rows=101 loops=1)
   Buffers: shared hit=64634 read=37278 written=14749
   ->  Index Scan using idx_tuple_ulid on tuple  (cost=0.43..112744.76 rows=81082 width=134) (actual rows=101 loops=1)
         Filter: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:*'::text))
         Rows Removed by Filter: 1257279
         Buffers: shared hit=64634 read=37278 written=14749

--- B2: M=100,000 (user:*), Late Page (ulid >= row 99,801), without relation ---
 Limit  (cost=0.43..146.89 rows=101 width=134) (actual rows=101 loops=1)
   Buffers: shared hit=2 read=5
   ->  Index Scan using idx_tuple_ulid on tuple  (cost=0.43..1138.75 rows=785 width=134) (actual rows=101 loops=1)
         Index Cond: (ulid >= '01M90000000000000000099801'::text)
         Filter: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:*'::text))
         Buffers: shared hit=2 read=5

--- B3: M=100,000 (user:*, 50,000 viewer), Page 1, with relation=viewer ---
 Limit  (cost=0.43..3889.65 rows=101 width=134) (actual rows=101 loops=1)
   Buffers: shared hit=65864 read=36052
   ->  Index Scan using idx_tuple_ulid on tuple  (cost=0.43..116137.96 rows=3016 width=134) (actual rows=101 loops=1)
         Filter: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (relation = 'viewer'::text) AND (_user = 'user:*'::text))
         Rows Removed by Filter: 1257380
         Buffers: shared hit=65864 read=36052

--- B4: M=100,000 (user:*, 50,000 viewer), Late Page (ulid >= row 99,801), with relation=viewer ---
 Limit  (cost=1120.01..1120.09 rows=29 width=134) (actual rows=100 loops=1)
   Buffers: shared hit=4 read=910
   ->  Sort  (cost=1120.01..1120.09 rows=29 width=134) (actual rows=100 loops=1)
         Sort Key: ulid
         Sort Method: quicksort  Memory: 38kB
         Buffers: shared hit=4 read=910
         ->  Bitmap Heap Scan on tuple  (cost=1005.55..1119.31 rows=29 width=134) (actual rows=100 loops=1)
               Recheck Cond: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:*'::text) AND (relation = 'viewer'::text) AND (ulid >= '01M90000000000000000099801'::text))
               Heap Blocks: exact=5
               Buffers: shared hit=4 read=910
               ->  BitmapAnd  (cost=1005.55..1005.55 rows=29 width=0) (actual rows=0 loops=1)
                     Buffers: shared hit=3 read=906
                     ->  Bitmap Index Scan on idx_user_lookup  (cost=0.00..342.25 rows=3016 width=0) (actual rows=50000 loops=1)
                           Index Cond: ((store = '01M7DPY9MC73RC01FBNYKE4D2M'::text) AND (_user = 'user:*'::text) AND (relation = 'viewer'::text))
                           Buffers: shared read=904
                     ->  Bitmap Index Scan on idx_tuple_ulid  (cost=0.00..663.03 rows=13147 width=0) (actual rows=200 loops=1)
                           Index Cond: (ulid >= '01M90000000000000000099801'::text)
                           Buffers: shared hit=3 read=2
```

</details>

## 5. SDKs and CLI

No changes are needed. The five official SDKs and `openfga/cli` already send a `Read` that has only `user` set, without validating `object` on the client. `fga tuple read --user user:anne --max-pages=0` works against a server that has this change.

## 6. Changes by repository

- `openfga/api`: update the `rpc Read` description.
- `openfga/openfga`: the validation change, the capability method, the SQLite migration, and command and storage tests.
- `openfga/openfga.dev`: the `Read` API docs and a note for custom datastores.

# Migration

- **Public API**: backwards compatible. Every request that is valid today stays valid and returns the same result.
- **Database schema**: no change on PostgreSQL or MySQL. SQLite gets one additive `CREATE INDEX IF NOT EXISTS` migration, with the index's storage and write cost on SQLite only.
- **Custom Go datastores**: must add `SupportsSubjectRead() bool` to compile against the new version. Return `true` if the datastore has an index that leads with the subject, and `false` otherwise.

# Drawbacks

1. **`Read` accepts a request on some datastores and rejects it on others.** Client code that uses the new shape is not portable to a deployment whose datastore returns `false`.
2. **Subjects with very many tuples page slowly.** Subjects with tens or hundreds of tuples are unaffected. For a subject such as `user:*` with 100,000 tuples, keeping `ORDER BY ulid` has two costs.
   - Reading every page through `idx_user_lookup` takes `O(M^2 / P)` row reads, about `10^8` at `P = 100`. That is up to `K` times the heap fetches of per-type pagination when the tuples span `K` types.
   - The planner can choose `idx_tuple_ulid`, which has no leading `store` column on PostgreSQL or MySQL. In the worst case (plans B1 and B3) a single page walks the tuples of every store. With `HIGHER_CONSISTENCY` the scan runs on the primary. A client timeout does not cancel a SQL scan that is already running.

   Index-ordered pagination removes both costs with no new index ([Alternatives](#alternatives) 1). It changes the continuation token, so I propose it as a follow-up ([Unresolved Questions](#unresolved-questions) 2).
3. **External datastores break at compile time**, as described under [Datastore capability](#2-datastore-capability).

# Alternatives

1. **Index-ordered (keyset) pagination over `idx_user_lookup`.** `Read` does not guarantee an order. Paging a subject-scoped read by `(relation, object_type, object_id)` instead of `ulid` removes the sort, keeps the planner off `idx_tuple_ulid`, and makes reading every page `O(M)`, with no new index. The cost is a second continuation-token format and collation handling across engines (`C` and `utf8mb4_bin`).
2. **Add a `(store, _user, ulid)` index.** ULID pagination becomes `O(M)` with no change to cursors. It adds write overhead to every tuple and runs against the reasoning in [openfga/openfga#2772](https://github.com/openfga/openfga/pull/2772).

# Prior Art

- **Google Zanzibar.** Section 2.4.1 of the [Zanzibar paper](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) describes a `Read` that returns stored tuples by tupleset filter, without evaluating userset rewrites. Clients use it to display ACLs or group membership, or to prepare later writes. Section 3.1.1 stores each namespace in its own Spanner database, so a Zanzibar `Read` is scoped to one namespace and does not sweep a principal across namespaces.
- **SpiceDB.** [`ReadRelationships` and `DeleteRelationships`](https://github.com/authzed/api/blob/main/authzed/api/v1/permission_service.proto#L23-L50) make `resource_type` optional and accept an `optional_subject_filter`. SpiceDB also allows filtering by `subject_type` alone and warns that unindexed combinations are much slower. This RFC is stricter and requires a complete subject.

# Unresolved Questions

1. `SupportsSubjectRead()` breaks external `RelationshipTupleReader` implementations at compile time, as `Querier` did. Is that acceptable again, or would you prefer an optional interface that defaults to unsupported? If a method is acceptable, should it be this one-shape boolean, or a general `SupportsReadFilter(filter)` that later roadmap#33 shapes can reuse?
2. Should index-ordered pagination for this filter be part of this RFC? I propose a separate RFC, because a new continuation token affects the exported `ContinuationTokenSerializer` interface and needs rolling-upgrade handling across replicas.

## Out of scope

- **Other roadmap#33 filter combinations (object type only, or relation only).** The current schemas have no index that leads with those filters. This RFC covers only the query that `idx_user_lookup` already serves.
- **Server-side asynchronous bulk delete ([roadmap#34](https://github.com/openfga/roadmap/issues/34)).** This RFC provides the `Read` that unblocks it. The deletion job is separate work.
