# Issues and epics of v1.0: Decisions that block v1.0

Drafts of the epic "Decisions that block v1.0" and its issues, rewritten on 2026-12-02. Format: [`index.md`](index), section "How to enter the issues". Every reference in this file is a one-liner, so the reader of an issue never has to look anything up in another file.

---

# [Epic] Decisions that block v1.0

Several v1.0 issues depend on a question that a doc marks "Undecided:", or on two docs that contradict each other. The Legacy mount is the module `driving/legacy`, which serves the frozen GraphQL schema of the old backend, so that `binocular-frontend-new` runs on the new backend unchanged. The Product Owner answers each question in the doc that owns the question. Each issue gives a recommendation of 2026-11-30, and its pull request writes no code.

## Done when

- [ ] Each decision is merged into `develop`.
- [ ] No doc that a v1.0 issue links holds an "Undecided:" that the issue depends on.

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: DEC-1 to DEC-17. The epic blocks no issue.

---

# DEC-1: Decide which parts of the vision v1.0 needs

The vision (`docs/project/vision.md`) and the release plan of v1.0 (`docs/project/roadmap.md`) are still proposals. MB, the Product Owner, has the last word on the vision. v1.0 rests on eleven constraints and nine goals. Does the Product Owner accept these statements for v1.0?

The constraints:

- C1: the contributors settle the domain model, the worked example, the invariants, the Fact identity scheme, the Ownership projection and the record of deleted items on paper before the first line of code.
- C2: v1.0 builds only the parts of the data model that the 23 GraphQL queries of `binocular-frontend-new` read, including the Ownership, and stores every Provider attribute of each read item.
- C3: two interfaces are frozen: the GraphQL schema of the old backend at `/graphQl`, and the Legacy export from v1.1.
- C4: v1.0 is done when the 23 parity tests pass, one Playwright test per visualization passes on the new backend, and goal G13 holds.
- C5: the Legacy mount serves without authentication and listens on a bind address that the Operator configures, `127.0.0.1` by default.
- C8: the Legacy mount reads only through the read ports of `core`, so the Operator can swap the store.
- C11: one Legacy mount serves every Project at `/p/P/graphQl` and the default Project at `/graphQl`, and serves only a Project with at most one Source per Source kind.
- C12: the frozen schema never shapes the data model; `core` computes the diff hunks and the Ownership as projections, and the Operator chooses the diff algorithm.
- C13: from v1.0 on, an upgrade keeps every stored Fact and may rebuild every projection.
- C16: each release has exactly one objective, named in one sentence in the release table of `roadmap.md`.
- C17: the Source decides which items exist; the Legacy mount serves only the items that the Source held when the latest completed run read it.

The goals:

- G1: the backend indexes the VCS, ITS and CI Sources of a Project at git, GitHub and GitLab into one data model.
- G2: the backend keeps the full history of every Source as append-only Facts.
- G3: `binocular-frontend-new` runs on the new backend unchanged, through the Legacy mount at `/graphQl`.
- G4: every item a Source holds during a run is stored or reported as skipped, and the Run summary compares the totals of the Provider with the stored plus skipped items.
- G5: every Fact records its Source, the Provider's own id of the item, and the run that recorded it.
- G6: the Operator chooses the store in the configuration; v1.0 ships SQLite.
- G7: the Operator configures the API base URL of each Provider instance.
- G8: one `docker compose up` starts a complete local installation with a reverse proxy on one origin.
- G13: on the benchmark of 2026-11, the VCS Indexing Run of the new backend takes at most one tenth of the duration of the old backend.

**Recommendation:** accept these statements only. G9 to G12 and G14 to G18 stay proposals:

- G9: the Legacy export, a file with the data of a Project for the static demo page, in v1.1.
- G10: one designed, read-only query contract that serves agents through the `mcp` mount, in v2.0.
- G11: Pseudonyms instead of identifying attributes by default on every mount and export, in v2.0 and v2.2.
- G12: the backend as the single source of truth for metrics, with extensions in Kotlin, in v2.0 and v3.0.
- G14: the IntelliJ plugin attaches to a running backend and stays thin, in v2.0 and v2.1.
- G15: the backend indexes a GitLab archive, in v1.2.
- G16: proposal: the backend indexes the code-quality analyses of a Project at Sonar as a fourth Source kind, release undecided.
- G17: proposal: the backend stores the test results of each Pipeline Run, release undecided.
- G18: proposal: one Project holds more than one ITS Source and the backend indexes Jira, release undecided.

**Reason:** v1.0 needs no statement about agents, Sonar, Jira or the IntelliJ plugin.

## Done when

- [ ] `vision.md` and `roadmap.md` mark each accepted statement with the date and the name of the person who decided.
- [ ] `vision.md` records the freeze date of the Kotlin attempt — constraint C15 says code of the Kotlin attempt moves in only behind a port of `core`, with its tests and the terms of `CONTEXT.md`, and after that date no new work starts in the Kotlin attempt — and the contributors know the date.
- [ ] Each change U3 to U19 of `vision.md` is applied or has a release. The changes are:
  - U3: the Legacy mount and the Legacy export also get a Pseudonymization switch, on by default, in v2.2.
  - U4: the Legacy mount serves the frozen schema next to the designed query contract, which serves the `mcp` mount from v2.0.
  - U5: the Legacy mount is the one unauthenticated exception to ADR 0004 (OAuth 2.1 and JWTs for the query surface); OAuth arrives in v2.0.
  - U6: the portable database file becomes the deferred decision "Portable database file" of `roadmap.md`.
  - U7: a Fact also records the Provider's own id of the item and the run that recorded it (goal G5).
  - U8: the Run summary counts the skipped items and compares the totals of the Providers (goal G4).
  - U9: `README.md` cites the section "Why a new backend" of `vision.md`.
  - U10: the quality goals with numbers become a benchmark plan; goal G13 is the first number.
  - U11: the pitch questions are settled: SQLite in v1.0, the Legacy mount serves the old schema, the Legacy mount comes before the `mcp` mount.
  - U12: each milestone name M1 to M5 becomes the release or the step that the table "Milestones of 2026-11-12" of `roadmap.md` names.
  - U13: `modules.md` and the poms gain the module `driving/legacy`, and the archive adapter of goal G15 lives inside `indexer/gitlab`.
  - U14: the Ownership is a third projection in `core` besides the Current state and the Links.
  - U15: for ITS and CI, Facts refer to Accounts by a Link; for git, a Commit holds the author as written and `core` derives the git Account.
  - U16: `engineering-practices.md` gains the rule for student theses of constraint C10.
  - U17: the test fixture repositories also include the archived GitHub repository, the GitLab project without activity, and the benchmark repository of goal G13.
  - U18: the Run summary names the token user of each Source and states that the counts cover only the items that the token user may see.
  - U19: a Link may also be derived from an identifier that two items of two ITS Sources share (goal G18).
- [ ] Only `docs/research/` and the table "Milestones of 2026-11-12" of `roadmap.md` use the milestones M1 to M5, the superseded milestone names of 2026-11-12: M1 `cli index` with jgit into SQLite, M2 incremental runs with the Index window, M3 GitHub and GitLab for ITS and CI, M4 the `web` mount, M5 ArangoDB parity and the static demo.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R1, the parity harness that indexes one test repository with both backends and compares the 23 queries. Blocked by: none.

---

# DEC-2: Decide whether v1.0 has incremental runs

A full GitHub run of thousands of items takes hours at the rate limit of 5,000 requests per hour. A Checkpoint is the per-Source position where an incremental run resumes: a Ref position for git, a point in time for ITS and CI. Constraint C2 (v1.0 builds only what the 23 queries of `binocular-frontend-new` read) puts incremental runs into v1.0, but constraint C17 (every v1.0 run is a full run) and `roadmap.md` do not. Does v1.0 have incremental runs?

The Index window is the date range a Project's indexed data covers, changed only by a Reset, the twice-confirmed deletion of all indexed data of a Project (ADR 0005, "Index window per Project, changed only by an explicit, twice-confirmed Reset"). A Baseline fact is an Observed fact that starts the history of an entity whose Truncated history begins before the Index window.

**Recommendation:** yes, without the Index window, the Reset and Truncated history. An incremental run reads the last 10 min again for ITS and GitLab CI. For GitHub CI, the run reads again each run that is not completed or not older than 30 days.

**Reason:** decision 5a of the concept review of 2026-11-23 (`docs/review/2026-11-23-concept-review.md`) is the latest decision: incremental runs ship in v1.0, VCS from the Ref Checkpoint, ITS and CI from a time Checkpoint with the Provider's `updated_since` filter and an overlap window; the Index window and the Reset stay after v1.0.

## Done when

- [ ] `vision.md`, `roadmap.md`, `docs/architecture/ports.md` (the port catalogue) and ADR 0002 ("Append-only Facts, with Current state and Links projected in `core`") state one rule about incremental runs.
- [ ] `ports.md` names the release of each Checkpoint, Index window, Baseline fact and Reset case.
- [ ] ADR 0002 names the length of the overlap that an incremental run reads again before its Checkpoint (its amendment "overlap of incremental runs" holds the open question).
- [ ] ADR 0005 and `docs/architecture/indexing-run.md` name the release of the Index window.
- [ ] `driving/cli/README.md` names the flag of `index` that selects the Run mode, which is full (re-read the whole window) or incremental (read only what changed since the Checkpoint).

## Start here

- `docs/research/provider-update-detection.md`, section 1.5 (what the CI APIs of GitHub and GitLab offer for incremental reads) and section 2 (what that means for Checkpoints).

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none. Replaces "Issue D" in the text of issue 17 ("Make develop and main PR-only") of `uberroot4/binocular-backend-new`.

---

# DEC-3: Decide how to encode a value for its digest

`core` computes a SHA-256 digest of each value, because ADR 0002 ("Append-only Facts, with Current state and Links projected in `core`"), amendment "value digest", puts the digest of the value into the Fact identity instead of the value. The Fact identity decides whether two appends are one Fact, so v1.0 freezes the encoding. Which bytes do we hash for each of the six value types — text, number, point in time, yes/no, reference and ∅, the empty value?

**Recommendation:** one type byte, then the value.

| Type | Bytes after the type byte |
|---|---|
| Text | UTF-8 bytes, not normalised |
| Number | Plain decimal text without trailing zeros |
| Point in time | Milliseconds since 1970 (UTC), as decimal text |
| `yes` or `no` | One byte |
| Reference (a key pointing at another entity) | Name of the `EntityKind`, then the parts of the key, the same encoding as for the iid in ADR 0008 ("Entity classes and the iid"), decision 4 |
| ∅ (the empty value, "this attribute holds nothing") | Nothing |

**Reason:** the numbers 5 and 5.0 get one digest, and empty text and ∅ get two.

## Done when

- [ ] `docs/architecture/domains/recording.md` (the rules for what a Fact records) contains the agreed table.
- [ ] ADR 0002 no longer marks the encoding "Undecided:" (amendment "value digest").

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none. The slice VCS-10 ("Answer three queries from an indexed git repository", the first end-to-end slice of the new backend) needs this decision.

---

# DEC-4: Decide the rules for the special cases of git

`core` records the File changes (a Commit's change of one file, from an old Blob to a new Blob) and the Blobs (the stored content of one file version, keyed by its hash) of each Commit. For merge Commits, squash commits (one Commit that replaces a whole branch of Commits, without a git link to them) and binary files, no doc says what `core` records. Without a rule, two File changes of one merge Commit can get one key. Which rule applies to each case?

**Recommendation:**

| Case | Rule |
|---|---|
| Merge Commit | File changes only against the first parent, as the old backend does |
| Squash commit | No detection in v1.0. The first use case that needs the detection starts the work. |
| Binary Blob | `core` stores the bytes as git holds them. `core` computes no diff hunks and no Ownership (the projection that names, for each range of lines, the Commit that last changed the range) when the first 8,000 bytes hold a NUL byte, as git does. |
| Git LFS file (a large file that Git LFS keeps outside the repository) | `core` stores the pointer text. |
| Size of a Blob | No limit before the benchmark of step R2, the git step that indexes a repository with gix into SQLite and measures goal G13 |

**Reason:** the rules keep the answers of the old backend. The Files at the head of a Branch then follow from the File changes along the first parents.

## Done when

- [ ] `docs/architecture/domains/vcs.md` and `docs/architecture/domain-model.md` state the rules, with one table row for each case.
- [ ] `roadmap.md` no longer lists "Squash commits" as a decision that blocks step R2, the git step.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none. First comment:

> Not part of this question: whether the content of a Blob is an Identifying attribute (an attribute that identifies a person, which the Pseudonymization layer of ADR 0006 would then hide). `docs/architecture/domains/vcs.md` keeps that question until v2.0.
>
> The old backend compares a merge Commit with `parent[0]`: `GitIndexer.js` and `Commit.ts` at commit `33b4fa97d`.

---

# DEC-5: Decide the default diff algorithm

The Ownership — the projection that names, for each range of lines of a file, the Commit that last changed the range — comes from the diff hunks, and the diff algorithm changes the hunks. The parity tests compare the Ownership with the old backend, and the old backend lets git use Myers. Constraint C12 already says the Operator chooses between `histogram` (the current default in the docs) and `myers`, and decision 8b of the concept review of 2026-11-23 left the default and the parity strictness undecided. Which diff algorithm does the new backend use by default?

**Recommendation:** `myers`. The parity tests also run with `myers`. An accepted difference of the Ownership stays only for renames and merges. `core` carries the Ownership forward through the diff hunks of each Commit, and the blame of gix — which reads the repository instead of the stored hunks — is an option only when goal G13 (the VCS Indexing Run takes at most one tenth of the duration of the old backend on the benchmark) is missed.

**Reason:** with `myers`, the Legacy mount shows the Ownership that `git blame` shows.

## Done when

- [ ] `docs/architecture/domains/vcs.md`, `CONTEXT.md` (the entries Ownership and Parity test), `vision.md` (constraint C4, the three done conditions of v1.0, and constraint C12, the diff and Ownership projections) and `docs/architecture/ports.md` (the port catalogue) state one default and one parity rule.
- [ ] Constraint C12 states that `core` carries the Ownership forward through the diff hunks of each Commit.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none. First comment:

> At commit `33b4fa97d`, the old backend runs `git diff --unified=0 <parent> <commit> -- <file>` (`models/models/Commit.ts`) and `git blame -p <commit> -- "<file>"` (`core/provider/git.js`), both without an algorithm option. git then uses Myers, unless the git configuration of the user sets `diff.algorithm`.

---

# DEC-6: Decide how the Legacy mount reads the git projections

The Legacy mount — the module `driving/legacy`, which serves the frozen GraphQL schema of the old backend — reads only through the read ports of `core` (constraint C8), today the `CurrentStateReader`, the read sides of `FactLog` and `LinkReader` in `docs/architecture/ports.md`. 11 of the 23 GraphQL queries that `binocular-frontend-new` sends need git data that no read port returns. Which read port returns the data?

| Data | Fields of the queries |
|---|---|
| Ownership of a File change (the projection that names, for each range of lines, the Commit that last changed the range) | `ownership { user hunks { originalCommit lines } }` |
| Diff hunks and line counts of a File change | `hunks`, `stats { additions deletions }`, `lineCount`, `maxLength` |
| Reachable Commits (the Commits a Ref can walk to from its position) | every `commits` query |
| Files at the head of a Branch | `branch(branchName) { files }` |
| Order and filter by the author date, with a total | `commits(since, until, sort, page, perPage)`, `count` |

**Recommendation:** one read port `VcsProjectionReader` in the domain area `vcs` of `core`, which reads a batch of keys. `driving/legacy` reads the keys page by page, loads the Current states (the one value that the Facts state now for each attribute of an entity) and sorts by the author date itself.

**Reason:** a list by a Canonical attribute (a unified attribute of the data model, as opposed to a Provider attribute) waits until a measurement shows a problem (non-goal N14: the backend has no time bound and no space bound without a measured benchmark).

## Done when

- [ ] `docs/architecture/ports.md` (the port catalogue) has a row and a suite for each new read port, and its diagram shows the port.
- [ ] `docs/architecture/domains/vcs.md` names the type of each projection of the table that `core` does not hold yet.
- [ ] `driving/legacy/CONTEXT.md` names the port and the operation for each row of the table.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none. First comment:

> Why no port answers each row:
>
> | Data | Gap |
> |---|---|
> | Ownership | No read port; the ProjectionChunk (the batch of projections that a Rebuild writes, whose last chunk carries the Rebuild marker) has no Ownership yet. |
> | Diff hunks, `additions`, `deletions` | No read port; the ProjectionChunk has no diff hunks yet. |
> | `lineCount`, `maxLength`: line count of the new Blob of each File change | Only `FactLog` returns a Blob, and ADR 0002 ("Append-only Facts, with Current state and Links projected in `core`") records that no read port serves Blobs. |
> | Reachable Commits (constraint C17, the Source decides which items exist) | No read port. |
> | Files at the head of a Branch | No projection. |
> | Order by the author date, with a total | A list filters by the points in time of Facts, which is the committer date (`docs/architecture/domains/vcs.md`, point 6), pages by cursor, and has no total. |
>
> The proposed port answers by key: for File changes the diff hunks, the additions, the deletions, the line count and the Ownership; for Commits whether the Commit is a Reachable Commit; for Refs the Files at the head.

---

# DEC-7: Decide the parity rules for answers that cannot be identical

Constraint C4 (the three done conditions of v1.0) requires identical answers for every field of the 23 GraphQL queries that `binocular-frontend-new` sends, except the Ownership and items that the Source no longer holds (constraint C17: the Source decides which items exist). The code of the old backend makes identical answers impossible for 14 fields, for example for every generated `id`. Which rule applies to each of these fields?

**Recommendation:** accept the rule of each row of the table in the first comment. Each accepted difference becomes a row of the section "Deviations from the Legacy backend" of its domain area doc in `docs/architecture/domains/`. The parity harness (the run of step R1 that indexes one test repository with both backends and compares the 23 queries) reads the rules from a file in `driving/legacy/src/test/resources`.

**Reason:** point F4 of the definition of done in `docs/project/engineering-practices.md` already makes that section the home of each accepted difference a feature adds.

## Done when

- [ ] `vision.md` (constraint C4, the three done conditions of v1.0), `CONTEXT.md` (the entry Parity test) and `roadmap.md` (step R1, the parity harness, and step R2, the git step) state the rules for the 14 fields.
- [ ] Each accepted difference is a row of the section "Deviations from the Legacy backend" of `docs/architecture/domains/vcs.md`, `its.md`, `ci.md` or `accounts.md`.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: the end of step R1, the parity harness that indexes one test repository with both backends and compares the 23 queries. Blocked by: none. First comment:

> The rows come from reading the code at commit `33b4fa97d`, not from a run. LEG-13 ("Record the answers of the old backend to the 23 queries") checks each row against a recorded answer.
>
> | # | Field | What the old backend answers | Recommendation |
> |---|---|---|---|
> | 1 | every `id` (`user.id`, `account.id`, `file.id`, `build.id`, `issue.id` and others) | the ArangoDB `_key`, given in the order of insertion | Compare ids by consistency: equal old ids map to equal new ids, and unequal old ids to unequal new ids. |
> | 2 | `account.user`, `user.account` (read by the frontend queries `users.ts`, `issues.ts`, `mergeRequests.ts`, `notes.ts`) | the git user whose name matches best, found by `findBestUserMatchLeve` | `driving/legacy` computes the match with the rule of the old backend. The data model stays without Person merging (non-goal N5: the backend does not merge the Accounts of one person into a Person before v1.0). |
> | 3 | `commit.branch` | the first branch, in the reversed order of the remote branch list, that reaches the Commit | `driving/legacy` computes the value with the rule of the old backend. |
> | 4 | `stats.additions`, `stats.deletions` and `hunks` of an added or deleted file, and `lineCount` | for an added or deleted file the number of parts after a split at line breaks, one more than git counts when the file ends with a line break; for a modified file `lineCount` 0 | Accepted difference; git decides. |
> | 5 | `jobs.name` and `jobs.stage` of a GitHub build | the login of the actor, and the conclusion of the job | Accepted difference; GitHub decides. |
> | 6 | `platform` of a GitLab account | `GitHub` | Accepted difference; the Provider is GitLab. |
> | 7 | `notes` of a GitHub issue or pull request | empty, because the old GitHub indexer reads no comment | Accepted difference; GitHub decides. |
> | 8 | `sourceBranch`, `targetBranch` of a GitLab or GitHub merge request | null, because the old indexers do not store the value | Accepted difference; the Provider decides. |
> | 9 | commits and closed issues of a GitLab merge request | empty ("Currently only works for GitHub" in `binocular.ts`) | Accepted difference; GitLab decides. |
> | 10 | `closedAt` of a GitLab issue | parsed from a System Note (a provider-written Note) that names a commit, else null | Accepted difference; GitLab decides. |
> | 11 | `login`, `name` and `url` of a GitHub user who is not an assignable user of the repository | null, and every such user is one account, because `getUser` returns `{ name: null }` for an unknown login | Accepted difference; GitHub decides. |
> | 12 | `branch.tracksFileRenames`, `file.oldFileNames` | depend on the setting `fileRenameBranches` of `.binocularrc` | The parity run sets no `fileRenameBranches`; the Legacy mount answers `false` and an empty list. |
> | 13 | `branch.active` | the checked-out branch of the working copy of the Operator (the person who runs the installation) | Accepted difference. Open: from where the Legacy mount takes the default branch, because no Fact states `HEAD`. |
> | 14 | `builds` inside `commits.ts` (`getCommitsWithBuilds`) | the builds of the Commit | Step R2, the git step, requires every query of `commits.ts` to pass, but the builds arrive in step R4, the CI step of GitHub and GitLab. Move this one query to step R4. |

---

# DEC-8: Decide how core reacts to each Call outcome

A Provider can throttle a run, reject the token or be unavailable. ADR 0007 ("Error model: sealed results for expected outcomes, exceptions for failures") says that `core` then waits, records a warning or ends the run as Failed, and its table of Call outcomes holds `Throttled`, `Unauthorized` and `Unavailable`. No doc says which Call outcome leads to which reaction. How does `core` react to each Call outcome?

**Recommendation:**

| Call outcome | Reaction of `core` |
|---|---|
| Throttled | `core` waits until the given point in time, and records one warning for each wait. |
| Unauthorized | `core` ends the run as Failed. |
| Unavailable | `core` tries again after 1 s, 10 s and 60 s, and then ends the run as Failed. |

The Checkpoints (the per-Source positions where an incremental run resumes) stay valid in each case.

**Reason:** a rate limit and an outage can end without a change, and a rejected token cannot.

## Done when

- [ ] `docs/architecture/domains/indexing.md` (the rules of the Indexing Run and the Rebuild) has one table row for each Call outcome with its reaction.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none.

---

# DEC-9: Decide where the store keeps the configuration of the last run

At its start, `app` rebuilds each Project whose configuration fingerprint changed — the fingerprint of the Attribute mappings, the diff algorithm, the Author matching strategy and the ITS Sources of the Project, which `app` stores when a Rebuild completes (the row `RebuildProjections` in `docs/architecture/use-cases.md`). `app` also warns when the Source ids or the URLs of a Project changed. No port stores or returns these values. Which port stores the configuration fingerprint, the Source ids and the URLs?

**Recommendation:** `ProjectionChunk` (the batch of projections that a Rebuild writes, whose last chunk carries the Rebuild marker) carries the fingerprint next to the Rebuild marker (the stored point up to which the projections include the Facts), and the store writes both with the last chunk. `RunRegistry.beginIndexingRun` (the port that starts a run and holds the run lease) stores the Source ids and the URLs of the Project. `RunStatusReader` (the read port for the state of the latest run) returns the three values.

**Reason:** the fingerprint describes the projections, so the store writes the fingerprint together with the projections.

## Done when

- [ ] `docs/architecture/domains/indexing.md`, `docs/architecture/domains/project.md` (the rules of the Project and its Sources) and `docs/architecture/ports.md` (the port catalogue) state where the store keeps the fingerprint, the Source ids and the URLs.

## Start here

- `docs/architecture/use-cases.md`, the row of `RebuildProjections` (rebuild the projections after a change of the mappings, the diff algorithm or an unfinished Rebuild).
- `docs/architecture/domains/project.md`, section "The key of a Source" (which fields make a Source's key, and which changes therefore count as a new Source).

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none.

---

# DEC-10: Decide how an Operator configures a Project

No config class may exist before the property namespace, the shape of a Project and the meaning of a profile are settled (`docs/architecture/modules.md`, section "Configuration properties"). `Project` in `core` has no Ref selection (which refs of a repository the indexer reads), and no type holds an API base URL, a token or the path of a clone. How does an Operator configure the Projects and their Sources?

**Recommendation:**

```yaml
binocular:
  sql:
    file: /data/binocular.db
  legacy:
    default-project: binocular
  projects:
    - id: binocular
      sources:
        - id: binocular-git
          kind: vcs
          provider: git
          url: https://github.com/INSO-World/Binocular.git
          clone: /data/clones/binocular.git
          refs: ["refs/heads/*"]
        - id: binocular-issues
          kind: its
          provider: github
          url: https://github.com/INSO-World/Binocular
          api-base-url: https://api.github.com
          token: ${BINOCULAR_GITHUB_TOKEN}
```

A secret comes from an environment variable through a placeholder. Spring owns `server.address` and `server.port`. Only `app` ships `application.yaml`.

**Reason:** each module reads only the part below its own name.

## Done when

- [ ] `README.md` shows an example of a Project configuration.
- [ ] `app/CONTEXT.md` owns the namespace, the meaning of a profile and the names of the environment variables.
- [ ] `docs/architecture/modules.md`, section "Configuration properties", holds no "Undecided:" about these three points.
- [ ] `docs/architecture/domains/project.md` states the shape of the Ref selection.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: the first config class. Blocked by: none. The slice VCS-10 ("Answer three queries from an indexed git repository", the first end-to-end slice of the new backend) needs this decision. Covers item D5 of `docs/project/kickoff.md` (an example Project configuration with Sources and Ref selection, for `README.md`) and the open part of item D11 (the configuration conventions: the property namespace, the Project and Source shape, and what a profile means), and the open part of the issues 20 ("Define `core`-stub"; its rest is done or moved to DEC-10 and DEC-16) and 10 ("Open Todos"; its "undecided/open in issues gießen" is this epic) of `uberroot4/binocular-backend-new`. First comment:

> Not part of this question: the config classes, the metadata file and the one path of a setting. `docs/architecture/modules.md`, section "Configuration properties", settles them since 2026-11-30.

---

# DEC-11: Decide the commands of the CLI

The names in `driving/cli/README.md`, section "Provisional flags", are proposals. After v1.0 ships, the scripts of an Operator (the person who runs the installation) depend on the commands and the exit codes. Which commands, flags, outputs and exit codes does the CLI of v1.0 have?

**Recommendation:**

- Commands: `index <project> [--kinds vcs,its,ci]`, `rebuild <project>`, `source test <project> <source>` and `serve`.
- Exit codes: `0` succeeded, `1` failed, `2` usage or config error and `130` cancelled by SIGINT; `3` with `--fail-on-warnings` when the run succeeded with warnings; `4` for `AlreadyActive` (another run holds the lease of the Project).
- Output: the summary on stdout and the progress on stderr. A terminal shows a progress bar, and other output gets plain lines.
- DEC-2 (incremental runs) owns the flag of the Run mode, which is full (re-read the whole window) or incremental (read only what changed since the Checkpoint). The flags of the Index window (the date range a Project's indexed data covers) come after v1.0.

**Reason:** the output follows `docs/research/run-feedback-patterns.md`, section 5.3: human progress and log lines on stderr (a single updating line in a terminal, plain lines otherwise), the final summary on stdout, and those exit codes. It also shows the progress of the reading and then of the Rebuild, as the Product Owner requires (kickoff item D6).

## Done when

- [ ] `driving/cli/README.md` shows each command with one example call, its output and its exit code.
- [ ] `driving/cli/README.md` marks no name of v1.0 as provisional.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none. Covers item D6 of `docs/project/kickoff.md` (the CLI sketch: `index` usage, the Run summary output, exit codes).

---

# DEC-12: Decide whether the CI indexers read retried Pipeline Jobs

A developer can retry a failed Pipeline Job (one job of a Pipeline Run, such as a CI job) between two Indexing Runs. Without a rule, the failed attempt never reaches the store. `docs/architecture/domains/ci.md`, section "Proposal: retries of Pipeline Jobs", proposes four points, built on the research file `docs/research/gitlab-ci-retries.md`. Does the Product Owner accept points 1 to 3?

The four points: 1 corrects the recorded reason of the rejected option "one Pipeline Run per attempt"; 2 makes the GitLab CI adapter read jobs with `include_retried=true` and the GitHub CI adapter read the jobs of every attempt; 3 lets `core` derive on read which Pipeline Jobs are retried, by job name and the highest Provider id; 4 keys a Test result by its Pipeline Job instead of its Pipeline Run.

**Recommendation:** accept points 1 to 3. Point 4 is about Test results and stays with goal G17 (the backend stores the test results of each Pipeline Run), a proposal after v1.0. The order of the job ids of GitHub across attempts stays unverified until the first GitHub contract test.

**Reason:** points 1 to 3 change what the CI indexers of step R4 (the CI step of GitHub and GitLab) read, and point 4 does not.

## Done when

- [ ] `docs/architecture/domains/ci.md` marks points 1 to 3 as decided or rejected.
- [ ] When the Product Owner accepts point 1, `ci.md` corrects the reason of the rejection of 2026-11-21.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R4, the CI step that indexes the Pipeline Runs of GitHub and GitLab and passes the parity test of `builds.ts`. Blocked by: none.

---

# DEC-13: Decide where the parity tests and the Playwright tests live

Constraint C4 (the three done conditions of v1.0) requires a parity test (a test that compares the answers of both backends) for each of the 23 GraphQL queries that `binocular-frontend-new` sends, and a Playwright browser test for each visualization of `binocular-frontend-new`. No module of this repository holds the run that indexes with both backends, and the Playwright setup is in the separate frontend repository `binocular-frontend-new`. Where do the two kinds of test live?

**Recommendation:**

- The run with both backends is test code of `app` (the module that composes all others), and the Maven profile `parity` runs it.
- The Playwright tests stay in `binocular-frontend-new/src/test/e2e`, which holds 17 test files today, all with the Mock Data plugin. A job of this repository runs the tests of a pinned commit against the new backend, with the `binocularBackend` data plugin that selects the new backend as its data source.
- Constraint C4 counts 19 visualizations: the 22 that `pluginRegistry.ts` of `binocular-frontend-new` registers, without the 3 examples.

**Reason:** only `app` sees every module, and the 17 Playwright test files, the fixtures and the setup already exist.

## Done when

- [ ] `docs/project/engineering-practices.md`, section "Testing", names the home, the Maven profile and the CI run of the parity tests and of the Playwright tests.
- [ ] `vision.md`, constraint C4, states the number of visualizations.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R1, the parity harness that indexes one test repository with both backends and compares the 23 queries. Blocked by: none.

---

# DEC-14: Write the ADR on the technology stack

A new contributor looks for the reasons of the stack in `docs/adr/`. Only `docs/research/technology-compatibility.md` records the choice of Kotlin, JDK 25, Maven and Spring Boot outside `core`. Two libraries have no recorded choice: the GraphQL engine of `driving/legacy` (the proposal is `graphql-java` without Spring for GraphQL, because `driving/web` later adds a second schema to `app`) and the parser of the command line. Which stack does the ADR record?

**Recommendation:** the existing choice, with `graphql-java` as the GraphQL engine and `picocli` as the parser.

**Reason:** the ADR records what the code already uses, and LEG-4 ("Serve the frozen schema at /graphQl") gives the reason for `graphql-java`.

## Done when

- [ ] `docs/adr/0009-*.md` (the next free ADR number) names the decision, the considered options (TypeScript and Node.js, Java, Gradle) and the two libraries.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: v1.0 ships. Blocked by: none. Covers item D3 of `docs/project/kickoff.md` (an ADR on the tech stack: Kotlin, JDK 25, Spring Boot outside `core`, Maven).

---

# DEC-15: Decide which value wins when two Facts compete

The Current state (the one value that the Facts state now for each attribute of an entity) holds one value for each attribute. No doc says which Fact wins when two Facts about one attribute have one point in time. No doc says which Source wins when two Sources of one Project state different values. Which value wins?

**Recommendation:**

| Case | The value that wins |
|---|---|
| Two Facts with one point in time | The Fact with the greater id of the statement at the Provider. `core` compares the ids as numbers when both ids hold only digits, and as text otherwise. A Reported fact (a Fact the Provider states) wins over an Observed fact (a Fact `core` derives from what it read). |
| Two Sources of one Project | The value of the Source that the Project configuration lists first |

**Reason:** each Rebuild (the recomputation of the projections from the stored Facts) then computes the same Current state, and the Operator controls the order of the Sources.

## Done when

- [ ] `docs/architecture/domains/recording.md` (the rules for what a Fact records) states both rules, with one table row for each case.
- [ ] `recording.md` and ADR 0008 ("Entity classes and the iid"), decision 5 (a class holds one value for each attribute, with the picking rule left Undecided), hold no "Undecided:" about the two cases.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: the end of step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none.

---

# DEC-16: Decide how v1.0 gets the clone of a repository

The git indexer (the module `indexer/git/gix`, which reads a local clone through the Rust library gix) reads a local clone. No doc says who creates and updates the clone, which refs are Branches, or what an installation contains. How does an Operator (the person who runs the installation) install v1.0 with its clones?

**Recommendation:**

- The Operator runs `git clone --mirror` and `git remote update`. "Automatic clone and pull" and the "Anti-sleep command" (both in `roadmap.md` without a release) come after v1.0.
- v1.0 reads a mirror clone. The branches of the remote then lie below `refs/heads/`, so the definition of a Branch in `CONTEXT.md` stays.
- An installation holds one `app` jar with its commands, the store file, the clones and a reverse proxy.

**Reason:** a mirror clone keeps the definition of a Branch, and v1.0 needs no code that fetches.

## Done when

- [ ] `indexer/git/CONTEXT.md` states the clone that v1.0 reads, with one table row for each case.
- [ ] `docs/architecture/deployment.md` (deployment: one `app` jar, the `index` and `serve` commands, the external scheduler, the store options, where configuration and secrets live — the plan of kickoff item G5) shows the deployment.
- [ ] `roadmap.md` names the release of "Automatic clone and pull" and of the "Anti-sleep command".

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: step R4, the CI step that indexes the Pipeline Runs of GitHub and GitLab and passes the parity test of `builds.ts`. Blocked by: none. Covers item G5 of `docs/project/kickoff.md` (deployment: one `app` jar, the commands, the scheduler, the store options, configuration and secrets, the portable database file). First comment:

> In a clone that is no mirror, the branches of the remote lie below `refs/remotes/origin/`. The old backend reads only `origin/*`: `binocular-backend/core/provider/git.js`, `listAllCommitsRemote`, commit `33b4fa97d`.

---

# DEC-17: Decide how the Run summary reports skipped items and totals

An Operator (the person who runs the installation) must see which items a run skipped, how many items the Provider holds and which token user the run used (goal G4: every item a Source holds is stored or reported as skipped, and the Run summary compares the totals of the Provider with the stored plus skipped items). The types of `core` cannot carry this data. How does the data reach the Run summary (the per-Source account of what a run examined and recorded, including its warnings)?

**Recommendation:**

- Each batch (the unit a run appends through the port `FactLog`) holds `SkippedItem(kind, providerId, reason)`. `SkipReason` has the values rate limit, missing permission, unreadable item and unknown.
- `ItemBatch` holds `providerTotals: Map<EntityKind, Long>` — the totals are the GitHub GraphQL field `totalCount` of issues and pull requests, the GitHub REST field `total_count` of workflow runs, the GitLab response header `X-Total`, and `git rev-list --count` per Ref (goal G4) — and `RefHead` holds `commitCount`.
- `SourceSummary` gets `skippedItems`, `totals` (Provider total, stored, skipped, difference) and `tokenUser`.
- The CLI writes each skipped item from the Run summary to the log output, because goal G4 requires the log output to name each skipped item.

**Reason:** `core` does not log, so a skipped item reaches the log output only through the Run summary.

## Done when

- [ ] `CONTEXT.md` (the entry Run summary), `docs/architecture/ports.md` (the port catalogue) and `docs/architecture/use-cases.md` (the use-case catalogue) name each new field.
- [ ] `docs/architecture/domains/indexing.md` (the rules of the Indexing Run and the Rebuild) has one table row for each case of the count check (Provider total versus stored plus skipped): no difference, a difference, no total and a skipped item.

---

To enter. Parent: "Decisions that block v1.0". Label: `decision-needed`. Milestone: `v1.0`. Needed before: the end of step R2, the git step that indexes a repository with gix into SQLite and passes the parity tests of the git queries. Blocked by: none.
