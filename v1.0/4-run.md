Drafts of the epic "Indexing Run and Rebuild in core" and its issues, rewritten on 2026-12-02, changed on 2026-12-07 after pull request #13 (issue #7), changed on 2026-12-10 for RUN-11 (issue #8) and changed on 2026-12-14 for the progress on GitHub and the key RUN-17. Format: [`index.md`](index), section "How to enter the issues".

---

# [Epic] Indexing Run and Rebuild in core

`core` implements the inbound ports `StartIndexingRun`, `CancelIndexingRun`, `RebuildProjections` and `TestSource` over the ports of the skeleton. An issue that computes a value is separate from the issue that joins the value to a run. Then several contributors can work in `core` at once.

## Done when

- [ ] Each scenario row of `recording.md`, and of `indexing.md`, section "Rebuild", that v1.0 includes has a unit test in `core`.
- [ ] The invariants 1 to 4, 6 to 13, 15, 19 and 20 each have the test that their row names.
- [ ] PIT reaches `pitest.mutation.threshold` for `core`.

---

Entered as #5. Sub-issues: RUN-1 to RUN-17. The epic blocks no issue. Changed on 2026-12-07: the first RUN-17 ("End an Indexing Run safely after a failure") is dropped. Pull request #13 builds its criteria in RUN-4, and `BatchTest` proves invariant 7 since the first commit. A new issue is added as RUN-18. Changed on 2026-12-14: the new issue takes the free key RUN-17.

---

# RUN-1: Compute the value digest and the Fact identity

Every store must derive one Fact identity for one Fact, so `core` computes the value digest and the Fact identity. The skeleton holds `ValueDigest` and `FactIdentity` without code. v1.0 freezes the encoding (constraint C13), so a change of the encoding must fail the build.

## Done when

- [ ] `core` computes the SHA-256 digest of each of the six value types with the encoding of DEC-3.
- [ ] A test of each value type checks a fixed digest.
- [ ] The value `""` and ∅ give two digests, and the numbers 5 and 5.0 give one digest.
- [ ] `core` computes the Fact identity from the fields 1 to 3 and 5 to 7 of a Fact and the value digest.
- [ ] The Fact identity follows the rows 1 to 8 of `recording.md`, section "Fact identity".

## Not included

- Storing a Fact (STO-2)
- The order of two Facts with one point in time (RUN-12)

## Start here

- ADR 0002, amendment "concept review"
- `ValueDigest` and `FactIdentity` in `core`

---

Entered as #6. Blocked by: DEC-3. Closed on 2026-12-09: pull request #14 is merged.

---

# RUN-2: Compute the Current state from the Facts with the Attribute mappings

Every query reads the Current state: the latest value of each attribute of an entity. The computation takes the attributes and the Attribute mappings as parameters, so it needs neither LEG-2 nor LEG-3.

## Done when

- [ ] The value of an attribute at T is the value of the latest Fact at or before T.
- [ ] Before the first Fact of an attribute, the value is unknown.
- [ ] A member with the value ∅ is not in the Current state.
- [ ] A Provider attribute without an Attribute mapping is in no Current state.
- [ ] Before the code, `recording.md` names the entities that the Current state reads. Proposal: the Facts of its own entity.

## Not included

- Two Facts with one point in time, and two Sources that state an attribute differently (RUN-12)
- Status category, Truncated history and Baseline facts
- Attribute mappings of the Operator

## Start here

- `recording.md`, sections "Current state" and "Attributes: open capture, closed interpretation"

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `task`. Milestone: `v1.0`. Blocked by: none.

---

# RUN-3: Derive Observed facts and "present, no"

A run appends no Fact that says nothing new, and records that an item is gone from the Source. Two functions decide both. RUN-13 calls them in the run.

## Done when

- [ ] The function keeps every Reported fact.
- [ ] The function keeps an Observed fact only when its value differs from the latest Fact of its Source, entity and attribute.
- [ ] The function gives `present, no` for each stored ITS item and CI item that the run did not read.
- [ ] The function gives `present, yes` only for an item whose latest `present` Fact is `no`.
- [ ] The function gives no `present, no` for a Commit.

## Not included

- A deletion that a Provider reports with its own time
- An item that the run skipped (RUN-9)

## Start here

- `recording.md`, sections "Reported fact or Observed fact" and "A cleared attribute and an item that the Source no longer holds"
- Invariants 9 and 11

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `task`. Milestone: `v1.0`. Blocked by: LEG-2.

---

# RUN-4: Run an Indexing Run from its begin to its end

`core` has the ports of an Indexing Run, but no code connects them. Add the use case that reads the Sources, stores the batches and ends the run safely after a failure. The first end-to-end slice needs it.

## Done when

- [ ] `StartIndexingRun` returns after the begin, and the run continues on the `Executor`.
- [ ] The run starts the Sources in the order VCS, ITS, CI, and within a Source kind by Source id. The Sources then read in parallel.
- [ ] The run reads the Index window that the begin answers: the requested Index window, or else the stored Index window of the Project.
- [ ] The run stores each batch and then updates the run snapshot.
- [ ] A Walk that stops halfway does not change the Checkpoint of its Ref.
- [ ] A run that examines no item records a warning.
- [ ] Until RUN-5, every Call outcome ends the run as Failed with a warning, and each other Source stops at its next batch.
- [ ] After an exception, the run ends as Failed with the reason, and `core` throws the exception again. When the finish also fails, `core` throws the first exception.
- [ ] `core` closes each sequence of batches, also after a failure.
- [ ] `core` renews the Run lease 30 s after the last renewal, and stops without a finish when the lease is lost.
- [ ] Tests on real threads prove the parallel reads, one update of the run snapshot at a time, and the stop of every Source.

## Not included

- The reactions to Throttled and Unavailable (RUN-5)
- Cancellation (RUN-6)
- Observed facts and `present, no`. Until then, the run stores each Fact that a Source returns.
- The Rebuild
- Incremental runs (RUN-10). The run reads every Source in full within its Index window, in both Run modes.
- The state failed of a Source kind in the run snapshot (RUN-17)

## Start here

- `indexing-run.md`, the sequence diagram
- `StartIndexingRun` in `core`
- ADR 0007, amendment of 2026-11-30

---

Entered as #7. Replace the body of #7 with the text above. Changed on 2026-12-07: by decision of the Product Owner, pull request #13 also builds the failure path and the Run lease, which the old RUN-4 left to the first RUN-17. Closed on 2026-12-09: pull request #13 is merged.

---

# RUN-5: Handle the Call outcomes

A Provider can throttle a run, reject the token or be unavailable. Until this issue, every Call outcome ends the run as Failed (`indexing.md`, decision of 2026-12-07), so a rate limit ends a long run that could wait. DEC-8 decides how `core` reacts to each Call outcome.

## Done when

- [ ] `core` reacts to each Call outcome as the table of DEC-8 in `indexing.md` says.
- [ ] A wait renews the Run lease.
- [ ] A wait ends at once when a Cancellation is recorded.

## Not included

- The HTTP mechanics (ITS-1)

## Start here

- ADR 0007, row 2

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-6, DEC-8. Changed on 2026-12-07: the first RUN-17 is dropped, because RUN-4 builds the failure path and the Run lease. `indexing.md` holds the decision of DEC-8 since 2026-12-02. First comment:

> `GET https://api.github.com/repos/octocat/Hello-World` with an invalid token answers HTTP 401 (2026-11-30T16:38Z).

---

# RUN-6: Cancel an Indexing Run

An Indexing Run can take hours. An Operator needs a safe way to stop it.

## Done when

- [ ] A request to cancel an active run returns `Cancelling`. Without an active run, it returns `NotActive`.
- [ ] The run stops after the current batch and ends as Cancelled.
- [ ] The stored Facts stay.
- [ ] If the run stops during a Walk, the Checkpoint of the Ref does not change.

## Not included

- Cancellation before or during a Rebuild (RUN-14)
- Ctrl+C in the CLI (APP-3)
- A separate command that cancels a run

## Start here

- `CancelIndexingRun` in `core`
- ADR 0002, amendment "Blob content and Cancellation"

---

Entered as #19 on 2026-12-14. Blocked by: RUN-4. #19 is not yet a sub-issue of #5.

---

# RUN-7: Rebuild the projections on their own

After an upgrade or a change of the Attribute mappings, the projections change without a new Indexing Run. RUN-14 reuses this code at the end of a run. This issue rebuilds only the Current states.

## Done when

- [ ] Before the code, ADR 0007 states whether `RebuildProjections` returns after its begin. Proposal: yes, as `StartIndexingRun` does.
- [ ] `core` rebuilds every entity, or the entities after the Rebuild marker, in chunks, and the last chunk sets the Rebuild marker.
- [ ] A Rebuild of the touched entities gives the projections of a Rebuild of every entity.
- [ ] A failed Rebuild leaves the Rebuild marker unchanged, and the next Rebuild covers the Facts of both runs.
- [ ] The run snapshot shows the state and the numbers of recomputed and of all entities.

## Not included

- The start of a Rebuild by `app` (APP-5)
- The size of a chunk: a constant until VCS-13 measures it

## Start here

- `indexing.md`, section "Rebuild"
- ADR 0002, amendment "projections after the run"

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-2. First comment:

> The reviewer of the pull request decides the proposal about ADR 0007, so no DEC issue exists for it.

---

# RUN-8: Compute the Links and the Mentions

The 23 queries follow Links, such as the Commits of an Issue. RUN-15 calls this function in the Rebuild.

## Done when

- [ ] Before the code, `links.md` names the entities that a Link and a Mention read.
- [ ] `core` finds the Mentions with the `MentionFinder` of each ITS Source, and derives a Link `mentions` with its keyword.
- [ ] A GitHub target "number n of the ITS Source S" resolves to the Issue or the Change Request that the lookup holds, or stays unresolved.
- [ ] A reported Link keeps its Canonical link type, and a Link to a target outside the Project is an External reference.
- [ ] `core` derives the Link "changed in" from each File change and the Link "renamed to" from each rename.

## Not included

- A Project with two GitHub or GitLab ITS Sources, which `links.md` marks "Undecided:"
- The syntax of a Mention (ITS-12)

## Start here

- `links.md`
- `vcs.md`, points 2 and 3

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-2. First comment:

> Proposal for `links.md`: a Link reads the Facts of its source entity and the key of its target. A Mention reads the text Facts of its entity.

---

# RUN-9: Count skipped items and compare the totals of the Provider

A run must never report success while the store lacks an item and nothing says so (goal G4).

## Done when

- [ ] The Run summary names the skipped items of each Source, with the reason and the number for each reason.
- [ ] The count check follows each row that DEC-17 adds to `indexing.md`, and a difference is a warning.
- [ ] The Run summary names the token user of each Source, and says that the counts cover only what the token user may see.
- [ ] A run with a difference ends as Completed with a warning, never as a plain success.
- [ ] A full run appends no `present, no` for an item that the run skipped.

## Not included

- Reading the totals, the skipped items and the token user: git (VCS-19), GitHub (ITS-15), GitLab (ITS-17)
- Printing them (APP-10)

## Start here

- `vision.md`, goal G4 and the changes U8 and U18

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-13, RUN-16.

---

# RUN-10: Run incrementally from the Checkpoints

A full run of a large GitHub repository takes hours. An incremental run reads only what changed since the Checkpoints. Until this issue, `core` reads every Source in full in both Run modes (issue #7). This issue exists only when DEC-2 keeps incremental runs in v1.0.

## Done when

- [ ] An incremental run walks each Ref from its Checkpoint, and reads each ITS and CI Source from its Checkpoint minus the overlap of DEC-2.
- [ ] A Source that is not Indexed resumes from its Checkpoints in both Run modes, or starts from the beginning without one.
- [ ] A Ref that a force-push moved gets a new Ref Fact, and the Walk starts at the new head.
- [ ] An incremental run appends no `present, no`.
- [ ] `index` has the flag of DEC-2 that selects the Run mode.
- [ ] A Cancellation stops a run that walks Refs without a new Commit before the Walk of the next Ref.
- [ ] A run that walks Refs without a new Commit for more than 2 min keeps its Run lease.

`core` learns of a Cancellation and renews the Run lease only in an update of the run snapshot, and sends no update after it appends the Checkpoint of a Ref (`StartIndexingRunUseCase.walk`, found in the review of #19). In an incremental run, the Walk of a Ref without a new Commit returns no batch, so many Refs can follow each other without an update.

Undecided: whether `core` sends an update after each append of a Checkpoint, which adds one store call for each Ref, or only once a set time has passed since the last update.

## Not included

- The Index window
- Storing a Fact once when the overlap reads it twice (STO-2, invariant 1)

## Start here

- ADR 0002, amendment "overlap of incremental runs"
- `CONTEXT.md`, entries "Run mode" and "Source state"

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: APP-3, RUN-13, DEC-2.

---

# RUN-11: Test the connection of a Source

An Operator wants to know whether a Source is reachable before an Indexing Run that takes hours starts. `core` has the inbound port `TestSource`, but no use case implements it.

## Done when

- [ ] `TestSource` calls the connection test of the Source port of the Source kind: `VcsSource`, `ItsSource` or `CiSource`. `TestSource` calls no other Source port.
- [ ] When the Provider of the Source answers the connection test, `TestSource` returns `Reachable`.
- [ ] When the Source port returns a Call outcome, `TestSource` returns `Failed` with the Call outcome unchanged: Throttled with the same point in time, Unauthorized or Unavailable. `TestSource` calls the Source port once. It does not wait when the Provider throttles it and does not retry an Unavailable Provider. The reactions in `indexing.md`, section "Reaction to a Call outcome", end or continue an Indexing Run, and `TestSource` starts none.
- [ ] `TestSource` claims no Project and records nothing: no Fact, no Checkpoint, no run snapshot and no Run lease.
- [ ] When `ProjectCatalog` holds no Project with the Project id of the `SourceRef`, or that Project holds no Source with the Source id of the `SourceRef`, `TestSource` throws nothing, calls no Source port and returns `UnknownSource` with the `SourceRef`. A Source id that only another Project holds is unknown.
- [ ] An exception that the Source port throws reaches the caller of `TestSource` unchanged (ADR 0007, row 3).
- [ ] `use-cases.md`, row "Test a Source's connection", records the decision on `UnknownSource`: an expected outcome of ADR 0007, row 1, because the Operator types the ids. The row also states that `TestSource` calls the Source port once.

## Not included

- The command `source test` and the exit code of each result of `TestSource` (APP-6)
- The `testConnection` of the git, GitHub ITS and GitLab ITS indexers (VCS-2, ITS-2, ITS-7)

## Start here

- `use-cases.md`, row "Test a Source's connection"
- ADR 0007, rows 1 and 2
- `RunStart.UnknownProject` in `StartIndexingRunUseCase`: the same case for `StartIndexingRun` (issue #7)

---

Entered as #8. Blocked by: none. Changed on 2026-12-10: a `SourceRef` that `ProjectCatalog` does not hold is the outcome `UnknownSource` and no exception, as `UnknownProject` of `StartIndexingRun` since issue #7. The criteria name both ids of the `SourceRef`, and `TestSource` neither waits nor retries. Pull request #15 is merged on 2026-12-14; #8 is still open.

---

# RUN-12: Pick the value when two Facts compete

RUN-2 computes the Current state and leaves two cases out. Two Facts about one attribute can have one point in time, and two Sources can state an attribute differently. DEC-15 decides which value wins, so that each Rebuild computes the same Current state.

## Done when

- [ ] For two Facts about one attribute with one point in time, the Current state follows the order of DEC-15.
- [ ] For two Sources that state an attribute differently, the Current state holds the value of DEC-15.
- [ ] A Rebuild of the touched entities and a Rebuild of every entity give the same value in both cases.

## Start here

- `recording.md`, section "Current state"

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `task`. Milestone: `v1.0`. Blocked by: RUN-2, DEC-15.

---

# RUN-13: Append Observed facts and "present, no" in an Indexing Run

Until this issue, a run appends each Fact that a Source returns, so a second run over unchanged data appends every Fact again. This issue calls the functions of RUN-3 in the run of RUN-4.

## Done when

- [ ] The run reads the latest Facts of the attributes of a batch, and appends only the Facts that RUN-3 keeps.
- [ ] A second run over unchanged data appends no Fact, also for a Ref.
- [ ] A full run that ends as Completed appends the `present, no` Facts of RUN-3.
- [ ] A full run that ends as Cancelled, Failed or Interrupted appends no `present, no`.

## Not included

- An item that the run skipped (RUN-9)

## Start here

- `FactLog.latestFacts` in `core`
- `recording.md`, section "A cleared attribute and an item that the Source no longer holds"

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-3, RUN-6. Changed on 2026-12-07: the first RUN-17 is dropped, because RUN-4 builds the end of a failed run.

---

# RUN-14: Rebuild at the end of an Indexing Run

The queries read the projections, so each run ends with a Rebuild of the entities that it touched. This issue joins the Rebuild of RUN-7 to the run of RUN-4 and to the Cancellation of RUN-6.

## Done when

- [ ] Each Indexing Run that has read its Source kinds ends with a Rebuild of the touched entities.
- [ ] A cancelled run skips its Rebuild, or stops the Rebuild after the current chunk.
- [ ] A cancelled Rebuild leaves the Rebuild marker unchanged.
- [ ] `core` renews the Run lease without a gap from the reading to the end of the Rebuild.

## Start here

- `indexing.md`, section "Rebuild", rows 1 to 3

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-6, RUN-7. Changed on 2026-12-07: the first RUN-17 is dropped, because RUN-4 builds the renewal of the Run lease.

---

# RUN-15: Rebuild the Links and the Mentions

A Link can point to an entity that a later run of another Source kind appends. The Rebuild writes the Links and the Mentions, and resolves a Link once its target exists. This issue joins RUN-8 to the Rebuild of RUN-7.

## Done when

- [ ] The Rebuild writes the Links and the Mentions of each entity of a chunk.
- [ ] `core` keeps an unresolved Link with its target key, and resolves the Link in the Rebuild of the run that appends the target.
- [ ] The Link resolves in both orders of the Source kinds.
- [ ] An External reference resolves to the entity once a Source of the Project holds the target.
- [ ] A Rebuild of the touched entities gives the Links of a Rebuild of every entity.

## Start here

- `links.md`
- `indexing.md`, section "Rebuild", rule 2

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-7, RUN-8.

---

# RUN-16: Add the skipped items, the totals and the token user to the types of core

`core`, the git indexer and the CLI all use the new types of DEC-17. When the types come first, RUN-9, VCS-19 and APP-10 do not depend on each other. This issue adds the types without a behaviour.

## Done when

- [ ] `core` holds each type and each field that DEC-17 names.
- [ ] Each new type rejects a value that breaks its invariants.
- [ ] Every caller compiles, and a new field holds the empty value where no code fills the field yet.
- [ ] The diagrams of `docs/architecture/` show the new types.

## Not included

- Filling the fields (VCS-19, ITS-15, ITS-17)
- Counting (RUN-9) and printing (APP-10)

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `task`. Milestone: `v1.0`. Blocked by: DEC-17.

---

# RUN-17: Show a failed Indexing Run in the state of each Source kind

When an Indexing Run ends as Failed, the last run snapshot still shows each Source kind that was reading as reading. A user who polls the run snapshot, for example through the progress bar of APP-4, cannot see from the Source kinds that the run has ended. The run snapshot has the state failed for a Source kind since the decision of 2026-11-30 (`use-cases.md`, row "Follow a run's progress"), but no doc says when `core` sets it.

Example: Project P holds the VCS Source `backend-git` and the ITS Source `web-issues`. `web-issues` answers Unauthorized while `backend-git` walks the Ref `main`. Today, the last run snapshot shows VCS reading and ITS reading. After this issue, the last run snapshot shows VCS failed and ITS failed.

## Done when

- [ ] `indexing.md`, section "Reading the Sources", rule 4, states which state each selected Source kind shows when the run ends as Failed. Proposal: before the finish, `core` sends one last update in which each Source kind that is reading shows failed. A Source kind that is done stays done, and a Source kind without a Source stays waiting.
- [ ] After a Call outcome that ends the run as Failed, the last run snapshot shows each Source kind as rule 4 states.
- [ ] After an exception of a port, the last run snapshot shows each Source kind as rule 4 states. When that last update throws as well, `core` still calls the finish and throws the first exception.

## Not included

- The state interrupted. After a lost Run lease, `core` sends no update, so only `RunRegistry` can set the state interrupted, at the later begin.
- The state cancelled (RUN-6)
- The state of the Rebuild of a failed run (RUN-14)

## Start here

- `use-cases.md`, row "Follow a run's progress"
- `indexing.md`, section "Reading the Sources", rule 4
- `StartIndexingRunUseCase`, the method `finish` of the class `Run`

---

To enter. Parent: "Indexing Run and Rebuild in core". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-4. New issue of 2026-12-07, from the review of pull request #13, first as RUN-18. Changed on 2026-12-14: the key is RUN-17, the key of the dropped issue.
