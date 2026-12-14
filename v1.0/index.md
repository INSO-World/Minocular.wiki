# Issues and epics of v1.0: index

Drafts of 2026-11-30, rewritten on 2026-12-02 in the format of `how-to-write-issues.md`, as files only. Neither this wiki nor INSO-World/Minocular holds `how-to-write-issues.md`. A human enters the issues on GitHub ([`engineering-practices.md`](https://github.com/INSO-World/Minocular/blob/develop/docs/project/engineering-practices.md#workflow), section "Workflow"); section "Progress" lists the issues entered since 2026-12-09. The drafts before the rewrite are not published.

10 epics group 121 issues: 17 decisions, 70 features and 34 tasks. The rewrite split three issues that had two results each: STO-8 comes from STO-5, SHIP-8 from SHIP-7, and the first RUN-17 from RUN-4. On 2026-12-07, pull request #13 built the first RUN-17 in RUN-4; the key RUN-17 now names the new issue "Show a failed Indexing Run in the state of each Source kind", first drafted as RUN-18. Decisions of the Product Owner (2026-11-30): the first end-to-end slice (VCS-10) comes first, and the DEC issues stay open until they are refined.

Names of the repositories: the old backend is `binocular-backend` of INSO-World/Binocular. The Kotlin attempt, `binocular-backend-new` of INSO-World/Binocular, was aborted. `uberroot4/binocular-backend-new` held the docs and the stubs before INSO-World/Minocular and is not used any more. INSO-World/Minocular is the current repository.

| File | Epic | Issues | Of these, without an open decision |
|---|---|---|---|
| [`1-dec.md`](1-dec) | Decisions that block v1.0 | 17 | decisions |
| [`2-set.md`](2-set) | Project setup for v1.0 | 3 | 3 |
| [`3-leg.md`](3-leg) | Legacy mount and parity | 22 | 14 |
| [`4-run.md`](4-run) | Indexing Run and Rebuild in core | 17 | 11 |
| [`5-sto.md`](5-sto) | SQLite store | 8 | 1 |
| [`6-app.md`](6-app) | Configuration, wiring and CLI | 11 | 4 |
| [`7-vcs.md`](7-vcs) | Step R2: git | 18 | 9 |
| [`8-its.md`](8-its) | Step R3: ITS of GitHub and GitLab | 15 | 13 |
| [`9-cis.md`](9-cis) | Step R4: CI of GitHub and GitLab | 3 | 0 |
| [`10-ship.md`](10-ship) | Ship v1.0 | 7 | 1 |

## Progress

The state on GitHub on 2026-12-14. An issue that this table does not list is not entered yet. No DEC issue is entered. Closed: 2 of the 104 issues that are no decision.

| Key | GitHub | State |
|---|---|---|
| Epic "Legacy mount and parity" | #1 | open |
| LEG-1 | #2 | open |
| LEG-2 | #3 | open; pull request #18 is open |
| LEG-14 | #4 | open |
| Epic "Indexing Run and Rebuild in core" | #5 | open |
| RUN-1 | #6 | closed on 2026-12-09; pull request #14 |
| RUN-4 | #7 | closed on 2026-12-09; pull request #13 |
| RUN-6 | #19 | open; not yet a sub-issue of #5 |
| RUN-11 | #8 | closed on 2026-12-14; pull request #15 |
| Epic "Step R2: git" | #9 | open |
| VCS-1 | #10 | open |
| VCS-9 | #11 | open |
| VCS-14 | #12 | open |

## Who starts with what

56 of the 104 issues that are no decision need no DEC issue, directly or through another issue. The three rows below hold 50 of them. `docs/project/kickoff.md`, section "Code before the pitch", allows all code of v1.0 (decision of the Product Owner, 2026-12-01).

| Person | Works in | Starts with | Then, in this order, without a decision | After DEC-3 and DEC-10 |
|---|---|---|---|---|
| Colleague 1: Legacy mount | `driving/legacy`; in `core` the names and the classes of the entities (LEG-2, LEG-3) | **LEG-2** | LEG-1, LEG-3, LEG-4, LEG-5, LEG-20, LEG-6, LEG-14, LEG-13, LEG-22, LEG-7, LEG-8, LEG-9, LEG-10 | APP-2 |
| Colleague 2: Indexing Run in `core`, then the commands | `core` (domain areas `indexing`, `recording`, `links`, `accounts`, `vcs`), `driving/cli`, `app`, `Dockerfile` | **RUN-4** | RUN-6, RUN-17, RUN-2, RUN-7, RUN-14, RUN-3, RUN-13, APP-7, APP-3, RUN-8, RUN-15, RUN-11, VCS-6, VCS-7, VCS-9, APP-4, APP-8, VCS-15 | RUN-1, APP-1, APP-9, VCS-10 |
| Colleague 3: git, then SQLite, then GitHub and GitLab | `indexer/git/gix`, `infrastructure/sql`, then `indexer/http`, `indexer/github`, `indexer/gitlab`; `core-testkit` | **VCS-14** | VCS-1, VCS-3, VCS-2, STO-1, VCS-5, ITS-16, ITS-1, ITS-7, ITS-8, ITS-10, ITS-2, ITS-3, ITS-5, ITS-4, ITS-6, ITS-12 | STO-2, STO-3, STO-5, STO-4, STO-8 |

The Product Owner: DEC-3 and DEC-10, then SET-2, SET-3, SET-4 and SHIP-4. ITS-9 and ITS-11 wait for SET-2 and follow ITS-10. A fourth person takes the GitHub issues (ITS-2 to ITS-6) from the row of colleague 3; they do not touch the GitLab issues.

The order was simulated 2,000 times with a random size of 1 to 5 for each issue, with every decision open, and with SET-2 done. Each person takes the first issue of the row whose blockers are done. While issues of the fourth column are left in a row, the person of the row never waits. Real sizes differ: VCS-1 (Rust, UniFFI and CI) and LEG-13 (the old backend in containers) are the largest.

The first issue of each row (LEG-2, RUN-4, VCS-14) is not blocked at all, so all three start on the same day.

### Hand-overs between the three rows

Each line is an issue of one row that blocks an issue of another row. Apart from SET-2 and the decisions, no other blocker crosses the rows.

| Blocker | Done by | Who waits, and for which issue |
|---|---|---|
| LEG-2: Name the Canonical attributes | colleague 1 | colleague 2: RUN-3, RUN-8, VCS-6, VCS-7; colleague 3: VCS-3, ITS-3, ITS-8 |
| RUN-1: Compute the value digest and the Fact identity | colleague 2 | colleague 3: STO-2 |
| VCS-1: Build gix and call it from Kotlin | colleague 3 | colleague 2: VCS-15 |
| STO-2: Append Facts, Commit stubs, Blobs and Checkpoints | colleague 3 | colleague 2: APP-9 |
| APP-1: Load the Projects and their Sources from the configuration | colleague 2 | colleague 1: APP-2 |
| VCS-2: List the Refs and test the connection | colleague 3 | colleague 2: APP-9 |
| VCS-3: Walk the Commits of a Ref | colleague 3 | colleague 2: APP-9 |
| LEG-6: Answer the queries on Commits without files, on branches and on users | colleague 1 | colleague 2: VCS-10 |
| STO-4: Read the Current states, the Links and the Mentions | colleague 3 | colleague 1: APP-2 |
| APP-2: Serve the Legacy mount of the configured Projects from SQLite | colleague 1 | colleague 2: VCS-10 |

Only LEG-2 and VCS-1 of these matter while the decisions are open. The joins of the slice (APP-2, APP-9 and VCS-10) wait for several rows on purpose: every other issue is tested with fakes of the ports and needs no other row.

### What is shared

- `core`: LEG-2 and LEG-3 change the classes of the entities, and colleague 2 adds use cases and functions in other files. APP-1 adds one config class to `infrastructure/sql`, and VCS-15 changes the build of `indexer/git/gix`. No other file belongs to two rows, except the files below.
- `core-testkit`: each contract class belongs to one row. `VcsSourceContract`, `DiffEngineContract`, the store suites and the suites of ITS-16 belong to colleague 3.
- The root `pom.xml` and `.github/workflows/ci.yml`: every row adds lines, so a merge conflict is possible and small.
- `./mvnw verify` stays green without a Rust toolchain (VCS-1), so VCS-1 blocks nobody who does not work on git.

## Which decision to refine first

The slice VCS-10 needs 31 issues: DEC-3, DEC-10, LEG-1, LEG-2, RUN-2, RUN-4, STO-1, APP-3, APP-7, VCS-1, VCS-14, LEG-3, LEG-4, LEG-5, RUN-1, RUN-3, RUN-6, RUN-7, APP-1, VCS-2, VCS-3, LEG-20, RUN-13, RUN-14, STO-2, LEG-6, STO-3, STO-5, APP-9, STO-4, APP-2. Among them are only the decisions DEC-3 and DEC-10. Every other DEC issue can wait until the slice works. No DEC issue blocks another DEC issue.

| Decision | Title | Directly blocks | Issues held up in total | Waits for nothing else than this decision |
|---|---|---|---|---|
| DEC-3 (slice) | Decide how to encode a value for its digest | RUN-1 | 28 | RUN-1, STO-2, STO-3, STO-4, STO-5, STO-8 |
| DEC-10 (slice) | Decide how an Operator configures a Project | APP-1 | 21 | APP-1 |
| DEC-6 | Decide how the Legacy mount reads the git projections | VCS-20 | 16 | LEG-11, LEG-12, LEG-21, VCS-20 |
| DEC-4 | Decide the rules for the special cases of git | VCS-4, VCS-8, VCS-16 | 14 | VCS-4, VCS-8, VCS-16 |
| DEC-17 | Decide how the Run summary reports skipped items and totals | RUN-16 | 14 | RUN-9, RUN-16, APP-10, VCS-19 |
| DEC-11 | Decide the commands of the CLI | APP-6 | 12 | APP-6 |
| DEC-8 | Decide how core reacts to each Call outcome | RUN-5 | 11 | RUN-5 |
| DEC-15 | Decide which value wins when two Facts compete | RUN-12 | 11 | RUN-12 |
| DEC-5 | Decide the default diff algorithm | VCS-18 | 10 | none |
| DEC-12 | Decide whether the CI indexers read retried Pipeline Jobs | CIS-1, CIS-2 | 9 | CIS-1, CIS-2 |
| DEC-13 | Decide where the parity tests and the Playwright tests live | LEG-16, LEG-17 | 9 | LEG-16 |
| DEC-7 | Decide the parity rules for answers that cannot be identical | LEG-15 | 8 | LEG-15 |
| DEC-9 | Decide where the store keeps the configuration of the last run | STO-7 | 4 | none |
| DEC-2 | Decide whether v1.0 has incremental runs | RUN-10 | 3 | RUN-10 |
| DEC-16 | Decide how v1.0 gets the clone of a repository | SHIP-2 | 3 | none |
| DEC-1 | Decide which parts of the vision v1.0 needs | SHIP-6 | 1 | none |
| DEC-14 | Write the ADR on the technology stack | SHIP-6 | 1 | none |

## How to enter the issues

Each file starts with one line about the file. A line `---` separates the parts, and the first part after that line is the epic. Each issue, the epic included, is followed by a paragraph that starts with "To enter.". Only the text between two lines `---` goes into an issue. The paragraph "To enter." does not.

| Part | Where |
|---|---|
| Title | the line that starts with `# `, with its key, such as `VCS-3: Walk the Commits of a Ref`; for an epic, the text after `[Epic] ` |
| Body | the text between the title and the next line `---` |
| Parent, label, milestone, blockers, assignee | the GitHub fields that the paragraph "To enter." names |
| First comment | the quote after "First comment:" in the paragraph "To enter."; post it after you create the issue |
| Sub-issues | the paragraph "To enter." of each epic |

The other sentences of a paragraph "To enter." are notes for the person who enters the issues, such as the step before which a decision is needed, or the source of a new issue.

"Blocked by" is complete: a blocker that is not listed there does not exist, and a key in the body is a hand-over and no blocker. A blocker of a blocker is not repeated. Two issues that touch one feature without a need are not blockers of each other.

1. Create the milestone `v1.0` and the labels `epic`, `decision-needed`, `feature` and `task`. One milestone replaces "M0–M5" of `kickoff.md`, Phase 5, and of the old issue 17.
2. Create the 10 epics, then the issues as their sub-issues. Create the issues in the order of the column "Wave" of the table below: then each blocker has its number before the issue that it blocks. Keep the key in the title, so that a reference to a key stays readable.
3. Set the native relation "blocked by" from "Blocked by". There are 211 relations. No epic blocks an issue, and no issue blocks an epic. A human closes an epic when each of its sub-issues is closed and each point of "Done when" holds.
4. Post the first comment of each issue that has one.
5. Existing issues: see the table in the paragraph "To enter." of the epic in [`2-set.md`](2-set). An old issue, such as the old issue 17, is an issue of `uberroot4/binocular-backend-new`, the repository of the docs and the stubs before INSO-World/Minocular. Nobody works in it any more, so nobody enters, changes or closes an issue there: INSO-World/Minocular is its current version. The table in [`2-set.md`](2-set) says where the work of each old issue is now.
6. The keys PAR-1 to PAR-6, VCS-11, VCS-12, ITS-13, ITS-14, CIS-3 and SHIP-1 of the first draft, and the keys SET-1 and SET-5, are no longer used. The docs hold the content of SET-5 since 2026-12-01. The workflow `docs.yml` does the work of SET-1 since 2026-12-01.

## All issues

"Wave" is the earliest position in the order: an issue of wave 3 waits for an issue of wave 2. "Open decisions" names every DEC issue that the issue needs, also through another issue; "none" means that the issue can be scheduled now.

| Key | Title | Label | Wave | Blocked by | Blocks | Open decisions |
|---|---|---|---|---|---|---|
| DEC-1 | Decide which parts of the vision v1.0 needs | decision-needed | 1 | none | SHIP-6 |  |
| DEC-2 | Decide whether v1.0 has incremental runs | decision-needed | 1 | none | RUN-10 |  |
| DEC-3 | Decide how to encode a value for its digest | decision-needed | 1 | none | RUN-1 |  |
| DEC-4 | Decide the rules for the special cases of git | decision-needed | 1 | none | VCS-4, VCS-8, VCS-16 |  |
| DEC-5 | Decide the default diff algorithm | decision-needed | 1 | none | VCS-18 |  |
| DEC-6 | Decide how the Legacy mount reads the git projections | decision-needed | 1 | none | VCS-20 |  |
| DEC-7 | Decide the parity rules for answers that cannot be identical | decision-needed | 1 | none | LEG-15 |  |
| DEC-8 | Decide how core reacts to each Call outcome | decision-needed | 1 | none | RUN-5 |  |
| DEC-9 | Decide where the store keeps the configuration of the last run | decision-needed | 1 | none | STO-7 |  |
| DEC-10 | Decide how an Operator configures a Project | decision-needed | 1 | none | APP-1 |  |
| DEC-11 | Decide the commands of the CLI | decision-needed | 1 | none | APP-6 |  |
| DEC-12 | Decide whether the CI indexers read retried Pipeline Jobs | decision-needed | 1 | none | CIS-1, CIS-2 |  |
| DEC-13 | Decide where the parity tests and the Playwright tests live | decision-needed | 1 | none | LEG-16, LEG-17 |  |
| DEC-14 | Write the ADR on the technology stack | decision-needed | 1 | none | SHIP-6 |  |
| DEC-15 | Decide which value wins when two Facts compete | decision-needed | 1 | none | RUN-12 |  |
| DEC-16 | Decide how v1.0 gets the clone of a repository | decision-needed | 1 | none | SHIP-2 |  |
| DEC-17 | Decide how the Run summary reports skipped items and totals | decision-needed | 1 | none | RUN-16 |  |
| SET-2 | Create the test repositories on GitHub and GitLab | task | 1 | none | ITS-9, ITS-11, ITS-15 | none |
| SET-3 | Choose the parity and benchmark repositories | task | 1 | none | VCS-18 | none |
| SET-4 | Remove stale and contradictory statements from the docs | task | 1 | none | SHIP-6 | none |
| LEG-1 | Pin the 23 queries and the frozen schema | task | 1 | none | LEG-4, LEG-5, LEG-13 | none |
| LEG-2 | Name the Canonical attributes | task | 1 | none | LEG-3, RUN-3, RUN-8, VCS-3, VCS-6, VCS-7, ITS-3, ITS-8, CIS-1, CIS-2 | none |
| LEG-3 | Build the class of an entity from its Current state | task | 2 | LEG-2 | LEG-20 | none |
| LEG-4 | Serve the frozen schema at /graphQl | feature | 2 | LEG-1 | LEG-20, LEG-10, LEG-22, LEG-16, APP-2 | none |
| LEG-5 | Page, sort and filter by time as the old backend does | feature | 2 | LEG-1 | LEG-6, LEG-7, LEG-8, LEG-9, LEG-12 | none |
| LEG-20 | Answer the scalar fields of each type | feature | 3 | LEG-3, LEG-4 | LEG-6, LEG-7, LEG-8, LEG-9, LEG-12 | none |
| LEG-6 | Answer the queries on Commits without files, on branches and on users | feature | 4 | LEG-5, LEG-20 | LEG-11, LEG-15, VCS-10 | none |
| LEG-7 | Answer the queries on accounts and issues | feature | 4 | LEG-5, LEG-20 | LEG-21, LEG-15 | none |
| LEG-8 | Answer the queries on merge requests and notes | feature | 4 | LEG-5, LEG-20 | LEG-15 | none |
| LEG-9 | Answer the query on builds | feature | 4 | LEG-5, LEG-20 | LEG-21 | none |
| LEG-10 | Serve every Project at its own path | feature | 3 | LEG-4 | SHIP-2 | none |
| LEG-11 | Answer the queries on Commits with files, statistics and Ownership | feature | 5 | LEG-6, VCS-20 | LEG-21, LEG-17 | DEC-6 |
| LEG-12 | Answer the queries on files | feature | 4 | LEG-5, LEG-20, VCS-20 | LEG-17 | DEC-6 |
| LEG-21 | Answer the fields that join Commits with builds and issues | feature | 6 | LEG-7, LEG-9, LEG-11 | LEG-18 | DEC-6 |
| LEG-13 | Record the answers of the old backend to the 23 queries | task | 2 | LEG-1 | LEG-22 | none |
| LEG-14 | Compare two answers and report each difference | task | 1 | none | LEG-22, LEG-15 | none |
| LEG-22 | Run the 23 parity tests against the recorded answers | task | 3 | LEG-4, LEG-13, LEG-14 | LEG-17 | none |
| LEG-15 | Apply the parity rules of DEC-7 | feature | 5 | LEG-6, LEG-7, LEG-8, LEG-14, DEC-7 | LEG-17 | DEC-7 |
| LEG-16 | Run Playwright against the Legacy mount with the binocularBackend data plugin | task | 3 | LEG-4, DEC-13 | SHIP-2, SHIP-3 | DEC-13 |
| LEG-17 | Pass the parity tests of git | feature | 9 | LEG-11, LEG-12, LEG-15, LEG-22, VCS-17, VCS-18, DEC-13 | LEG-18 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-7, DEC-10, DEC-13 |
| LEG-18 | Pass the parity tests of ITS | feature | 10 | LEG-17, LEG-21, ITS-15, ITS-17 | LEG-19 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-7, DEC-8, DEC-10, DEC-11, DEC-13, DEC-15, DEC-17 |
| LEG-19 | Pass the parity tests of CI | feature | 11 | LEG-18, CIS-4 | SHIP-3, SHIP-5 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-7, DEC-8, DEC-10, DEC-11, DEC-12, DEC-13, DEC-15, DEC-17 |
| RUN-1 | Compute the value digest and the Fact identity | task | 2 | DEC-3 | STO-2 | DEC-3 |
| RUN-2 | Compute the Current state from the Facts with the Attribute mappings | task | 1 | none | RUN-7, RUN-12 | none |
| RUN-3 | Derive Observed facts and "present, no" | task | 2 | LEG-2 | RUN-13 | none |
| RUN-4 | Run an Indexing Run from its begin to its end | feature | 1 | none | RUN-6, RUN-17 | none |
| RUN-5 | Handle the Call outcomes | feature | 3 | RUN-6, DEC-8 | ITS-15, ITS-17 | DEC-8 |
| RUN-6 | Cancel an Indexing Run | feature | 2 | RUN-4 | RUN-5, RUN-13, RUN-14, APP-9 | none |
| RUN-7 | Rebuild the projections on their own | feature | 2 | RUN-2 | RUN-14, RUN-15, APP-11 | none |
| RUN-8 | Compute the Links and the Mentions | feature | 2 | LEG-2 | RUN-15 | none |
| RUN-9 | Count skipped items and compare the totals of the Provider | feature | 4 | RUN-13, RUN-16 | ITS-15, ITS-17 | DEC-17 |
| RUN-10 | Run incrementally from the Checkpoints | feature | 4 | APP-3, RUN-13, DEC-2 | SHIP-7 | DEC-2 |
| RUN-11 | Test the connection of a Source | feature | 1 | none | APP-6 | none |
| RUN-12 | Pick the value when two Facts compete | task | 2 | RUN-2, DEC-15 | ITS-15, ITS-17 | DEC-15 |
| RUN-13 | Append Observed facts and "present, no" in an Indexing Run | feature | 3 | RUN-3, RUN-6 | RUN-9, RUN-10, VCS-10 | none |
| RUN-14 | Rebuild at the end of an Indexing Run | feature | 3 | RUN-6, RUN-7 | VCS-10 | none |
| RUN-15 | Rebuild the Links and the Mentions | feature | 3 | RUN-7, RUN-8 | VCS-18, ITS-15, ITS-17 | none |
| RUN-16 | Add the skipped items, the totals and the token user to the types of core | task | 2 | DEC-17 | RUN-9, APP-10, VCS-19 | DEC-17 |
| RUN-17 | Show a failed Indexing Run in the state of each Source kind | feature | 2 | RUN-4 | none | none |
| STO-1 | Store the Indexing Runs, the Run leases and the run snapshots | feature | 1 | none | STO-2 | none |
| STO-2 | Append Facts, Commit stubs, Blobs and Checkpoints | feature | 3 | STO-1, RUN-1 | STO-3, STO-5, STO-8, APP-9 | DEC-3 |
| STO-3 | Write the projections of a Rebuild in chunks | feature | 4 | STO-2 | STO-4, STO-6, STO-7 | DEC-3 |
| STO-4 | Read the Current states, the Links and the Mentions | feature | 5 | STO-3, STO-5 | APP-2 | DEC-3 |
| STO-5 | List the keys of entities page by page | feature | 4 | STO-2 | STO-4 | DEC-3 |
| STO-6 | Store and read the projections of the domain area vcs | feature | 5 | STO-3, VCS-20 | VCS-17, VCS-18 | DEC-3, DEC-6 |
| STO-7 | Store the Source ids, the URLs and the configuration fingerprint | task | 5 | STO-3, DEC-9 | APP-5 | DEC-3, DEC-9 |
| STO-8 | Read the Facts of an entity | feature | 4 | STO-2 | none | DEC-3 |
| APP-1 | Load the Projects and their Sources from the configuration | feature | 2 | APP-7, DEC-10 | APP-2, APP-9 | DEC-10 |
| APP-2 | Serve the Legacy mount of the configured Projects from SQLite | task | 6 | APP-1, LEG-4, STO-4 | VCS-10 | DEC-3, DEC-10 |
| APP-3 | Start and follow a run with the command index | feature | 1 | none | RUN-10, APP-4, APP-9, APP-10 | none |
| APP-4 | Show the progress of the reading and of the Rebuild | feature | 2 | APP-3 | APP-6 | none |
| APP-5 | Check the configuration against the store at the start of app | feature | 9 | STO-7, VCS-18 | SHIP-5 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-9, DEC-10 |
| APP-6 | Add the commands rebuild and source test | feature | 3 | APP-4, DEC-11, RUN-11 | APP-11 | DEC-11 |
| APP-7 | Start an empty app with one command | task | 1 | none | APP-1, APP-8 | none |
| APP-8 | Build the container image and start it with docker compose | task | 2 | APP-7 | VCS-15 | none |
| APP-9 | Wire the command index with gix and SQLite | task | 4 | APP-1, APP-3, RUN-6, STO-2, VCS-2, VCS-3 | APP-11, VCS-10 | DEC-3, DEC-10 |
| APP-10 | Print the skipped items, the totals and the token user | feature | 3 | APP-3, RUN-16 | SHIP-8 | DEC-17 |
| APP-11 | Wire the commands rebuild and source test | task | 5 | APP-6, APP-9, RUN-7 | ITS-15, ITS-17 | DEC-3, DEC-10, DEC-11 |
| VCS-1 | Build gix and call it from Kotlin | task | 1 | none | VCS-2, VCS-3, VCS-5, VCS-15 | none |
| VCS-2 | List the Refs and test the connection | feature | 2 | VCS-1, VCS-14 | APP-9 | none |
| VCS-3 | Walk the Commits of a Ref | feature | 2 | VCS-1, VCS-14, LEG-2 | APP-9, VCS-4, VCS-19 | none |
| VCS-4 | Read the File changes and the Blobs | feature | 3 | VCS-3, DEC-4 | VCS-17, VCS-18 | DEC-4 |
| VCS-5 | Compute the diff hunks of two Blobs | feature | 2 | VCS-1 | VCS-18 | none |
| VCS-6 | Derive the git Accounts | feature | 2 | LEG-2 | VCS-17 | none |
| VCS-7 | Compute the Reachable Commits | feature | 2 | LEG-2 | VCS-17 | none |
| VCS-8 | Compute the diff hunks and the line counts of a File change | feature | 2 | DEC-4 | VCS-18 | DEC-4 |
| VCS-9 | Compute the Ownership of a File change | feature | 1 | none | VCS-18 | none |
| VCS-10 | Answer three queries from an indexed git repository | feature | 7 | APP-2, APP-9, LEG-6, RUN-13, RUN-14 | VCS-17, VCS-18, ITS-15, ITS-17, SHIP-2 | DEC-3, DEC-10 |
| VCS-13 | Measure goal G13 on the benchmark repository | task | 9 | VCS-18 | SHIP-7 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-10 |
| VCS-14 | Generate the fixture repositories | task | 1 | none | VCS-2, VCS-3 | none |
| VCS-15 | Ship the native library for every platform | task | 3 | VCS-1, APP-8 | SHIP-2 | none |
| VCS-16 | Compute the Files at the head of a Branch | feature | 2 | DEC-4 | VCS-17 | DEC-4 |
| VCS-17 | Rebuild the git Accounts, the Reachable Commits and the Files at a head | feature | 8 | VCS-10, STO-6, VCS-4, VCS-6, VCS-7, VCS-16 | LEG-17 | DEC-3, DEC-4, DEC-6, DEC-10 |
| VCS-18 | Rebuild the diff hunks, the line counts and the Ownership | feature | 8 | RUN-15, STO-6, VCS-10, VCS-4, VCS-5, VCS-8, VCS-9, SET-3, DEC-5 | LEG-17, APP-5, VCS-13 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-10 |
| VCS-19 | Report the total and the skipped Commits of git | feature | 3 | VCS-3, RUN-16 | SHIP-8 | DEC-17 |
| VCS-20 | Add the read port of the vcs projections to core | task | 2 | DEC-6 | LEG-11, LEG-12, STO-6 | DEC-6 |
| ITS-1 | Read an HTTP API with pages, rate limits and retries | task | 1 | none | ITS-2, ITS-7 | none |
| ITS-2 | Log in to GitHub and test the connection | feature | 2 | ITS-1 | ITS-3, CIS-1 | none |
| ITS-3 | Read the Issues, Labels and Accounts of GitHub | feature | 3 | ITS-2, ITS-16, LEG-2 | ITS-4, ITS-5, ITS-6 | none |
| ITS-4 | Read the Provider events of GitHub | feature | 4 | ITS-3 | ITS-15 | none |
| ITS-5 | Read the Change Requests of GitHub | feature | 4 | ITS-3 | ITS-15 | none |
| ITS-6 | Read the Notes of GitHub | feature | 4 | ITS-3 | ITS-15 | none |
| ITS-7 | Log in to GitLab and test the connection | feature | 2 | ITS-1 | ITS-8, CIS-2 | none |
| ITS-8 | Read the Issues, Labels and Accounts of GitLab | feature | 3 | ITS-7, ITS-16, LEG-2 | ITS-10 | none |
| ITS-9 | Read the Provider events of GitLab | feature | 5 | ITS-10, SET-2 | ITS-17 | none |
| ITS-10 | Read the Change Requests of GitLab | feature | 4 | ITS-8 | ITS-9, ITS-11 | none |
| ITS-11 | Read the Notes and System Notes of GitLab | feature | 5 | ITS-10, SET-2 | ITS-17 | none |
| ITS-12 | Find the Mentions in the texts of GitHub and GitLab | feature | 1 | none | ITS-15, ITS-17 | none |
| ITS-15 | Index the ITS Source of GitHub end to end | feature | 8 | ITS-4, ITS-5, ITS-6, ITS-12, RUN-5, RUN-9, RUN-12, RUN-15, APP-11, VCS-10, SET-2 | LEG-18, CIS-4 | DEC-3, DEC-8, DEC-10, DEC-11, DEC-15, DEC-17 |
| ITS-16 | Write the contract suites of ItsSource and CiSource | task | 1 | none | ITS-3, ITS-8, CIS-1, CIS-2 | none |
| ITS-17 | Index the ITS Source of GitLab end to end | feature | 8 | ITS-9, ITS-11, ITS-12, RUN-5, RUN-9, RUN-12, RUN-15, APP-11, VCS-10 | LEG-18, CIS-4 | DEC-3, DEC-8, DEC-10, DEC-11, DEC-15, DEC-17 |
| CIS-1 | Read the Pipeline Runs and Pipeline Jobs of GitHub | feature | 3 | ITS-2, ITS-16, LEG-2, DEC-12 | CIS-4 | DEC-12 |
| CIS-2 | Read the Pipeline Runs and Pipeline Jobs of GitLab | feature | 3 | ITS-7, ITS-16, LEG-2, DEC-12 | CIS-4 | DEC-12 |
| CIS-4 | Index the CI Sources of GitHub and GitLab end to end | feature | 9 | CIS-1, CIS-2, ITS-15, ITS-17 | LEG-19, SHIP-8 | DEC-3, DEC-8, DEC-10, DEC-11, DEC-12, DEC-15, DEC-17 |
| SHIP-2 | Start a complete installation with docker compose | feature | 8 | VCS-10, VCS-15, LEG-10, LEG-16, DEC-16 | SHIP-5 | DEC-3, DEC-10, DEC-13, DEC-16 |
| SHIP-3 | Show every visualization on the Legacy mount | task | 12 | LEG-16, LEG-19 | SHIP-7 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-7, DEC-8, DEC-10, DEC-11, DEC-12, DEC-13, DEC-15, DEC-17 |
| SHIP-4 | List the consumers of the old backend | task | 1 | none | SHIP-5 | none |
| SHIP-5 | Write the docs of the Operator | task | 12 | SHIP-2, SHIP-4, APP-5, LEG-19 | SHIP-6 | DEC-3, DEC-4, DEC-5, DEC-6, DEC-7, DEC-8, DEC-9, DEC-10, DEC-11, DEC-12, DEC-13, DEC-15, DEC-16, DEC-17 |
| SHIP-6 | Publish the release v1.0 | task | 14 | SHIP-5, SHIP-7, SET-4, DEC-1, DEC-14 | none | DEC-1, DEC-2, DEC-3, DEC-4, DEC-5, DEC-6, DEC-7, DEC-8, DEC-9, DEC-10, DEC-11, DEC-12, DEC-13, DEC-14, DEC-15, DEC-16, DEC-17 |
| SHIP-7 | Prove the three conditions of v1.0 | task | 13 | SHIP-3, SHIP-8, VCS-13, RUN-10 | SHIP-6 | DEC-2, DEC-3, DEC-4, DEC-5, DEC-6, DEC-7, DEC-8, DEC-10, DEC-11, DEC-12, DEC-13, DEC-15, DEC-17 |
| SHIP-8 | Compare the stored data with the Source | task | 10 | VCS-19, APP-10, CIS-4 | SHIP-7 | DEC-3, DEC-8, DEC-10, DEC-11, DEC-12, DEC-15, DEC-17 |

## Contradictions and gaps found while drafting

The drafts changed no code. Each row is owned by the issue in the last column. The rule for settings is no row any more: since 2026-11-30 it is in `docs/architecture/modules.md`, section "Configuration properties", and every module README links it.

| # | Finding | Issue |
|---|---|---|
| 1 | `vision.md` C2 puts incremental runs into v1.0; `vision.md` C17 and `roadmap.md` do not. | DEC-2 |
| 2 | Constraint C4 demands identical answers for fields that cannot be identical, among them every generated `id` and the link between a git user and an account, which the old backend guesses from the names. 14 rows, from reading the old code. | DEC-7 |
| 3 | Step R2 demands that every query of `commits.ts` passes, and `getCommitsWithBuilds` reads the CI data of step R4. | DEC-7, row 14 |
| 4 | No read port returns the Ownership, the diff hunks, the line counts, the Reachable Commits or the Files of a Branch, and a list has no order by author date and no total. | DEC-6, VCS-20 |
| 5 | No batch, no Run summary and no port can carry a skipped item, a total for each kind, or the token user (goal G4). | DEC-17, RUN-16 |
| 6 | No port stores the configuration fingerprint, the stored Source ids or the URLs, which `use-cases.md` and `project.md` require. | DEC-9 |
| 7 | `Project` in `core` has no Ref selection, and the 23 queries read attributes that the entity classes lack. | APP-1, LEG-2, LEG-3 |
| 8 | Without a token, GitLab answers HTTP 401 for Notes (REST), label events and state events, so row R4 fails for ITS-9 until SET-2 is done. | SET-2 |
| 9 | `modules.md` forbids a config class before the property namespace and the meaning of a profile are settled, so every issue with a config class waits for DEC-10: APP-1, VCS-18 and SHIP-2. | DEC-10 |
| 10 | CIS-1 and CIS-2 build the `CiSource` of GitHub and of GitLab, and neither names the `testConnection` that the port requires. VCS-2, ITS-2 and ITS-7 build the `testConnection` of the git, GitHub ITS and GitLab ITS indexers, so no issue proves what `source test` answers for a CI Source. Found on 2026-12-10 for RUN-11. | CIS-1, CIS-2 |
| 11 | `driving/cli/README.md` records `index [--project <id>]`, `rebuild [--project <id>]` and `source test <source-id>` as a decision of the Product Owner of 2026-12-02. DEC-11 recommends `index <project>`, `rebuild <project>` and `source test <project> <source>`, and APP-3, APP-6, APP-9, APP-11, VCS-10 and SHIP-2 use that form. `TestSource` needs the Project id and the Source id, and no doc decides whether a Source id is unique across Projects, so `source test <source-id>` may not name one Source. Found on 2026-12-10 for RUN-11. | DEC-11 |

## Not in v1.0

No issue exists for: the Legacy export (v1.1), GitLab archives (v1.2), the `mcp` and `web` mounts, the designed query contract, OAuth and Readers, Pseudonymization, the Index window and the Reset, Truncated history and Baseline facts, PostgreSQL, the read-only ArangoDB store, Neo4j, Jira, Sonar, Test results, Milestones, Sprints, the Status category, time logs, the merge conflict state, Attribute mappings of the Operator, Person merging, automatic clone and pull, and the anti-sleep command. `roadmap.md` and constraint C2 own the list. "Automatic clone and pull" and "Anti-sleep command" have no release in `roadmap.md`; DEC-16 recommends after v1.0.
