Drafts of the epic "Step R3: ITS of GitHub and GitLab" and its issues, rewritten on 2026-12-02. Format: [`index.md`](./index.md), section "How to enter the issues".

---

# [Epic] Step R3: ITS of GitHub and GitLab

The new backend reads and stores the Issues, Change Requests and Notes of GitHub and GitLab that the Legacy mount serves (step R3). The GitHub issues and the GitLab issues never block each other, so two contributors can work on the two Providers at once.

## Done when

- [ ] `index` stores the ITS data of both parity repositories, and the 7 ITS queries pass their parity tests.
- [ ] `indexer/github` and `indexer/gitlab` pass `ItsSourceContract` and `MentionFinderContract`.
- [ ] Each case of the list "Indexer cases" of `engineering-practices.md` has a test for each Provider.
- [ ] The Run summary of both repositories reports no difference.
- [ ] The live test of each Provider passed once against the test repository of SET-2.

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: ITS-1 to ITS-12, ITS-15, ITS-16 and ITS-17. The keys ITS-13 and ITS-14 are no longer used. The epic blocks no issue. The section "Rules for every issue of this epic" of the first draft has its homes: points I2 and P8 of the definition of done, `modules.md`, section "Configuration properties", `recording.md`, section "Attributes: open capture, closed interpretation", and the first comment of LEG-2.

---

# ITS-1: Read an HTTP API with pages, rate limits and retries

The GitHub and GitLab indexers both read REST APIs with pages and rate limits. `indexer/http` does this work once, and turns each failure into a Call outcome of `core`.

## Done when

- [ ] A page sequence follows the `Link` header with `rel="next"`, and loads one page at a time.
- [ ] HTTP 429, and HTTP 403 with a rate limit header, give Throttled until the point in time that the headers state.
- [ ] HTTP 401 gives Unauthorized, and HTTP 5xx, a timeout and a refused connection give Unavailable.
- [ ] HTTP 403 without a rate limit header, HTTP 404 and HTTP 410 reach the caller with their status. The caller can then report a skipped item.
- [ ] No exception, no log line and no outcome holds the header `Authorization`.

## Not included

- A client library of a Provider
- Conditional requests

## Start here

- `indexer/http/README.md`

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `task`. Milestone: `v1.0`. Blocked by: none. First comment:

> Rate limit headers: `x-ratelimit-remaining: 0` or `retry-after` with HTTP 403. The point in time comes from `retry-after`, `x-ratelimit-reset` or `RateLimit-Reset`. Closing the sequence closes the connection.
>
> GitLab answers `ratelimit-limit: 500`, `ratelimit-remaining: 498`, `ratelimit-reset: 1796056980` and a `link` header (`GET /api/v4/projects/gitlab-org%2Fgitlab-runner/issues`, 2026-11-30T16:42Z). GitHub answers HTTP 401 to an invalid token (2026-11-30T16:38Z).

---

# ITS-2: Log in to GitHub and test the connection

The GitHub indexer reads github.com and a GitHub Enterprise Server (goal G7). The client uses the API base URL and the token of the Source. An Operator tests the connection before a long run.

## Done when

- [ ] The client reads REST and GraphQL at the API base URL of the Source, such as `https://api.github.com` or `https://github.example.org/api/v3`.
- [ ] `testConnection` returns success, Unauthorized, Throttled or Unavailable.
- [ ] A repository that the token cannot see gives Unauthorized with a message that names the permission.
- [ ] A live test with a Maven profile reads the public repository `octocat/Hello-World`.
- [ ] `indexer/github/README.md` lists the read permissions of the token: Issues, Pull requests, Actions and Metadata.

## Not included

- Any data
- The wiring in `app`, the token user and the live run against the test repository (ITS-15)

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-1. First comment:

> `GET /repos/octocat/Hello-World` with an invalid token: HTTP 401 (2026-11-30T16:38Z). GraphQL without a token: HTTP 403 (`docs/research/provider-update-detection.md`, section 1.7, 2026-11-06). A repository that the token cannot see answers HTTP 404.

---

# ITS-3: Read the Issues, Labels and Accounts of GitHub

The Legacy mount answers the Issues of GitHub with their Labels and their people. `GET /issues` also returns the pull requests, which carry the key `pull_request`.

## Done when

- [ ] The indexer reads every Issue with `GET /repos/{owner}/{repo}/issues?state=all&sort=updated&direction=asc`, and leaves out each item with the key `pull_request`.
- [ ] Each Issue gives its Facts, its Accounts, and its Links "authored by", "assigned to" and "labelled", with the key (Source, `#n`).
- [ ] An Issue without a body, without an author, without a Label, with two assignees, and a closed Issue each give their Facts.
- [ ] The indexer passes `ItsSourceContract` for Issues.

## Not included

- Provider events (ITS-4)
- The total and the skipped items (ITS-15)

## Start here

- `ports.md`, row `ItsSource`

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-2, ITS-16, LEG-2. First comment:

> `GET /repos/INSO-World/Binocular/issues?state=all&sort=updated&direction=asc&since=2026-06-01T00:00:00Z`, 2026-11-30T16:38Z, first Issue, persons replaced:
>
> ```json
> {"id":2806399524,"number":278,"title":"Sum of commits overall","state":"closed","state_reason":"completed",
>  "created_at":"2025-01-23T09:36:33Z","updated_at":"2026-06-01T07:23:52Z","closed_at":"2026-06-01T07:23:52Z",
>  "html_url":"https://github.com/INSO-World/Binocular/issues/278","milestone":null,
>  "labels":[{"name":"new visualization","color":"8BBA3C","description":""},{"name":"frontend","color":"1B08A2","description":""}],
>  "user":{"login":"<login>","id":"<id>"}}
> ```
>
> Total: GraphQL `repository.issues.totalCount` 256.

---

# ITS-4: Read the Provider events of GitHub

A Fact is Reported only when the Provider states the point in time. The events of an Issue state when its state, a Label, an assignee or the title changed. A `referenced` event does not change `updated_at`, so the events need a read of their own.

## Done when

- [ ] The events `closed`, `reopened`, `labeled`, `unlabeled`, `assigned`, `unassigned`, `renamed`, `referenced` and `merged` each give a Provider event and one Reported fact.
- [ ] Scene 1 of `domain-model.md` gives the six Facts of its tables.
- [ ] A `referenced` event gives a Link between the Commit and the Issue, and a `closed` event with a `commit_id` gives the Link type `closes`.
- [ ] An event with an actor gets the Link "authored by", and an event without an actor gets no Link.
- [ ] An event of another kind, such as `added_to_project_v2`, keeps its Provider attributes and gives no Canonical attribute.

## Not included

- The `cross-referenced` events of the timeline

## Start here

- `provider-update-detection.md`, section 1.1

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-3. First comment:

> `GET /repos/INSO-World/Binocular/issues/278/events`, 2026-11-30T16:42Z, one event for each kind, persons replaced:
>
> ```json
> {"id":16040982447,"event":"labeled","created_at":"2025-01-23T09:37:09Z","label":"frontend","actor":"<login>"}
> {"id":16041002928,"event":"assigned","created_at":"2025-01-23T09:38:35Z","actor":"<login>"}
> {"id":17884876153,"event":"referenced","created_at":"2025-05-30T12:32:45Z","commit_id":"42898c01d9ef6f94cc7103b2b6055889f26fa185"}
> {"id":26175632170,"event":"closed","created_at":"2026-06-01T07:23:52Z","commit_id":null,"actor":"<login>"}
> ```
>
> `GET /repos/{owner}/{repo}/issues/events`, 2026-11-30T18:05Z, in public repositories, persons removed:
>
> ```json
> {"repo":"cli/cli","issue":15156,"id":37418609842,"event":"renamed","created_at":"2026-11-26T23:25:00Z","rename":{"from":"<title>","to":"<title>"}}
> {"repo":"cli/cli","issue":15169,"id":37347032709,"event":"reopened","created_at":"2026-11-26T08:50:57Z","commit_id":null}
> {"repo":"microsoft/vscode","issue":350750,"id":37732732697,"event":"unassigned","created_at":"2026-11-30T18:04:11Z"}
> {"repo":"microsoft/playwright","issue":44380,"id":37689642156,"event":"unlabeled","created_at":"2026-11-30T11:13:09Z","label":"agent-triage"}
> ```

---

# ITS-5: Read the Change Requests of GitHub

The Legacy mount answers the pull requests of GitHub with their Commits and the Issues that they close. `GET /pulls` has no `since` parameter, so the read goes newest first and stops at the Checkpoint minus the overlap. `closingIssuesReferences` exists only in GraphQL.

## Done when

- [ ] Each pull request gives a Change Request with the key (Source, `#n`), its Facts and its Links "authored by", "assigned to", "labelled", `contains` and `closes`.
- [ ] A merged pull request has the state `merged`, and a closed pull request the state `closed`.
- [ ] A pull request with more than 250 Commits gives every Commit.
- [ ] A Commit of a fork that no VCS Source holds is a Commit of the Project and no Reachable Commit.
- [ ] The indexer passes `ItsSourceContract` for Change Requests.

## Not included

- Reviews, approvals and the merge conflict state

## Start here

- `vcs.md`, section "A Commit that no VCS Source holds", row 1

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-3. First comment:

> `GET /repos/INSO-World/Binocular/pulls?state=closed&sort=updated&direction=desc`, 2026-11-30T16:38Z:
>
> ```json
> {"id":4466359537,"number":468,"state":"closed","merged_at":"2026-10-14T16:34:53Z","created_at":"2026-09-07T16:56:50Z",
>  "updated_at":"2026-10-14T16:34:53Z","head":{"ref":"feature/246","sha":"33b4fa97d16a519e99ee38d3a8cf259937340ae4"},
>  "base":{"ref":"develop"},"merge_commit_sha":"c4e9aa97eabd0d9f4e6ccc34d33ce40cb4651cab"}
> ```
>
> GraphQL `pullRequests.totalCount` 206; pull request 464 has `closingIssuesReferences.totalCount` 6, among them 304, 308 and 357. `GET /pulls/468/commits` returns each `sha` with its parents.

---

# ITS-6: Read the Notes of GitHub

The Legacy mount answers the comments of Issues and pull requests as Notes. `GET /issues/comments` returns the comments of Issues and pull requests, and `GET /pulls/comments` returns the review comments. Both have `since`. The old backend reads no GitHub comment (DEC-7, row 7).

## Done when

- [ ] Each comment and each review comment gives a Note with its body, its times, `system` `no`, its Link "authored by" and its Link "on".
- [ ] A Note of a deleted user and an edited Note give their Facts.
- [ ] The indexer passes `ItsSourceContract` for Notes.

## Not included

- Reactions, and the edit history of a comment

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-3. First comment:

> `GET /repos/INSO-World/Binocular/issues/comments` and `/pulls/comments`, 2026-11-30T16:38Z, persons and texts replaced:
>
> ```json
> {"id":6662024895,"created_at":"2026-11-05T15:32:02Z","updated_at":"2026-11-05T15:32:02Z","issue_url":"https://api.github.com/repos/INSO-World/Binocular/issues/408","user":{"login":"<login>","id":"<id>"},"body":"<text>"}
> {"id":4454292819,"created_at":"2026-11-03T11:52:58Z","updated_at":"2026-11-03T11:53:03Z","pull_request_url":"https://api.github.com/repos/INSO-World/Binocular/pulls/477","path":"binocular-backend/indexers/ci/CIIndexer.ts","body":"<text>"}
> ```

---

# ITS-7: Log in to GitLab and test the connection

The GitLab indexer reads gitlab.com and a self-hosted GitLab (goal G7). The client uses the API base URL and the token of the Source. An Operator tests the connection before a long run.

## Done when

- [ ] The client reads REST and GraphQL at the API base URL of the Source, such as `https://gitlab.com` or `https://gitlab.example.org/gitlab`.
- [ ] `testConnection` returns success, Unauthorized, Throttled or Unavailable.
- [ ] A Project path with a subgroup, such as `team/backend/app`, works.
- [ ] A live test with a Maven profile reads the public project `gitlab-org/gitlab-runner`.
- [ ] `indexer/gitlab/README.md` names the scope `read_api` and the lowest supported GitLab version.

## Not included

- Any data
- The wiring in `app`, the token user and the live run against the test project (ITS-17)

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-1. First comment:

> `GET https://gitlab.com/api/v4/projects/gitlab-org%2Fgitlab-runner`, 2026-11-30T16:42Z: `{"id":250833,"path_with_namespace":"gitlab-org/gitlab-runner","default_branch":"main"}`.

---

# ITS-8: Read the Issues, Labels and Accounts of GitLab

The Legacy mount answers the Issues of GitLab with their Labels and their people. The REST list of Labels needs a token, but each Issue holds the names of its Labels.

## Done when

- [ ] The indexer reads every Issue with `GET /projects/:id/issues?order_by=updated_at&sort=asc&updated_after=…`.
- [ ] Each Issue gives its Facts, its Accounts, and its Links "authored by", "assigned to" and "labelled", with the key (Source, `#n`).
- [ ] An Issue without a body, a confidential, a moved and a closed Issue, and an Issue with two assignees each give their Facts.
- [ ] A work item of another type, such as `task` or `incident`, is an Issue, unless the reviewer decides otherwise.
- [ ] The indexer passes `ItsSourceContract` for Issues.

## Not included

- Provider events (ITS-9)

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-7, ITS-16, LEG-2. First comment:

> `GET /projects/gitlab-org%2Fgitlab-runner/issues?per_page=1&order_by=updated_at&sort=asc&updated_after=2026-10-01T00:00:00Z&state=all`, 2026-11-30T16:42Z, persons replaced, header `x-total: 997`:
>
> ```json
> {"id":204983147,"iid":39945,"state":"opened","created_at":"2026-09-30T14:47:06.282Z","updated_at":"2026-10-01T00:31:30.434Z",
>  "closed_at":null,"labels":["backend","group::runner core","type::maintenance"],"issue_type":"issue","milestone":null,
>  "assignees":[],"author":{"id":"<id>","username":"<username>"},"moved_to_id":null,"confidential":false,
>  "web_url":"https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39945"}
> ```

---

# ITS-9: Read the Provider events of GitLab

GitLab states the time of a change of a Label or a state in resource events. Each Issue and each Merge Request has its own list, without a `since` parameter. GitLab has no resource event for an assignee or a title, so both stay Observed facts.

## Done when

- [ ] A label event gives `labelled[Label …]` with `yes` or ∅, and a state event gives `state`.
- [ ] Each event gives a Provider event with its Link "authored by".
- [ ] An assignee and a title give Observed facts.
- [ ] The indexer reads a label event whose Label was deleted (`label: null`).
- [ ] The indexer also reads the events of the Merge Requests of ITS-10.

## Not included

- Milestone, iteration and weight events

## Start here

- `its.md`, section "Note and System Note", row 2: a System Note yields no Fact about its item

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-10, SET-2. Row R4 of the definition of ready fails until SET-2 is done. First comment:

> `GET /projects/:id/issues/:iid/resource_label_events` and `/resource_state_events` answer HTTP 401 without a token (2026-11-30T16:42Z). SET-2 provides the answers.

---

# ITS-10: Read the Change Requests of GitLab

The Legacy mount answers the Merge Requests of GitLab with their Commits and the Issues that they close. The key of a Change Request of GitLab is (Source, `!n`).

## Done when

- [ ] Each Merge Request gives a Change Request with its Facts and its Links "authored by", "assigned to", "labelled", `contains` and `closes`.
- [ ] `state` is `opened`, `closed`, `merged` or `locked`.
- [ ] A Merge Request from a fork and a squash merge give the results of rows 1 and 3 in `vcs.md`.
- [ ] A committer date with a UTC offset, such as `+05:30`, becomes an `Instant` in UTC.
- [ ] The indexer passes `ItsSourceContract` for Change Requests.

## Not included

- Approvals and the merge conflict state

## Start here

- `vcs.md`, section "A Commit that no VCS Source holds"

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-8. First comment:

> The Links `contains` come from `/commits`, and the Links `closes` from `/closes_issues`.
>
> `GET /projects/gitlab-org%2Fgitlab-runner/merge_requests?state=merged&order_by=updated_at&sort=desc` and `/merge_requests/8028/commits`, 2026-11-30T16:42Z:
>
> ```json
> {"id":577965476,"iid":8028,"state":"merged","created_at":"2026-11-30T09:44:37.284Z","updated_at":"2026-11-30T16:22:17.986Z","merged_at":"2026-11-30T16:18:12.139Z",
>  "closed_at":null,"source_branch":"duo/distill/commit-full-url-refs","target_branch":"main","sha":"7c076e59084fffc645be1896465c62ec2d54170d",
>  "merge_commit_sha":"9082b0e0b36520fef10663dbc19c29954ddcd1fc","squash_commit_sha":"dd22379e71983b39024e84118e420a79d6e69611","squash":true}
> {"id":"7c076e59084fffc645be1896465c62ec2d54170d","created_at":"2026-11-30T17:48:36.000+05:30","parent_ids":["b079923cc0e71977fffb3b82bdc344f7e527412d"]}
> ```
>
> `/closes_issues` answers HTTP 200 with an empty list for `!8028`, and with `[{"iid":4638,"project_id":250833}]` (other fields left out) for `!7951` (2026-11-30T18:04Z).

---

# ITS-11: Read the Notes and System Notes of GitLab

`notes.ts` reads the bodies of System Notes, from which the frontend computes the time spent. GitLab has no list of all Notes of a project and no `updated_after` for Notes. The indexer therefore reads the Notes of each Issue and Merge Request whose `updated_at` moved.

## Done when

- [ ] Each Note gives its body, its times, `system`, its Link "authored by" and its Link "on".
- [ ] A System Note keeps its body unchanged and yields no Fact about its item.
- [ ] A full read returns the Notes of every item.
- [ ] A Note without an author, a confidential Note and an item with more than one page of Notes each give their Facts.
- [ ] The indexer passes `ItsSourceContract` for Notes.

## Not included

- Time logs as entities
- Parsing the body of a System Note, which `its.md` rejects for v1.0

## Start here

- `its.md`, section "Note and System Note"

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-10, SET-2. SET-2 provides the REST answer. First comment:

> REST `GET /projects/:id/issues/:iid/notes` answers HTTP 401 without a token. GraphQL without a token, `gitlab-org/gitlab-runner`, Issue 39945, 2026-11-30T16:42Z: `{"id":"gid://gitlab/Note/3931452871","system":true,"createdAt":"2026-09-30T14:47:06Z","updatedAt":"2026-09-30T14:47:06Z"}`.

---

# ITS-12: Find the Mentions in the texts of GitHub and GitLab

A Mention refers from a text to an Issue or a Change Request, such as `fixes #12` in a Commit message. Each Provider writes Mentions in its own syntax, so each indexer has a `MentionFinder`.

## Done when

- [ ] `MentionFinderContract` holds a fixed list of texts with the expected Mentions, and both indexers pass their lists.
- [ ] The lists cover the forms of the first comment, and a reference to another repository is no Mention of the Source.
- [ ] The keyword in front of a Mention, such as `fixes`, `closes` or `resolves`, stays as written.
- [ ] `#12` in a code block, a URL fragment, `C#12` and a colour such as `#121212` give no Mention.
- [ ] A text of 1 MB takes at most 1 s.

## Not included

- The Link (RUN-8)
- A Jira key

## Start here

- `links.md`, section "Mention"

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: none. First comment:

> GitHub: `#12`, `GH-12`, `owner/repo#12`, and a URL of an Issue or a pull request of the Source. GitLab: `#12`, `!12`, `group/project#12`, `group/project!12`, and a URL.
>
> The pull request names the documentation page of each Provider and its date.

---

# ITS-15: Index the ITS Source of GitHub end to end

ITS-2 to ITS-6 and ITS-12 test the parts of the GitHub indexer alone. This issue joins the indexer, the run, the store and the Links, and covers the cases that need more than one part.

## Done when

- [ ] `index` with the Source kind ITS stores the recorded answers of GitHub, and a read port returns the data.
- [ ] A second run over unchanged data appends no Fact, and a full run appends `present, no` for a deleted Issue and a deleted Note.
- [ ] The Run summary shows the totals, the skipped items and the token user of DEC-17.
- [ ] A rate limit in the middle of a run, a rejected token and a Cancellation give the outcomes of DEC-8.
- [ ] The live run against the test repository of SET-2 completes without a difference.

## Not included

- The parity tests (LEG-18)

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-4, ITS-5, ITS-6, ITS-12, RUN-5, RUN-9, RUN-12, RUN-15, APP-11, VCS-10, SET-2. ITS-17 does the same work for GitLab, and neither blocks the other. First comment:

> Points of the first draft:
>
> - Scene 2 of `domain-model.md` gives the Link in both orders of the Source kinds.
> - Two label events with one point in time give the Current state of DEC-15.
> - `source test` answers Reachable and Unauthorized for the Source.
> - The totals are `issues.totalCount` and `pullRequests.totalCount`: 256 and 206 for `INSO-World/Binocular` (GraphQL, 2026-11-30T16:38Z).
> - Every other answer is in the issues ITS-2 to ITS-6.

---

# ITS-16: Write the contract suites of ItsSource and CiSource

The GitHub and GitLab indexers must pass the same suites. When the suites come first, the two Providers do not depend on each other. Each suite runs against a subclass that scripts the answers of a Provider, so it needs no Provider.

## Done when

- [ ] Each suite tests each statement of its row in `ports.md`, column "The suite proves", without the Index window and the Reset.
- [ ] The tests cover two reads of unchanged data, pages, a Throttled answer within a page, a Cancellation, a resume from a Checkpoint and `testConnection`.
- [ ] A subclass names the kind of entity that it tests. A Provider can then pass the suite for Issues, Change Requests and Notes one by one.
- [ ] A scripted Source passes both suites, and a scripted Source with a fault fails the test of the fault.

## Not included

- The totals, the skipped items and the token user (ITS-15, ITS-17)

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `task`. Milestone: `v1.0`. Blocked by: none.

---

# ITS-17: Index the ITS Source of GitLab end to end

ITS-7 to ITS-12 test the parts of the GitLab indexer alone. This issue joins the indexer, the run, the store and the Links, and covers the cases that need more than one part.

## Done when

- [ ] `index` with the Source kind ITS stores the recorded answers of GitLab, and a read port returns the data.
- [ ] A second run over unchanged data appends no Fact, and a full run appends `present, no` for a deleted Issue and a deleted Note.
- [ ] The Run summary shows the total from `x-total`, or "no total available" without the header, and the skipped items and the token user.
- [ ] A rate limit in the middle of a run, a rejected token and a Cancellation give the outcomes of DEC-8.
- [ ] The live run against the test project of SET-2 completes without a difference.

## Not included

- The parity tests (LEG-18)

---

To enter. Parent: "Step R3: ITS of GitHub and GitLab". Label: `feature`. Milestone: `v1.0`. Blocked by: ITS-9, ITS-11, ITS-12, RUN-5, RUN-9, RUN-12, RUN-15, APP-11, VCS-10. First comment:

> Points of the first draft:
>
> - `source test` answers Reachable and Unauthorized for the Source.
> - `x-total: 997` for the Issues of `gitlab-org/gitlab-runner` (2026-11-30T16:42Z).
> - Every other answer is in the issues ITS-7 to ITS-11.
