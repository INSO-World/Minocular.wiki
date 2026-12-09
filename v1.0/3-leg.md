Drafts of the epic "Legacy mount and parity" and its issues, rewritten on 2026-12-02. Format: [`index.md`](./index.md), section "How to enter the issues".

---

# [Epic] Legacy mount and parity

`binocular-frontend-new` must work with the new backend without a change. `driving/legacy` answers the 23 queries of the frontend. The parity tests prove that the answers equal the answers of the old backend (goal G3).

## Done when

- [ ] Each of the 23 queries passes its parity test on both parity repositories, with only the accepted differences of DEC-7.
- [ ] The setup wizard of `binocular-frontend-new` connects to `/graphQl` with its button "Connect!".
- [ ] `./mvnw -pl driving/legacy -am verify` runs without a store, an indexer and a container of the old backend.

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: LEG-1 to LEG-22. The epic blocks no issue. First comment:

> The 23 queries, counted on 2026-11-30 at commit `33b4fa97d` (2026-10-13) of `INSO-World/Binocular`, directory `binocular-frontend-new/src/plugins/dataPlugins/binocularBackend/src/collections`. `general.ts` sends no query.
>
> | Issue | Queries | Number | Read ports of today are enough |
> |---|---|---|---|
> | LEG-6 | `commits.ts`: `getAllShort`, `getDateOfFirstCommit`, `getDateOfLastCommit`; `branches.ts`; `users.ts` | 5 | yes |
> | LEG-7 | `accounts.ts`, `accounts-issues.ts`, `issues.ts`, and `getAccountsForMR` of `accounts-merge-requests.ts` | 4 | yes, except `stats` of the Commits in `issues.ts` (LEG-21) |
> | LEG-8 | `mergeRequests.ts`, `notes.ts`, and `getMergeRequestsForCollaboration` of `accounts-merge-requests.ts` | 3 | yes |
> | LEG-9 | `builds.ts` | 1 | yes |
> | LEG-11 | `commits.ts`: `getAll`, `getOwnershipDataForCommits`, `getByFile`, `getCommitsWithFiles`, `getCommitDataWithFilesAndOwnership`; `commitsFiles.ts` | 6 | no: DEC-6 |
> | LEG-12 | the three queries of `files.ts` | 3 | no: DEC-6 |
> | LEG-21 | `commits.ts`: `getCommitsWithBuilds` | 1 | no: DEC-6 |

---

# LEG-1: Pin the 23 queries and the frozen schema

The Legacy mount answers the queries of one fixed version of the frontend (constraint C2). The schema comes from the same version of the old backend (constraint C3). The default branch of `INSO-World/Binocular` is at `c4e9aa97e`, and the docs name `33b4fa97d`. The contributors pin one commit when step R1 starts.

## Done when

- [ ] `driving/legacy/src/main/resources` holds the frozen schema as SDL, printed from the running Foxx service by an introspection query.
- [ ] `driving/legacy/src/test/resources` holds the 23 queries, one file each, such as `commits.getAllShort.graphql`.
- [ ] A test validates each query against the SDL.
- [ ] `vision.md`, constraint C2, names the pinned commit and the number of queries.
- [ ] A test fails for a field without a row in the mapping table of `driving/legacy/CONTEXT.md`, except in the queries of an exemption list.

## Not included

- A query that the frontend adds after the pinned commit

## Start here

- `foxx/schema.js` and `foxx/types/` of the old backend

---

To enter. Parent: "Legacy mount and parity". Label: `task`. Milestone: `v1.0`. Blocked by: none. First comment:

> The exemption list holds all 23 queries at first. Each issue that answers a query removes the query from the list.

---

# LEG-2: Name the Canonical attributes

`core`, the indexers and the Legacy mount must use one name for each attribute. Most of these names do not exist yet. A name is part of the Fact identity, so a later change is expensive.

## Done when

- [ ] `domain-model.md` lists the attributes that v1.0 reads for each kind of entity, with their exact spelling. The list includes `present`.
- [ ] `domain-model.md` names the Provider events that change a listed attribute.
- [ ] `core` has one constant for each name, next to the class of the entity.
- [ ] The names of the Commit attributes match `facts-by-example.md` of gix.
- [ ] The contributors of `core`, gix, GitHub and GitLab approve the names.

## Not included

- New properties in the entity classes
- Reading the attributes from a Provider
- The mapping to the old GraphQL fields

## Start here

- `domain-model.md`, section "Entities at a glance"
- ADR 0008, section "Consequences"
- `indexer/git/gix/docs/facts-by-example.md`

---

To enter. Parent: "Legacy mount and parity". Label: `task`. Milestone: `v1.0`. Blocked by: none. First comment:

> The 23 queries read these attributes, and the classes of `core` do not have them yet:
>
> | Kind of entity | Missing attributes |
> |---|---|
> | Issue | created, closed and updated time, web URL |
> | Change Request | created, closed and updated time, web URL, source Branch, target Branch |
> | Note | created and updated time |
> | Account | `url` |
> | Pipeline Run | created, updated, started, finished and committed time, duration |
> | Pipeline Job | stage, created and finished time |
> | Commit, File | web URL, which follows from the URL of the Source |
>
> No query reads a Milestone, a Sprint, a Status category, `has conflicts` or a time log. v1.0 does not need these names.

---

# LEG-3: Build the class of an entity from its Current state

Every consumer of the read ports needs an entity as a class, not as a list of values by attribute. ADR 0008 makes the class the shape of the Current state, and `core` builds the class. The classes lack the attributes that LEG-2 names.

## Done when

- [ ] The classes in `core` and their diagrams have one property for each Canonical attribute of LEG-2.
- [ ] `core` builds each class of an entity of v1.0 from a `CurrentState`.
- [ ] A property without a value is `null`, and a collection leaves out a member with the value ∅.
- [ ] A value of the wrong type, such as a text in `author date`, throws an exception that names the attribute.
- [ ] `core` ignores a Canonical attribute that the class does not know.

## Not included

- Computing the Current state from the Facts (RUN-2)
- The value when two Sources state an attribute differently (RUN-12)

## Start here

- ADR 0008, decision 2
- ADR 0007, row 3

---

To enter. Parent: "Legacy mount and parity". Label: `task`. Milestone: `v1.0`. Blocked by: LEG-2.

---

# LEG-4: Serve the frozen schema at /graphQl

`binocular-frontend-new` connects to `/graphQl`. The mount accepts every query before any query returns data, so the other Legacy issues add the answers one by one. Proposal: `graphql-java` without Spring for GraphQL, because `driving/web` later adds a second schema to `app`.

## Done when

- [ ] `GET /graphQl` answers HTTP status 200.
- [ ] `POST /graphQl` validates each of the 23 queries and answers with empty lists, `count` 0, or null for a single item.
- [ ] A field that none of the 23 queries reads answers a GraphQL error with "not served in v1.0".
- [ ] The served schema equals the SDL of LEG-1 and has no mutation.
- [ ] An exception of a read port becomes a GraphQL error without its message, and the log output holds the exception.

## Not included

- The data of any query
- The address, the port (APP-7) and the config class of the module (SHIP-2)
- `GET /api/db-export` (v1.1)

## Start here

- ADR 0008, section "Consequences": inline value classes need a `DataFetcher`

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-1.

---

# LEG-5: Page, sort and filter by time as the old backend does

The frontend reads pages of 1,000 items and stops when it holds `count` items, so a wrong `count` or an unstable order loses data. A list of `core` has another order and no total, so the Legacy mount sorts and counts by itself.

## Done when

- [ ] Without `page` and `perPage`, a list answers every item, and `count` is the number of items without paging.
- [ ] `since` and `until` include both ends, and accept an ISO 8601 text and milliseconds, as a literal and as a variable.
- [ ] `sort` accepts `asc`, `ASC`, `desc` and `DESC`, as a literal and as a variable, and sorts ascending without a value.
- [ ] Items with one sort value keep a fixed order, so no page repeats or skips an item.
- [ ] A page reads its entities in batches, not one by one.

## Start here

- `paginated.js`, `Timestamp.js`, `Sort.js` and `query-helpers.js` in `foxx/` of the old backend
- `traversePages` in `utils.ts` of the frontend

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-1.

---

# LEG-20: Answer the scalar fields of each type

A scalar field, such as `sha` of a Commit, has no selection of its own and takes its value from one entity. LEG-6 to LEG-9 all read these fields. This issue answers them once, so the four issues stay independent.

## Done when

- [ ] Each scalar field that one of the 23 queries reads gets its value from the class of its entity.
- [ ] `driving/legacy/CONTEXT.md` has a row for each scalar field.
- [ ] `messageHeader`, `date`, `gitSignature` and `iid` follow the rules of the old backend in the first comment.
- [ ] Each status of GitHub and GitLab maps to a value of `BuildStatus` or `JobStatus`, or to null without a GraphQL error.
- [ ] A Pipeline Job id above 2^31, such as `141911266858`, keeps all digits.

## Not included

- Lists and relations (LEG-6 to LEG-9)
- The fields that need DEC-6, and `webUrl` (LEG-11)
- `branch` of a Commit, `active`, and the generated form of `id` (LEG-15). Until then, `id` is the Iid.

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-3, LEG-4. First comment:

> Rules of the old backend:
>
> - `messageHeader` is the text before the first line break. An empty message gives an empty text.
> - `date` of a Commit is the author date.
> - `gitSignature` is the author name and the author email as the Commit writes them, such as `Alice <Alice@Example.org>` (constraint C12).
> - `iid` is the number without the sign `#` or `!`.
> - The body of a System Note stays unchanged (`its.md`, section "Note and System Note").
>
> Each type of `foxx/types/` of the old backend lists its fields.

---

# LEG-6: Answer the queries on Commits without files, on branches and on users

Five queries read Commits without their files, branches and users: `getAllShort`, `getDateOfFirstCommit` and `getDateOfLastCommit` of `commits.ts`, and `branches.ts` and `users.ts`. The first end-to-end slice (VCS-10) uses the three queries of `commits.ts`.

## Done when

- [ ] The five queries answer from fake read ports and leave the exemption list of LEG-1.
- [ ] `users` holds one entry for each pair of author name and author email as the Commits write them (constraint C12).
- [ ] An empty Project gets the answers of the old backend, also from `getDateOfFirstCommit`.
- [ ] The number of calls to the read ports does not grow with the number of Commits on a page.

## Not included

- Scalar fields (LEG-20)
- Reachable Commits (LEG-11)
- `account` of a user, `active` and `commit.branch` (LEG-15). Until then, each answers null.

## Start here

- `Commit.ts` of the old backend: `date` is `author.timestamp`

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-5, LEG-20.

---

# LEG-7: Answer the queries on accounts and issues

Step R3 needs four queries on Accounts and Issues: `accounts.ts`, `accounts-issues.ts`, `issues.ts`, and `getAccountsForMR` of `accounts-merge-requests.ts`. The answers follow the Links between Issues, Commits and Change Requests.

## Done when

- [ ] The four queries answer from fake read ports and leave the exemption list of LEG-1.
- [ ] `assignee` is the first assignee, and `assignees` holds every assignee.
- [ ] `commits` of an Issue follows the Links from a Commit to the Issue, and `mergeRequests` follows the Links `closes`.
- [ ] The mount serves no Issue and no Note whose latest `present` Fact is `no` (constraint C17).
- [ ] The number of calls to the read ports does not grow with the number of Issues on a page.

## Not included

- Scalar fields (LEG-20)
- `user` of an account (LEG-15)
- `stats` of a Commit (LEG-21)

## Start here

- `foxx/types/account.js`: `issues` of an Account holds the Issues that the Account wrote or is assigned to

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-5, LEG-20.

---

# LEG-8: Answer the queries on merge requests and notes

Step R3 needs three queries on Change Requests and Notes: `mergeRequests.ts`, `notes.ts`, and `getMergeRequestsForCollaboration` of `accounts-merge-requests.ts`. The old backend calls a Change Request a merge request.

## Done when

- [ ] The three queries answer from fake read ports and leave the exemption list of LEG-1.
- [ ] A Note on an Issue answers `mergeRequest: null`, and a Note on a Change Request answers `issue: null`.
- [ ] `assignee` is the first assignee, and `assignees` holds every assignee.
- [ ] The mount serves no Change Request and no Note whose latest `present` Fact is `no`.
- [ ] The number of calls to the read ports does not grow with the number of Change Requests on a page.

## Not included

- Scalar fields (LEG-20)
- `user` of an account (LEG-15)

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-5, LEG-20.

---

# LEG-9: Answer the query on builds

Step R4 needs the query of `builds.ts`. It reads the Pipeline Runs and their Pipeline Jobs, which the old backend calls builds and jobs. Of a Commit, the query reads only `user { id gitSignature }`.

## Done when

- [ ] The query answers from fake read ports and leaves the exemption list of LEG-1.
- [ ] `jobs` holds every Pipeline Job of the Pipeline Run.
- [ ] `commit` follows the Link "runs for", and is null when no VCS Source holds the Commit.
- [ ] The number of calls to the read ports does not grow with the number of Pipeline Runs on a page.

## Not included

- Scalar fields (LEG-20)
- `builds` of a Commit in `commits.ts` (LEG-21)
- The retried Pipeline Jobs of DEC-12: the query answers every Pipeline Job

## Start here

- `foxx/types/build.js` of the old backend

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-5, LEG-20.

---

# LEG-10: Serve every Project at its own path

One installation serves several Projects, and the frontend connects to one URL (constraint C11). Each Project needs its own path, and the default Project keeps the path `/graphQl`.

## Done when

- [ ] The Project `P` answers at `/p/P/graphQl`, and the default Project also answers at `/graphQl`.
- [ ] The mount rejects a Project with two Sources of one Source kind, and names the Project.
- [ ] An unknown Project answers HTTP 404, and `/graphQl` answers HTTP 404 without a default Project.
- [ ] A Project id with a character that a URL escapes works.

## Not included

- The configuration of the default Project, and the wiring (SHIP-2)
- The Local profile

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-4.

---

# LEG-11: Answer the queries on Commits with files, statistics and Ownership

Six queries read the files, the diff statistics and the Ownership of Commits: `commitsFiles.ts`, and `getAll`, `getOwnershipDataForCommits`, `getByFile`, `getCommitsWithFiles` and `getCommitDataWithFilesAndOwnership` of `commits.ts`. The read port of VCS-20 returns the data. The tests use a fake of the port, so this issue needs only its interface.

## Done when

- [ ] The six queries answer from fake read ports and leave the exemption list of LEG-1.
- [ ] Every list of Commits holds only Reachable Commits, also in the queries of LEG-6 (constraint C17).
- [ ] `webUrl` of a Commit and of a File works for github.com, GitHub Enterprise Server, gitlab.com and a self-hosted GitLab.
- [ ] `action` is `added`, `modified` or `deleted`, and `driving/legacy/CONTEXT.md` names the value of a renamed File.
- [ ] The number of calls to the read ports does not grow with the number of Commits on a page.

## Not included

- `builds`, and the `stats` in `issues.ts` (LEG-21)
- Computing the projections (VCS-7, VCS-8, VCS-9) and storing them (STO-6)

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-6, VCS-20.

---

# LEG-12: Answer the queries on files

Three queries of `files.ts` read files. `getAll` reads `maxLength`, and `getFilenamesForBranch` and `getPreviousFilenamesForFilesOnBranch` read the files of a Branch. The read port of VCS-20 returns the line counts and the Files at the head of a Branch.

## Done when

- [ ] The three queries answer from fake read ports and leave the exemption list of LEG-1.
- [ ] `maxLength` is the greatest line count of a File over its File changes.
- [ ] A name of a Branch with a slash works, and an unknown name answers `branch: null`.
- [ ] `oldFileNames` answers an empty list, and `tracksFileRenames` answers `false`.

## Not included

- Another answer for `oldFileNames` and `tracksFileRenames`, if DEC-7, row 12, decides so (LEG-15)

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-5, LEG-20, VCS-20.

---

# LEG-21: Answer the fields that join Commits with builds and issues

Two fields join parts that other issues answer. `getCommitsWithBuilds` of `commits.ts` reads the files and `stats` of a Commit with its builds. `issues.ts` reads `stats` of the Commits of an Issue. This issue holds both fields, so LEG-7, LEG-9 and LEG-11 stay independent.

## Done when

- [ ] `getCommitsWithBuilds` answers from fake read ports, and the exemption list of LEG-1 is empty.
- [ ] `issues.ts` answers `stats` of the Commits of an Issue and of its merge requests.
- [ ] The number of calls to the read ports does not grow with the number of Commits on a page.

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-7, LEG-9, LEG-11.

---

# LEG-13: Record the answers of the old backend to the 23 queries

The contributor of the Legacy mount must see what each query answers before any indexer exists. The old backend needs Node.js, ArangoDB 3.12 and the Foxx service, and `docker-compose.yml` of `INSO-World/Binocular` starts the three.

## Done when

- [ ] `./mvnw -pl driving/legacy -Pparity verify -Dparity.repository=<path or URL>` indexes the repository with the old backend at the pinned commit.
- [ ] The command writes one JSON answer for each of the 23 queries, read with the paging of `binocular-frontend-new`.
- [ ] A second call with an unchanged repository reuses the database of the first call.
- [ ] `./mvnw verify` without the profile `parity` starts no container.
- [ ] The pull request says for each row of the table of DEC-7 whether a recorded answer confirms the row.

## Not included

- The choice of the parity repositories (SET-3). The first recording may use any public repository on the machine of the contributor.
- A recording in the repository from data of real people (point P8)

---

To enter. Parent: "Legacy mount and parity". Label: `task`. Milestone: `v1.0`. Blocked by: LEG-1. DEC-7 does not have to be closed.

---

# LEG-14: Compare two answers and report each difference

Each parity test compares the answer of the new backend with the answer of the old backend. A difference must name its place, so that a contributor can fix it. The comparison works on two JSON texts, so it needs neither the mount nor the old backend.

## Done when

- [ ] The comparison reports each difference with the query, the JSON path and both values.
- [ ] The comparison sorts every list by one key first, and names each missing and each extra item.
- [ ] A difference passes only when the list of accepted differences holds its query, its JSON path and a reason.
- [ ] An entry of the list that no difference uses fails the run.

## Not included

- The run over the 23 queries (LEG-22)
- The content of the list, and the rule for generated ids (LEG-15)

## Start here

- `CONTEXT.md`, entry "Parity test"

---

To enter. Parent: "Legacy mount and parity". Label: `task`. Milestone: `v1.0`. Blocked by: none.

---

# LEG-22: Run the 23 parity tests against the recorded answers

Step R1 is done when each of the 23 parity tests runs against empty read ports and fails with a recorded difference (`roadmap.md`). This issue joins the recorded answers of LEG-13, the mount of LEG-4 and the comparison of LEG-14.

## Done when

- [ ] One command sends each of the 23 queries to the mount and compares the answer with the recorded answer.
- [ ] Each of the 23 tests fails with a recorded difference while the read ports are empty.
- [ ] `./mvnw verify` runs the 23 tests without the old backend and without a container.
- [ ] The build stays green while the differences are recorded.

## Not included

- The accepted differences (LEG-15)
- Real data (LEG-17 to LEG-19)

---

To enter. Parent: "Legacy mount and parity". Label: `task`. Milestone: `v1.0`. Blocked by: LEG-4, LEG-13, LEG-14.

---

# LEG-15: Apply the parity rules of DEC-7

Some fields cannot get the answer of the old backend, such as the generated ids. Other fields follow a rule of the old backend, such as the match of an account and a user. DEC-7 decides one rule for each such field. The match joins the users of LEG-6 with the accounts of LEG-7 and LEG-8.

## Done when

- [ ] Each row of the table of DEC-7 that names a rule has a test of the rule.
- [ ] Each accepted difference of DEC-7 has an entry in the list of LEG-14.
- [ ] Each accepted difference has a row in the section "Deviations from the Legacy backend" of its domain area doc.
- [ ] The match of an account and a user gives the results of `findBestUserMatchLeve` for a recorded list of names.

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-6, LEG-7, LEG-8, LEG-14, DEC-7.

---

# LEG-16: Run Playwright against the Legacy mount with the binocularBackend data plugin

Every Playwright test of `binocular-frontend-new` uses the Mock Data plugin. No test shows that the frontend works with a real backend (constraint C4). One test that connects to the Legacy mount closes this gap for step R1.

## Done when

- [ ] One Playwright test selects the data plugin `binocularBackend`, sets the endpoint to `/graphQl`, presses "Connect!" and sees the dashboard.
- [ ] The browser console shows no error.
- [ ] CI of this repository runs the test with the pinned commit of the frontend, against the mount of LEG-4 with empty read ports.
- [ ] No file of the frontend changes outside `src/test` and the Playwright configuration (non-goal N8).

## Not included

- One test for each visualization (SHIP-3)
- The run against a complete installation (SHIP-2)

---

To enter. Parent: "Legacy mount and parity". Label: `task`. Milestone: `v1.0`. Blocked by: LEG-4, DEC-13.

---

# LEG-17: Pass the parity tests of git

Step R2 is done when the 14 git queries give the answers of the old backend for real repositories. The queries are `commits.ts` without `getCommitsWithBuilds`, and `commitsFiles.ts`, `files.ts`, `branches.ts` and `users.ts`.

## Done when

- [ ] One command indexes a repository with the old backend and with `index`, and compares the answers.
- [ ] The 14 queries pass on both parity repositories of SET-3 with the diff algorithm `myers`.
- [ ] The only differences are the accepted differences of DEC-5 and DEC-7.
- [ ] After a force-push, every query shows only Reachable Commits (constraint C17).

## Not included

- ITS and CI

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-11, LEG-12, LEG-15, LEG-22, VCS-17, VCS-18, DEC-13.

---

# LEG-18: Pass the parity tests of ITS

Step R3 is done when the 7 ITS queries give the answers of the old backend. The queries are `issues.ts`, `accounts.ts`, `accounts-issues.ts`, `mergeRequests.ts`, `notes.ts` and the two queries of `accounts-merge-requests.ts`. An ITS Source also changes git answers, such as `account` of a user.

## Done when

- [ ] The 7 queries pass on the archived GitHub repository and on the GitLab project of SET-3.
- [ ] The only differences are the accepted differences of DEC-7.
- [ ] The 14 queries of LEG-17 pass again with an ITS Source in the Project.

## Not included

- CI

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-17, LEG-21, ITS-15, ITS-17.

---

# LEG-19: Pass the parity tests of CI

Step R4 is done when the last 2 queries pass. Then all 23 queries pass, which is the first condition of constraint C4. The two queries are `builds.ts` and `getCommitsWithBuilds` of `commits.ts`, which DEC-7 moves to step R4 because the builds arrive in step R4.

## Done when

- [ ] The 2 queries pass on both parity repositories.
- [ ] The only differences are the accepted differences of DEC-7.
- [ ] All 23 queries pass.

---

To enter. Parent: "Legacy mount and parity". Label: `feature`. Milestone: `v1.0`. Blocked by: LEG-18, CIS-4.
