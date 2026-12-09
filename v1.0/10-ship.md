Drafts of the epic "Ship v1.0" and its issues, rewritten on 2026-12-02. Format: [`index.md`](./index.md), section "How to enter the issues".

---

# [Epic] Ship v1.0

`binocular-frontend-new` runs on the new backend, and the Operator can switch the old backend off. Only the demo page, the export dialog and the ArangoDB databases of Sources that no longer exist still need the old backend.

## Done when

- [ ] The three conditions of constraint C4 hold.
- [ ] One `docker compose up` starts a complete installation (goal G8).
- [ ] A person who did not work on v1.0 installs v1.0, indexes a Project and opens `binocular-frontend-new` with the docs alone.

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: SHIP-2 to SHIP-8. The key SHIP-1 is no longer used. The epic blocks no issue.

---

# SHIP-2: Start a complete installation with docker compose

Goal G8 asks for one command that starts the backend and `binocular-frontend-new`. The installation of v1.0 is local and does not go online (decision 5b of the concept review of 2026-11-23).

## Done when

- [ ] `docker compose up` starts the backend, `binocular-frontend-new` and a reverse proxy on one origin, and the Playwright test of LEG-16 passes against the proxy.
- [ ] The reverse proxy publishes its port only on `127.0.0.1` by default, and the port of the backend stays private.
- [ ] `docker compose run backend index <project>` indexes while `serve` runs, and the Legacy mount shows the new data without a restart.
- [ ] The store file and the clones lie in volumes, and survive `docker compose down`.
- [ ] Every container runs without root, and no image and no file holds a token.

## Not included

- The clone that the Operator provides (DEC-16)
- A public installation, and a scheduler (non-goal N6)

---

To enter. Parent: "Ship v1.0". Label: `feature`. Milestone: `v1.0`. Blocked by: VCS-10, VCS-15, LEG-10, LEG-16, DEC-16. First comment:

> Points of the first draft:
>
> - The `Dockerfile` of APP-8 gains a stage that builds `binocular-frontend-new` at the pinned commit with Node.js. The `compose.yml` of APP-8 gains the services.
> - The README says that an Operator who sets another address leaves the scope of v1.0 and must put a login in front.
> - A config class in `driving/legacy` binds the default Project, with its metadata entry. `app` passes the Projects and the default Project to the Legacy mount.
> - `app` warns at the start about a Project that the Legacy mount does not serve (constraint C11).

---

# SHIP-3: Show every visualization on the Legacy mount

Constraint C4 requires that every visualization of `binocular-frontend-new` works on the new backend. Today every Playwright test of the frontend uses the Mock Data plugin, so the backend project adds the tests (non-goal N8).

## Done when

- [ ] For each visualization, one Playwright test selects the `binocularBackend` data plugin and opens the visualization.
- [ ] Each test sees at least one drawn data element and no error in the browser console.
- [ ] The tests run on both parity repositories.
- [ ] No production code of `binocular-frontend-new` changes.

## Not included

- A visualization that the maintainers add after the pinned commit

## Start here

- DEC-13: where the tests live, and whether the 3 example visualizations get a test

---

To enter. Parent: "Ship v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: LEG-16, LEG-19. First comment:

> `pluginRegistry.ts` at `33b4fa97d` registers 22 visualizations. Besides the 3 examples: Changes, Builds, Issues, MergeRequests, TimeSpent, IssuesTimeline, RepositoryStats, CodeOwnership, FileChanges, CommitByFile, CollaborationVisualization, KnowledgeRadar, CodeExpertise, RepositoryActivity, Burndown, CodeHotspots, SumCommits, ChangeFrequency and IssueLabels.

---

# SHIP-4: List the consumers of the old backend

The Operator can switch the old backend off only when no program still needs it. The owner of each such program must know the date in time.

## Done when

- [ ] A list in `docs/project/` names each program that calls `/graphQl`, `/api/db-export` or `/wsapi` of the old backend.
- [ ] The list includes theses, scripts and the workflows `build-offline.yml` and `mine-and-host.yml`.
- [ ] Each entry names its owner, and what happens to the program when the old backend stops.
- [ ] Each owner knows the planned date.

## Not included

- Changing a consumer

## Start here

- `roadmap.md`, section "Before the first release"

---

To enter. Parent: "Ship v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: none. Assignee: the Product Owner.

---

# SHIP-5: Write the docs of the Operator

Each feature documents its own part (points F5 and I6 of the definition of done). An Operator needs one path from an empty machine to an open `binocular-frontend-new`.

## Done when

- [ ] One page in `docs/` leads through the steps below.
- [ ] The page names the limits of v1.0 for an Operator: no authentication, real names, deletions only in a full run, one Source per Source kind.
- [ ] The page says how the Operator switches the old backend off, and what still needs the old backend.
- [ ] A person or an agent with a fresh context follows the page alone, and each reported gap is fixed.
- [ ] The root `README.md` links the page.

**Steps:** install, clone, configure a Project, create the access tokens with their permissions, test the Sources, index, open, update with cron, back up the store file, upgrade.

## Not included

- Docs of a consumer

---

To enter. Parent: "Ship v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: SHIP-2, SHIP-4, APP-5, LEG-19.

---

# SHIP-6: Publish the release v1.0

An Operator installs a published version, and goal G8 needs a container image. `engineering-practices.md`, section "Versioning and releases", sets SemVer and asks for release automation.

## Done when

- [ ] A human starts one GitHub workflow that builds `app.jar` and the container image from a tag on `main`, for linux x86_64 and aarch64.
- [ ] The workflow publishes both with checksums, and fails when the tag and the version of the root `pom.xml` differ.
- [ ] `compose.yml` uses the published image with its version.
- [ ] `engineering-practices.md` describes the release, and constraint C13 names the version from which the Fact format is frozen.
- [ ] The release notes list the accepted differences and the known limits.

## Not included

- A package in a Maven repository

---

To enter. Parent: "Ship v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: SHIP-5, SHIP-7, SET-4, DEC-1, DEC-14. From v1.0 on, the Fact format is frozen (constraint C13).

---

# SHIP-7: Prove the three conditions of v1.0

Constraint C4 states when v1.0 is done: the 23 parity tests pass, every visualization shows on the Legacy mount, and goal G13 holds. This issue checks the three conditions on the release candidate.

## Done when

- [ ] The 23 parity tests and the Playwright tests pass on both parity repositories at the release candidate.
- [ ] The median of three runs on the benchmark repository meets goal G13, or the decision of VCS-13 is recorded.
- [ ] The comparison of SHIP-8 finds no missing item without an entry in the Run summary.
- [ ] Each accepted difference has a reason, and the Product Owner has accepted the list.

---

To enter. Parent: "Ship v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: SHIP-3, SHIP-8, VCS-13, RUN-10. RUN-10 gives the incremental runs of the release candidate.

---

# SHIP-8: Compare the stored data with the Source

A parity test cannot find an item that both backends lose. A test that reads the Source without the indexers finds such an item, so the Source decides every accepted difference.

## Done when

- [ ] A test reads the Source with git, `gh api` and `curl`, without the indexers.
- [ ] The test compares the keys of the Commits, Issues, Change Requests, Notes, Pipeline Runs and Pipeline Jobs with the store.
- [ ] The test reports each missing item that has no entry in the Run summary.
- [ ] The test finds an item that was deleted from the store on purpose.

## Not included

- The run on the release candidate (SHIP-7)

## Start here

- `vision.md`, section "Anti-goal"

---

To enter. Parent: "Ship v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: VCS-19, APP-10, CIS-4. New issue: split from the old SHIP-7, which had two results. It blocks SHIP-7.
