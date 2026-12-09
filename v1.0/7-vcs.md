Drafts of the epic "Step R2: git" and its issues, rewritten on 2026-12-02. Format: [`index.md`](./index.md), section "How to enter the issues".

---

# [Epic] Step R2: git

The new backend reads, stores and computes the git data that the Legacy mount serves (step R2 of `roadmap.md`). The functions of the projections live in `core` with unit tests, and VCS-17 and VCS-18 join them to the Rebuild.

## Done when

- [ ] `index` stores the git data of both parity repositories, and the 14 git queries pass their parity tests.
- [ ] Goal G13 is measured on the benchmark repository, and the Product Owner has decided what follows when the run misses goal G13.
- [ ] The Run summary of both repositories reports no difference between the total of git and the stored Commits.

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: VCS-1 to VCS-10 and VCS-13 to VCS-20. The keys VCS-11 and VCS-12 are no longer used. The epic blocks no issue.

---

# VCS-1: Build gix and call it from Kotlin

The git indexer reads repositories with gix, a Rust library, through UniFFI. `indexer/git/gix` is still empty. Every later git issue needs a build that works on the machines of the team and in CI.

## Done when

- [ ] `./mvnw -pl indexer/git/gix -am verify` builds the Rust library and runs a Kotlin test that reads the hash of `HEAD` through gix.
- [ ] CI builds the library on `ubuntu-latest`, and a contributor builds it on macOS aarch64.
- [ ] Without a Rust toolchain, `./mvnw verify` skips the library with a warning that names the toolchain, and CI fails when it skips.
- [ ] The versions of gix, UniFFI and the Rust toolchain are pinned, and Renovate updates them.
- [ ] A panic in Rust becomes a Kotlin exception and does not end the JVM.

## Not included

- The other platforms and the container image (VCS-15)
- Reading Commits

## Start here

- The module `ffi` of the Kotlin attempt (`INSO-World/Binocular`, branch `feature/424`), a candidate under constraint C15

---

To enter. Parent: "Step R2: git". Label: `task`. Milestone: `v1.0`. Blocked by: none.

---

# VCS-2: List the Refs and test the connection

A run walks each Branch and each Tag from its head, so the git indexer must list the Refs. An Operator also tests the connection before a long run. `CONTEXT.md` defines a Branch as a Ref below `refs/heads/`.

## Done when

- [ ] `refs` returns each Branch and each Tag with the Commit that the Ref points at.
- [ ] An annotated Tag points at the Commit behind the tag object.
- [ ] A Branch and a Tag with one name are two Refs.
- [ ] `refs` returns an empty list for a repository without a Commit.
- [ ] `testConnection` returns success for a repository, and Unavailable for a path without a repository.

## Not included

- The clone that the Operator provides (DEC-16)
- The Ref selection (APP-1)

## Start here

- `ports.md`, row `VcsSource`

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: VCS-1, VCS-14.

---

# VCS-3: Walk the Commits of a Ref

The Walk reads the Commits of a Ref as Facts, from the head down to the Checkpoint. Every git answer of the Legacy mount starts here. The Walk takes the head as a parameter, so it does not need VCS-2.

## Done when

- [ ] Each Commit gives the Facts of `facts-by-example.md`: Reported, from the committer date, with the hash as the Provider's own id.
- [ ] Each point in time is cut to milliseconds, and a UTC offset such as `+05:30` stays.
- [ ] The Walk returns each Commit once, from the head to the Checkpoint or to a root Commit.
- [ ] After a force-push, the Walk returns each Commit that the head reaches and the Checkpoint does not reach.
- [ ] The Walk of 100,000 generated Commits stays below 512 MB of heap.

## Not included

- File changes (VCS-4)
- Skipped items and the total (VCS-19)
- Commit stubs, which only a dated Index window needs

## Start here

- `indexer/git/gix/docs/facts-by-example.md`
- `vcs.md`, points 6 and 7

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: VCS-1, VCS-14, LEG-2. First comment:

> Points of the first draft:
>
> - The Facts of a Commit are the message, the author name, email, date and UTC offset, the four committer attributes, and the parent Commits in the order of git.
> - The Walk stores a message that is not UTF-8, and an empty message.
> - The Walk handles a merge Commit and two root Commits.
> - The number of Commits equals `git rev-list --count <ref>` for each Ref of the fixture repository.

---

# VCS-4: Read the File changes and the Blobs

The Legacy mount shows the files of each Commit, and the diff hunks and the Ownership need the content of each Blob.

## Done when

- [ ] Each File change holds the old path, the new path, the kind of change, the old Blob, the new Blob and the rename setting.
- [ ] An added, a modified and a deleted file, an exact rename and a rename with an edit each give the right File change.
- [ ] A root Commit adds each of its files, and a merge Commit follows DEC-4.
- [ ] Each batch carries the content of each Blob that its File changes name, once, equal to the content in the repository.
- [ ] The Walk reads each special file of the first comment without an error.

## Not included

- The Links "changed in" and "renamed to" (RUN-8)
- Diff hunks (VCS-8)
- The content of Git LFS

## Start here

- `vcs.md`, points 1 to 4
- ADR 0002, amendment "Blob content and Cancellation"

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: VCS-3, DEC-4. First comment:

> Special files: a binary file, an empty file, a file without a final line break, a symbolic link, a submodule, a mode change without a change of the content, and a path that is not UTF-8.

---

# VCS-5: Compute the diff hunks of two Blobs

The diff hunks give the statistics of a File change and carry the Ownership forward. `DiffEngine` computes the hunks with gix, for the algorithms `histogram` and `myers`. A wrong hunk makes the Ownership wrong for every later Commit of the file.

## Done when

- [ ] For both algorithms, the hunks equal the hunk headers of `git diff --unified=0 --diff-algorithm=<algorithm>` for a recorded list of Blob pairs.
- [ ] The hunks also equal `git diff` for an empty Blob, two equal Blobs, CRLF, a missing final line break and a line of 1 MB.
- [ ] A property test compares 1,000 generated pairs with `git diff`.

## Not included

- A binary Blob (DEC-4)
- The Ownership (VCS-18)

## Start here

- `ports.md`, row `DiffEngine`

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: VCS-1.

---

# VCS-6: Derive the git Accounts

The old backend lists one user for each `gitSignature`, and the Legacy mount needs a git Account for each Commit author. The computation is a function over the author Facts of the Commits. VCS-17 calls the function in the Rebuild.

## Done when

- [ ] `core` links each Commit to the git Account of its author, for each Author matching strategy.
- [ ] `Alice <>` gives the key `alice <>`, and an author without a name and an email gives the key `<>`.
- [ ] A git Account holds the name and the email of its latest Commit.
- [ ] `accounts.md` names the entities that a git Account reads. Agree on this text before you write the code.

## Not included

- The Rebuild after a change of the Author matching strategy (VCS-17)
- Person merging (non-goal N5), and `.mailmap`

## Start here

- `accounts.md`, points 2 and 3, with the example of point 3
- ADR 0002, amendment "git author without an email"

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-2. First comment:

> Proposal for `accounts.md`: a git Account reads the author Facts of its Commits.

---

# VCS-7: Compute the Reachable Commits

A force-push leaves Commits that no Ref reaches any more, and the Legacy mount must not show them (constraint C17). The computation is a function over the latest Ref Facts and the parent Commits. VCS-17 calls the function in the Rebuild.

## Done when

- [ ] A Commit is a Reachable Commit when the head of a Ref of the Ref selection reaches the Commit through the parents.
- [ ] The force-push example and the rows 1 to 3 of `vcs.md`, section "A Commit that no VCS Source holds", give their results.
- [ ] A line of 1,000,000 Commits ends without a `StackOverflowError`.
- [ ] `vcs.md` names the entities that a Reachable Commit reads. Agree on this text before you write the code.

## Not included

- The shape of the Ref selection (DEC-10). The function takes the Ref selection as a parameter.
- The Files at a head (VCS-16)
- The Rebuild (VCS-17)

## Start here

- `vcs.md`, section "Ref and Reachable Commit"

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-2. First comment:

> Proposal for `vcs.md`: a Reachable Commit reads the latest Ref Facts and the parents. A moved Ref then recomputes every Commit that the old or the new head reaches.

---

# VCS-8: Compute the diff hunks and the line counts of a File change

The 23 queries read `hunks`, the `stats` of a file and of a Commit, `lineCount` and `maxLength`. The function computes these values from the two Blobs of a File change through `DiffEngine`, and the tests use a fake `DiffEngine`. VCS-18 calls the function in the Rebuild.

## Done when

- [ ] For an added, a modified, a deleted and a renamed file, the function gives the diff hunks of `DiffEngine`.
- [ ] The function gives the added lines, the deleted lines and the line count of the new Blob.
- [ ] A binary File change has no diff hunks and no line count (DEC-4).
- [ ] `vcs.md` names the entities that the diff hunks read. Agree on this text before you write the code.

## Not included

- The Rebuild and the comparison with git (VCS-18)

## Start here

- `vcs.md`, point 5

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: DEC-4. First comment:

> Proposal for `vcs.md`: the diff hunks read the two Blobs of the File change.

---

# VCS-9: Compute the Ownership of a File change

Ownership shows which Commit last changed each line of a file. Compute it from the previous Ownership and the diff hunks, without a call to `git blame`.

## Done when

- [ ] The function works for added, modified and deleted files, and for empty files.
- [ ] A rename keeps the Commit of each line.
- [ ] The line ranges have no gap and no overlap.
- [ ] The result equals `git blame -p` on recorded examples. Record them with the `myers` algorithm.
- [ ] `vcs.md` names the entities that the Ownership reads. Agree on this text before you write the code.

## Not included

- The Rebuild, and the comparison on whole repositories

## Start here

- `vcs.md`, points 3 and 8
- Constraint C12 in `vision.md`

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: none. The open question about the blame of gix stays in constraint C12. First comment:

> Proposal for `vcs.md`: the Ownership of a File change reads the Ownership of the previous File change of the file. A touched File change then recomputes every later File change of the file.

---

# VCS-10: Answer three queries from an indexed git repository

The first end-to-end slice proves that every layer works together: a git repository, `index`, SQLite, the Rebuild, the read ports and an answer at `/graphQl`. The Product Owner decided on 2026-11-30 that the slice comes first. This issue joins the paths of APP-9 and APP-2.

## Done when

- [ ] `index <project>` stores the Commits of the fixture repository, and `serve` answers `getAllShort`, `getDateOfFirstCommit` and `getDateOfLastCommit`.
- [ ] The answers equal `git log --all --format='%H %aI %s'` of the fixture repository.
- [ ] A second `index` over the unchanged repository appends no Fact, and the answers stay equal.
- [ ] After a process dies during `index`, the next `index` continues from the store.

## Not included

- The files, the statistics and the users of a Commit
- The Reachable Commits (LEG-11) and the parity tests (LEG-17)

## Start here

- `roadmap.md`, section "Releases"
- Point F2 of the definition of done: the test runs in `app`

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: APP-2, APP-9, LEG-6, RUN-13, RUN-14.

---

# VCS-13: Measure goal G13 on the benchmark repository

Goal G13 limits the VCS Indexing Run, the Ownership included, to 33 min. That is one tenth of the 5 h 30 min of the old backend. The size of a chunk of the Rebuild also waits for this measurement.

## Done when

- [ ] One command runs `index` with the VCS Source on an empty store, and prints the values of the first comment.
- [ ] `docs/research` holds the result of three runs, with the date, the commit and the machine.
- [ ] `indexing.md` states the size of a chunk, so that the longest chunk ends within 2 min on the benchmark machine.
- [ ] The Product Owner has decided what follows when the median of the three runs exceeds 33 min.

## Not included

- An optimization (non-goal N14)

## Start here

- `indexing.md`, rule 4

---

To enter. Parent: "Step R2: git". Label: `task`. Milestone: `v1.0`. Blocked by: VCS-18. First comment:

> The command prints the duration of the reading and of the Rebuild, the number of Commits, Facts and Blobs, the size of the store file and the peak resident memory. It runs on the machine and the repository of SET-3.

---

# VCS-14: Generate the fixture repositories

The git tests need a repository that is identical on every computer. A real repository does not have all the special cases.

## Done when

- [ ] `core-testkit` generates a bare repository with fixed hashes and all the cases below.
- [ ] A second function generates a given number of linear Commits, such as 100,000.
- [ ] A third function moves a Branch as a force-push does.
- [ ] The git configuration of the developer does not change the result.
- [ ] No name or email belongs to a real person.

**Cases**

- Refs: two Branches, a lightweight and an annotated Tag, a Branch and a Tag with one name
- History: a merge Commit, two root Commits
- Renames: an exact rename, a rename with an edit
- Files: deleted, empty, binary, without a final line break, a symbolic link, a mode change
- Commits: no author email, author date after committer date, UTC offset `+05:30`, an empty message, a message that is not UTF-8

---

To enter. Parent: "Step R2: git". Label: `task`. Milestone: `v1.0`. Blocked by: none.

---

# VCS-15: Ship the native library for every platform

An Operator and a container need the gix library for their own platform, without a Rust toolchain. VCS-1 builds the library only on the machine of the contributor and on `ubuntu-latest`.

## Done when

- [ ] CI builds the library for linux x86_64, linux aarch64, macOS aarch64 and windows x86_64.
- [ ] The jar of `app` holds the library of each of the four platforms.
- [ ] The test of VCS-1 that reads the hash of `HEAD` passes on each of the four platforms.
- [ ] The `Dockerfile` of APP-8 builds the library in a stage of its own.

## Not included

- Publishing the jar and the image (SHIP-6)

---

To enter. Parent: "Step R2: git". Label: `task`. Milestone: `v1.0`. Blocked by: VCS-1, APP-8.

---

# VCS-16: Compute the Files at the head of a Branch

`files.ts` reads the files of a Branch. The Files at a head follow from the File changes along the Commits, and DEC-4 decides the File changes of a merge Commit. VCS-17 calls the function in the Rebuild.

## Done when

- [ ] The function gives the Files at a head for an added, a modified, a deleted and a renamed file, and for a merge Commit.
- [ ] For recorded outputs of `git diff-tree` and `git ls-tree -r --name-only`, the function gives the files of `git ls-tree`.
- [ ] A line of 1,000,000 Commits ends without a `StackOverflowError`.
- [ ] `vcs.md` names the entities that the Files at a head read. Agree on this text before you write the code.

## Not included

- The Rebuild (VCS-17)

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: DEC-4. First comment:

> Proposal for `vcs.md`: the Files at a head read the File changes of the Commits that the head reaches.

---

# VCS-17: Rebuild the git Accounts, the Reachable Commits and the Files at a head

The functions of VCS-6, VCS-7 and VCS-16 must run in the Rebuild and reach the store. This issue joins the three functions to the Rebuild of RUN-7, and proves them on the fixture repository.

## Done when

- [ ] The Rebuild writes the three projections of each entity of a chunk.
- [ ] A moved Ref changes the Reachable Commits in the next Rebuild, without a Fact about a Commit.
- [ ] A change of the Author matching strategy rebuilds every git Account and appends no Fact.
- [ ] The Files at the head of each Branch of the fixture repository equal `git ls-tree -r --name-only <ref>`.
- [ ] A Rebuild of the touched entities gives the projections of a Rebuild of every entity.

## Start here

- `indexing.md`, section "Rebuild"

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: VCS-10, STO-6, VCS-4, VCS-6, VCS-7, VCS-16.

---

# VCS-18: Rebuild the diff hunks, the line counts and the Ownership

The functions of VCS-5, VCS-8 and VCS-9 must run in the Rebuild and reach the store. Their results must equal git on real repositories (constraint C12). The diff algorithm is the first setting that only this feature uses, so this issue adds its config class.

## Done when

- [ ] The Rebuild writes the diff hunks, the line counts and the Ownership of each File change of a chunk.
- [ ] A config class binds the diff algorithm, with the default of DEC-5.
- [ ] The added and deleted lines of each Commit of the fixture repository equal `git show --numstat --first-parent`.
- [ ] With `myers`, the Ownership of the fixture and parity repositories equals `git blame -p`, except the accepted differences of DEC-5.
- [ ] A change of the diff algorithm rebuilds the diff hunks and the Ownership without an Indexing Run.

## Start here

- `vcs.md`, points 5 and 8
- `indexing.md`, section "Rebuild", row 6

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: RUN-15, STO-6, VCS-10, VCS-4, VCS-5, VCS-8, VCS-9, SET-3, DEC-5. RUN-15 gives the Links "renamed to" that the Ownership follows. First comment:

> The comparison with `git blame -p` lists each difference with its cause.

---

# VCS-19: Report the total and the skipped Commits of git

The Run summary compares the stored Commits with the total of git, and names each item that the run skipped (goal G4). The git indexer fills the types of DEC-17 that RUN-16 adds.

## Done when

- [ ] The total of a Ref equals `git rev-list --count <ref>` for each Ref of the fixture repository.
- [ ] An unreadable Commit is a skipped item with a reason, and the Walk goes on.
- [ ] An unreadable Blob is a skipped item with a reason, and the Walk goes on.

## Not included

- The comparison in the Run summary (RUN-9)

---

To enter. Parent: "Step R2: git". Label: `feature`. Milestone: `v1.0`. Blocked by: VCS-3, RUN-16.

---

# VCS-20: Add the read port of the vcs projections to core

The Legacy mount (LEG-11, LEG-12) and the SQLite store (STO-6) both use the read port of DEC-6. When the interface comes first, the two sides do not depend on each other. DEC-6 changes only docs.

## Done when

- [ ] `core` holds the read port of DEC-6 and each type that the port returns.
- [ ] Each new type rejects a value that breaks its invariants.
- [ ] `ProjectionChunk` carries the projections of `vcs`.
- [ ] `core-testkit` holds the contract class of the port without a test method, as for the other ports of the skeleton.
- [ ] The diagrams of `docs/architecture/` show the port.

## Not included

- The storage (STO-6), the computation (VCS-7, VCS-8, VCS-9, VCS-16) and the answers (LEG-11, LEG-12)

---

To enter. Parent: "Step R2: git". Label: `task`. Milestone: `v1.0`. Blocked by: DEC-6.
