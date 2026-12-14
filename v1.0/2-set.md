Drafts of the epic "Project setup for v1.0" and its issues, rewritten on 2026-12-02. Format: [`index.md`](index), section "How to enter the issues".

---

# [Epic] Project setup for v1.0

The first features of v1.0 need test repositories, chosen parity repositories and docs without stale statements. This epic holds that setup work.

## Done when

- [ ] Each sub-issue is closed.

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: SET-2, SET-3 and SET-4. The keys SET-1 and SET-5 are no longer used. The old issues and pull requests below are those of `uberroot4/binocular-backend-new`, the repository of the docs and the stubs before INSO-World/Minocular. Nobody works in it any more, so nobody enters, changes or closes an issue there: INSO-World/Minocular is its current version. INSO-World/Minocular started on 2026-11-27 with its own numbers, so its #10 and #17 name other items, and the wiki does not link the old repository. `uberroot4/binocular-backend-new` is not `binocular-backend-new` of INSO-World/Binocular, the Kotlin attempt that was aborted. Where the work of each old issue is now (2026-12-14):

| Old issue | Where its work is now |
|---|---|
| 17 "Make develop and main PR-only" | The move to `INSO-World` is done. INSO-World/Minocular has the rulesets of `develop` and `main` with their required checks, the labels `epic`, `decision-needed`, `feature` and `task`, and the milestone `v1.0`, which replaces the milestones "M0–M5". The issue templates and `CODEOWNERS` do not exist yet; `kickoff.md`, Phase 5, holds them. Of the follow-up issues, A and B are done (pull request 23), C is SET-2 and D is DEC-2. |
| 20 "Define `core`-stub" | Done by the pull requests 25, 26 and 27. The part on `application.yaml` is APP-7, the rule for `META-INF/` is decided in `modules.md`, section "Configuration properties" (2026-11-30), and the rest is DEC-10 and DEC-16. |
| 10 "Open Todos" | "undecided/open in issues gießen" is the epic "Decisions that block v1.0". "Final check für die docs" is SET-4. "Check which skills can be taken from the pics project" has no issue in INSO-World/Minocular. |

---

# SET-2: Create the test repositories on GitHub and GitLab

The live tests of the GitHub and GitLab indexers need a repository with known content. Test accounts create the content, so no real person appears in a test. Without a token, GitLab rejects some requests for Notes and events.

## Done when

- [ ] A GitHub repository and a GitLab project exist, and `engineering-practices.md` names both URLs.
- [ ] Only test accounts create content.
- [ ] The content holds each case below, and a read-only request shows each case.
- [ ] Each contributor reads with an own access token, and the repository holds no token.

**Cases** (point I3 of the definition of done)

- More than one page of Issues, Change Requests, Notes and Pipeline Runs
- A deleted Issue and a deleted Note
- A Change Request from a fork, and a squash merge
- A workflow run with two attempts, and a retried GitLab job
- A renamed Label, and a reassigned Issue

## Not included

- The parity repositories (SET-3)

---

To enter. Parent: "Project setup for v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: none. Replaces "Issue C" in the text of issue 17 of `uberroot4/binocular-backend-new`. First comment:

> Probe of 2026-11-30T16:42Z without a token, project `gitlab-org/gitlab-runner`: `GET /projects/:id/issues/:iid/notes`, `/resource_label_events`, `/resource_state_events`, `/resource_milestone_events`, `GET /projects/:id/labels` and `/milestones` answer HTTP 401. GraphQL answers `notes`, `labels` and `milestones` without a token.

---

# SET-3: Choose the parity and benchmark repositories

The parity tests need repositories whose data does not change (constraint C4). Goal G13 measures the speed on a benchmark repository. The owner of a repository decides about its use, so the Product Owner does this issue.

## Done when

- [ ] `vision.md`, goal G13, names the benchmark repository, its commit count, the machine and the commit of the old backend.
- [ ] `roadmap.md` or `kickoff.md` names an archived GitHub repository and a GitLab project without activity.
- [ ] For each of the two, the doc gives the number of Commits, Issues, Change Requests, Notes and Pipeline Runs, with the request that counts them.
- [ ] The two hold each case below.
- [ ] The old backend indexes both without an error.

**Cases:** a merge Commit, a rename, a deleted file, a file without a final line break, an Issue that a Change Request closes, and a Pipeline Run with two jobs.

## Not included

- The benchmark run of the new backend (VCS-13)

---

To enter. Parent: "Project setup for v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: none. First comment:

> `INSO-World/Binocular` is not archived and holds 2,580 Commits on its default branch, 256 Issues, 206 pull requests and 923 workflow runs (GitHub REST and GraphQL, 2026-11-30T16:38Z). It is a candidate for the benchmark, not for the parity tests.

---

# SET-4: Remove stale and contradictory statements from the docs

A new contributor trusts the docs. On 2026-11-30, three statements were stale or contradicted another doc. Issue 10 ("Open Todos") of `uberroot4/binocular-backend-new` asks for a final check of the docs before v1.0.

## Done when

- [ ] `kickoff.md`, Phase 0, no longer lists the PIT job as missing, because `pit.yml` exists.
- [ ] `indexer/gitlab/CONTEXT.md` maps a GitLab job to a Pipeline Job, as `ci.md` does.
- [ ] `indexer/git/CONTEXT.md` maps a branch to a Branch and a tag to a Tag, as `CONTEXT.md` does.
- [ ] `check_docs.py` prints no `BROKEN`, `MISSING`, `NO IMPORT` or `MERMAID FAIL` line.

## Not included

- The milestones M1 to M5 (DEC-1)
- The release of the Index window (DEC-2)

---

To enter. Parent: "Project setup for v1.0". Label: `task`. Milestone: `v1.0`. Blocked by: none.
