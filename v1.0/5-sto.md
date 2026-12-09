Drafts of the epic "SQLite store" and its issues, rewritten on 2026-12-02. Format: [`index.md`](./index.md), section "How to enter the issues".

---

# [Epic] SQLite store

`infrastructure/sql` stores the data of v1.0 in SQLite and passes every store contract suite of `core-testkit` (goal G6). Each suite comes with the pull request that implements its port, so no suite exists without an implementation.

## Done when

- [ ] `./mvnw -pl infrastructure/sql -am verify` runs every store contract suite against SQLite, the suite of DEC-6 included.
- [ ] Each contract class of a store port has test methods.
- [ ] Once a second schema version exists, a test upgrades a SQLite file of the previous schema version (point F3).

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: STO-1 to STO-8. The epic blocks no issue.

---

# STO-1: Store the Indexing Runs, the Run leases and the run snapshots

Only one run may hold a Project at a time, also across two processes. `RunRegistry` and `RunStatusReader` keep the Indexing Runs, the Run leases and the run snapshots. This issue writes the first code of `infrastructure/sql`.

## Done when

- [ ] `RunRegistryContract` and `RunStatusReaderContract` test each statement of their column "The suite proves", and SQLite passes them.
- [ ] Two processes that begin a run for one Project at one time get one `Started` and one `AlreadyActive`.
- [ ] No id of an Indexing Run or of a Rebuild occurs twice in one store.
- [ ] Flyway creates the schema in an empty file, and the store refuses a file with a newer schema version.
- [ ] `infrastructure/sql/README.md` describes the table layout, and says that the layout carries no compatibility promise (constraint C13).

## Not included

- The Reset, `WindowMismatch` and the Index window, which come after v1.0
- PostgreSQL

## Start here

- `ports.md`, rows `RunRegistry` and `RunStatusReader`
- ADR 0002, amendment "lost Run lease"
- `infrastructure/sql/README.md`

---

To enter. Parent: "SQLite store". Label: `feature`. Milestone: `v1.0`. Blocked by: none.

---

# STO-2: Append Facts, Commit stubs, Blobs and Checkpoints

An Indexing Run appends each batch to `FactLog`. A run can fail in the middle of a batch or send a batch twice, so the append must be all-or-nothing and idempotent. The operations are `append`, `blobs`, `checkpoints`, `latestFacts`, `commitStubs` and `facts`.

## Done when

- [ ] `FactLogContract` tests each statement of "The suite proves" that concerns these operations, and SQLite passes them.
- [ ] An append of one batch twice leaves the Facts of one append (invariant 1).
- [ ] A store that fails in the middle of a batch holds nothing of the batch (invariant 2).
- [ ] An append of a run that is no longer active throws and changes nothing.
- [ ] The append of 200,000 Facts stays below 512 MB of heap.

## Not included

- The operations of a Rebuild (STO-3)
- A migration of the Fact format, which may change until v1.0 (constraint C13)

## Start here

- `ports.md`, row `FactLog`
- `infrastructure/sql/README.md`: chunks of at most 1,000 rows

---

To enter. Parent: "SQLite store". Label: `feature`. Milestone: `v1.0`. Blocked by: STO-1, RUN-1.

---

# STO-3: Write the projections of a Rebuild in chunks

A Rebuild writes the Current states, the Links and the Mentions in chunks, so that a large Project fits in memory. A reader must keep reading while a chunk is written. The operations are `touchedEntities`, `unresolvedLinks` and `writeChunk` of `FactLog`.

## Done when

- [ ] `FactLogContract` tests each statement of "The suite proves" that concerns these operations, and SQLite passes them.
- [ ] The pages of `touchedEntities` hold each touched key once, also when a chunk is written between two pages.
- [ ] A chunk replaces the stored projections of its entities, and only the last chunk moves the Rebuild marker.
- [ ] A chunk of a run that is no longer active throws and leaves the Rebuild marker unchanged.
- [ ] A reader reads while a chunk is written.

## Not included

- The projections of `vcs` (STO-6)

## Start here

- Invariants 2, 13 and 20

---

To enter. Parent: "SQLite store". Label: `feature`. Milestone: `v1.0`. Blocked by: STO-2.

---

# STO-4: Read the Current states, the Links and the Mentions

The Legacy mount reads the projections through `CurrentStateReader`, `LinkReader` and `MentionReader`. A page of the frontend holds up to 1,000 entities, so a read must not cost one SQL statement for each key.

## Done when

- [ ] The three suites test each statement of the row "read ports" that concerns their port, and SQLite passes them.
- [ ] A read of a batch of keys runs a number of SQL statements that does not grow with the number of keys.
- [ ] A Link is found from both of its ends.
- [ ] The list of STO-5 applies the Link filter (rule 3 of `ports.md`, section "Lists").

## Not included

- The lists (STO-5) and the Facts of an entity (STO-8)

---

To enter. Parent: "SQLite store". Label: `feature`. Milestone: `v1.0`. Blocked by: STO-3, STO-5.

---

# STO-5: List the keys of entities page by page

The Legacy mount reads every key of a kind of entity page by page, and then loads the Current states. A page must never repeat or skip a key. `EntityListReader` reads the Facts and no projection, so this issue needs no Rebuild.

## Done when

- [ ] `EntityListReaderContract` tests each of the rules 1, 2, 4 and 5 of `ports.md`, section "Lists", and SQLite passes them.
- [ ] A list returns every matching key once, in the order of rule 4, also for two keys with one earliest point in time.
- [ ] The time range holds the Facts at T1 and not the Facts at T2.

## Not included

- The Link filter of a list (rule 3), which reads the stored Links (STO-4)
- A list in the order of a Canonical attribute (DEC-6)
- The maximum page size, which stays "Undecided:" until v2.0

---

To enter. Parent: "SQLite store". Label: `feature`. Milestone: `v1.0`. Blocked by: STO-2. The old STO-5 also read the Facts of an entity; that part is now STO-8.

---

# STO-6: Store and read the projections of the domain area vcs

The Legacy mount reads the diff hunks, the line statistics, the Ownership, the Reachable Commits and the Files at the head of a Branch. VCS-20 adds the read port and the types of DEC-6. This issue stores and reads the projections in SQLite.

## Done when

- [ ] The store replaces the `vcs` projections of each entity of a `ProjectionChunk`.
- [ ] The suite of the read port of DEC-6 tests each statement of its row in `ports.md`, and SQLite passes them.
- [ ] For a Commit that does not change a File, the store answers the Ownership of the latest File change at or before the Commit.

## Not included

- The interface and the types (VCS-20)
- Computing the projections (VCS-7, VCS-8, VCS-9, VCS-16)

## Start here

- `vcs.md`, point 8, with its example

---

To enter. Parent: "SQLite store". Label: `feature`. Milestone: `v1.0`. Blocked by: STO-3, VCS-20.

---

# STO-7: Store the Source ids, the URLs and the configuration fingerprint

At its start, `app` rebuilds a Project whose configuration fingerprint changed, and warns when a Source id or a URL changed. DEC-9 decides which ports hold the three values. This issue stores them in SQLite. For the store, the fingerprint is a text without parts.

## Done when

- [ ] The store returns the Source ids and the URLs of the latest begun run of a Project.
- [ ] The store returns the fingerprint that the last chunk of the latest completed Rebuild wrote.
- [ ] Before the first completed Rebuild, the store returns no fingerprint.
- [ ] A failed Rebuild leaves the fingerprint unchanged.

## Not included

- Computing the fingerprint, the warnings and the start of a Rebuild (APP-5)

## Start here

- `project.md`, section "The key of a Source"
- `indexing.md`, section "Rebuild", rows 6 and 7

---

To enter. Parent: "SQLite store". Label: `task`. Milestone: `v1.0`. Blocked by: STO-3, DEC-9.

---

# STO-8: Read the Facts of an entity

A consumer of the read ports can read the history of an entity: every Fact in time order, with every Provider attribute. `EntityFactReader` reads the Facts and no projection, so this issue needs no Rebuild.

## Done when

- [ ] `EntityFactReaderContract` tests each statement of the row "read ports" that concerns the port, and SQLite passes them.
- [ ] `EntityFactReader` returns every Fact of an entity in ascending order of time.
- [ ] The answer holds the Facts of Provider attributes without an Attribute mapping (invariant 15).

## Start here

- ADR 0002, amendment "reading Facts"

---

To enter. Parent: "SQLite store". Label: `feature`. Milestone: `v1.0`. Blocked by: STO-2. New issue: split from the old STO-5, which had two results. STO-8 blocks no issue.
