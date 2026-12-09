Drafts of the epic "Step R4: CI of GitHub and GitLab" and its issues, rewritten on 2026-12-02. Format: [`index.md`](./index.md), section "How to enter the issues".

---

# [Epic] Step R4: CI of GitHub and GitLab

The new backend reads and stores the Pipeline Runs and Pipeline Jobs of GitHub and GitLab that the Legacy mount serves (step R4). The second half of step R4 is the epic "Ship v1.0".

## Done when

- [ ] `index` stores the CI data of both parity repositories, and the 2 CI queries pass their parity tests.
- [ ] `indexer/github` and `indexer/gitlab` pass `CiSourceContract`.
- [ ] The Run summary of both parity repositories reports no difference for CI.

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: CIS-1, CIS-2 and CIS-4. The key CIS-3 is no longer used. The epic blocks no issue. The rules that the first draft took from the epic "Step R3" have their homes, which the To enter of that epic lists.

---

# CIS-1: Read the Pipeline Runs and Pipeline Jobs of GitHub

The Legacy mount answers the workflow runs of GitHub and their jobs. GitHub has no `updated` filter for workflow runs, and a filtered list returns at most 1,000 results.

## Done when

- [ ] Each workflow run gives a Pipeline Run, and each job of each attempt gives a Pipeline Job, with their Facts and Links.
- [ ] A repository with more than 1,000 workflow runs gives every run.
- [ ] A read from a Checkpoint reads every run that is not completed, and every run of the last 30 days.
- [ ] `ci.md` states the order of the job ids across attempts that `core` uses (DEC-12).
- [ ] The indexer passes `CiSourceContract`.

## Not included

- Test results (goal G17), and check runs

## Start here

- `ci.md`, section "Pipeline Run and Pipeline Job", row 3
- `provider-update-detection.md`, section 1.5

---

To enter. Parent: "Step R4: CI of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-2, ITS-16, LEG-2, DEC-12. First comment:

> Points of the first draft:
>
> - A Pipeline Run has the Link "runs for", and a Pipeline Job has `run_attempt` and the Link "part of".
> - The read splits the range of `created` to pass the limit of 1,000 results.
> - A run that is not completed gets its new status in the same Pipeline Run at a later Indexing Run.
> - Cases with a test: a run on a Commit that no VCS Source holds, a run without a job, a job without a start, and a run whose attempt GitHub no longer returns.
>
> `GET /repos/INSO-World/Binocular/actions/runs` (`total_count` 923) and `/actions/runs/46436921465/attempts/1/jobs` (`total_count` 2), 2026-11-30T16:38Z, persons replaced:
>
> ```json
> {"id":46436921465,"name":"Build Offline-Binocular","head_branch":"main","head_sha":"1cb0fc78251fe0870ee3f1edda3b5b82d736e209","event":"schedule",
>  "status":"completed","conclusion":"failure","run_number":301,"run_attempt":1,"created_at":"2026-11-30T14:15:24Z",
>  "updated_at":"2026-11-30T14:18:36Z","run_started_at":"2026-11-30T14:15:24Z","head_commit":{"timestamp":"2026-04-16T11:46:54Z"}}
> {"id":141911266858,"run_id":46436921465,"run_attempt":1,"name":"build","status":"completed","conclusion":"failure",
>  "created_at":"2026-11-30T14:15:24Z","started_at":"2026-11-30T14:15:27Z","completed_at":"2026-11-30T14:18:35Z"}
> ```
>
> A run with two attempts: `GET /repos/INSO-World/Binocular/actions/runs/36590919238/attempts/1/jobs` and `/attempts/2/jobs`, 2026-11-30T18:05Z, `total_count` 16 each, first jobs of each attempt:
>
> ```json
> {"id":109483463597,"run_attempt":1,"name":"Preflight (validate + compile + test-compile) (ubuntu-latest, 23, temurin)","conclusion":"success"}
> {"id":109483464168,"run_attempt":1,"name":"lint (ubuntu-latest, 23, temurin)","conclusion":"failure"}
> {"id":109495220036,"run_attempt":2,"name":"lint (ubuntu-latest, 23, temurin)","conclusion":"failure"}
> {"id":109495221080,"run_attempt":2,"name":"Test (core, ubuntu-latest, 23, temurin)","conclusion":"success"}
> ```
>
> In this run, every job id shown of attempt 2 is greater than every job id shown of attempt 1.

---

# CIS-2: Read the Pipeline Runs and Pipeline Jobs of GitLab

The Legacy mount answers the pipelines of GitLab and their jobs. GitLab gives a retried job a new id, and hides it without `include_retried=true`.

## Done when

- [ ] Each pipeline gives a Pipeline Run with its Facts and its Link "runs for".
- [ ] Each job gives a Pipeline Job with its stage and its Link "part of".
- [ ] The indexer reads the jobs with `include_retried=true`, and the rows P1 and P2 of `ci.md` pass.
- [ ] A trigger job (bridge), a pipeline without a job and a pipeline of a Merge Request each give their Facts.
- [ ] The indexer passes `CiSourceContract`.

## Not included

- The run, the store and the totals (CIS-4)
- Test reports (goal G17)

## Start here

- `ci.md`, section "Pipeline Run and Pipeline Job", rows 1 and 2
- `docs/research/gitlab-ci-retries.md`, which holds the answer of a retried job

---

To enter. Parent: "Step R4: CI of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-7, ITS-16, LEG-2, DEC-12. First comment:

> Only GitLab has the case of the rows P1 and P2, so their test lives in `indexer/gitlab`, and `indexer/gitlab/README.md` lists it.
>
> `GET /projects/gitlab-org%2Fgitlab-runner/pipelines/3133538226` and `/jobs?include_retried=true`, 2026-11-30T16:42Z:
>
> ```json
> {"id":3133538226,"iid":56702,"sha":"9082b0e0b36520fef10663dbc19c29954ddcd1fc","ref":"refs/workloads/403515a4d84","status":"success","source":"duo_workflow",
>  "created_at":"2026-11-30T16:19:53.549Z","updated_at":"2026-11-30T16:22:27.208Z","started_at":"2026-11-30T16:19:55.209Z","finished_at":"2026-11-30T16:22:27.195Z","duration":150}
> {"id":18496311266,"name":"workload","stage":"build","status":"success","created_at":"2026-11-30T16:19:53.646Z","started_at":"2026-11-30T16:19:55.083Z","finished_at":"2026-11-30T16:22:25.570Z","duration":150.487168}
> ```

---

# CIS-4: Index the CI Sources of GitHub and GitLab end to end

CIS-1 and CIS-2 test the CI indexers alone. This issue joins them to the run and the store, after ITS-15 and ITS-17 have wired both Providers in `app`.

## Done when

- [ ] `index` with the Source kind CI stores the recorded answers of both Providers, and a read port returns the data.
- [ ] A second run over unchanged data appends no Fact.
- [ ] A full run appends `present, no` for a deleted Pipeline Run.
- [ ] The Run summary shows the totals and the skipped items of DEC-17.
- [ ] The live run against both test repositories of SET-2 completes without a difference.

## Not included

- The parity tests (LEG-19)

## Start here

- Point F2 of the definition of done: the tests run in `app`

---

To enter. Parent: "Step R4: CI of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: CIS-1, CIS-2, ITS-15, ITS-17.
