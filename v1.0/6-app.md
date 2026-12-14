Drafts of the epic "Configuration, wiring and CLI" and its issues, rewritten on 2026-12-10 for RUN-11 (issue #8). Format: [`index.md`](index), section "How to enter the issues".

---

# [Epic] Configuration, wiring and CLI

An Operator declares a Project in the configuration and runs `index`, `rebuild`, `source test` and `serve`. The commands in `driving/cli` call the inbound ports of `core`, so their tests need no store and no indexer. APP-2, APP-5, APP-9 and APP-11 wire the parts in `app`.

## Done when

- [ ] The example configuration of `README.md` starts each command.
- [ ] A person who did not write the feature runs the four commands with the docs alone (point F5).

---

To enter. Label: `epic`. Milestone: `v1.0`. Sub-issues: APP-1 to APP-11. The epic blocks no issue.

---

# APP-1: Load the Projects and their Sources from the configuration

`app` must turn the configuration of DEC-10 into the `Project` and `Source` values of `core`. A wrong configuration must stop `app` at its start with a clear message, not fail hours later in a run.

## Done when

- [ ] Config classes of `app` bind the Projects and the Sources, and `app` builds `Project` and `Source` with the Ref selection and the API base URL.
- [ ] A config class of `infrastructure/sql` binds the path of the store file.
- [ ] `app` refuses to start for an invalid configuration, such as two equal Source ids, and names the property.
- [ ] `app` rejects two Projects whose Iids share the first 48 bits (invariant 21).
- [ ] A test fails for a property without an entry in the metadata file, and each adapter with a config class can use the test.

## Not included

- The diff algorithm (VCS-18)
- A property that only one adapter uses, which belongs to the issue of that adapter

## Start here

- `modules.md`, section "Configuration properties"

---

To enter. Parent: "Configuration, wiring and CLI". Label: `feature`. Milestone: `v1.0`. Blocked by: APP-7, DEC-10. First comment:

> `app` refuses to start, and names the property, for each of these cases: no Project, a Project without a Source, two equal Source ids, a URL with a user name or a password, an unknown Provider, an unknown Ref pattern, and a placeholder of a token that names no environment variable.
>
> The pull request also says whether IntelliJ completes a property of the metadata file without the annotation processor, and settles the "Undecided:" of `modules.md`, section "Configuration properties", about it.

---

# APP-2: Serve the Legacy mount of the configured Projects from SQLite

The command `serve` must answer the frontend from the data that `index` stored. This issue wires the read ports of SQLite and the Legacy mount into `serve`. APP-9 wires the command `index`.

## Done when

- [ ] `java -jar app.jar serve` answers `/graphQl` with `driving/legacy` over the read ports of SQLite.
- [ ] A bean of an adapter exists only in the wiring of its command.
- [ ] `app` constructs the classes of `core`, and these classes carry no Spring annotation.
- [ ] The Legacy mount listens on `server.address` and `server.port`, by default on `127.0.0.1` (constraint C5).

## Not included

- `driving/web`, `driving/mcp` and `infrastructure/arangodb`: no command of v1.0 wires them
- The default Project (SHIP-2)
- The deployment view (DEC-16)

## Start here

- `app/README.md`
- `modules.md`, decision "One composition root"

---

To enter. Parent: "Configuration, wiring and CLI". Label: `task`. Milestone: `v1.0`. Blocked by: APP-1, LEG-4, STO-4.

---

# APP-3: Start and follow a run with the command index

An Operator starts an Indexing Run with `index <project>` and waits for its Run summary. The tests use fakes of the inbound ports of `core`, and APP-9 wires the command.

## Done when

- [ ] `index <project>` starts a full run, waits for its end and prints one line for each Source.
- [ ] Each outcome gives the exit code of `driving/cli/README.md`. `AlreadyActive` gives exit code 1 until DEC-11.
- [ ] `--json` prints only the Run summary as JSON on stdout, and `--quiet` prints only warnings and errors.
- [ ] Ctrl+C cancels the run, waits for its end and gives exit code 130. A second Ctrl+C ends the process.
- [ ] The output has no colour when stdout is no terminal or `NO_COLOR` is set.

## Not included

- The progress (APP-4) and the log lines of the skipped items (APP-10)
- The flag of the Run mode (RUN-10)

## Start here

- `driving/cli/README.md`, sections "Exit codes" and "Output flags"
- ADR 0007: the CLI polls the run snapshot

---

To enter. Parent: "Configuration, wiring and CLI". Label: `feature`. Milestone: `v1.0`. Blocked by: none. First comment:

> The line of a Source shows the range, the examined items, the Facts by kind and the warnings. `--fail-on-warnings` gives exit code 3.

---

# APP-4: Show the progress of the reading and of the Rebuild

A run can take hours, so the Operator must see that it moves. The Product Owner requires that the CLI shows the progress of the reading and then of the Rebuild (2026-11-26). The tests feed recorded run snapshots, so this issue needs no run.

## Done when

- [ ] On a terminal, one line for each Source kind shows the state, the items read and the total of the Provider when one exists.
- [ ] After the reading, one line shows the recomputed and the total entities of the Rebuild.
- [ ] Without a terminal, the CLI prints one plain line for each change of a state, without control characters.
- [ ] The display reads the run snapshot at most once per second.

## Not included

- An estimate of the time left (non-goal N14)

## Start here

- `use-cases.md`, row "Follow a run's progress"

---

To enter. Parent: "Configuration, wiring and CLI". Label: `feature`. Milestone: `v1.0`. Blocked by: APP-3. Covers a part of the item D6 of `kickoff.md`.

---

# APP-5: Check the configuration against the store at the start of app

After a change of the configuration, the stored projections can be out of date. At its start, `app` rebuilds such a Project. `app` also warns about Sources that the configuration renamed or dropped.

## Done when

- [ ] `app` rebuilds every entity of a Project whose configuration fingerprint changed, and stores the new fingerprint when the Rebuild completes.
- [ ] The fingerprint covers the Attribute mappings, the diff algorithm, the Author matching strategy and the ITS Sources, in any order of the configuration.
- [ ] `app` rebuilds the entities after the Rebuild marker when the marker is older than the latest run of the Project.
- [ ] `app` starts no Rebuild while an Indexing Run of the Project is active.
- [ ] `app` warns when the store holds a Source id that the configuration lacks, or a configured URL under another Source id.

## Start here

- `use-cases.md`, row `RebuildProjections`
- `indexing.md`, section "Rebuild", rows 6 and 7
- `project.md`, section "The key of a Source"

---

To enter. Parent: "Configuration, wiring and CLI". Label: `feature`. Milestone: `v1.0`. Blocked by: STO-7, VCS-18. VCS-18 binds the diff algorithm, which is a part of the fingerprint.

---

# APP-6: Add the commands rebuild and source test

An Operator needs to rebuild a Project after a change, and to test a Source before a long run. The commands call `RebuildProjections` and `TestSource`, and the tests use fakes. APP-11 wires the commands.

## Done when

- [ ] `rebuild <project>` starts a Rebuild of every entity, and shows its progress as APP-4 does.
- [ ] `source test <project> <source>` prints Reachable, Throttled with the point in time, Unauthorized or Unavailable. For `UnknownSource`, it writes a warning to stderr that names the Project id and the Source id.
- [ ] Each command gives the exit codes of DEC-11, and `index` gives the exit code of DEC-11 for `AlreadyActive`. `source test` gives the exit code of a usage or configuration error for `UnknownSource`, and `driving/cli/README.md`, section "Exit codes", records it.
- [ ] The output names the Source and holds no token.

## Not included

- The use cases (RUN-7, RUN-11)
- The wiring (APP-11)

---

To enter. Parent: "Configuration, wiring and CLI". Label: `feature`. Milestone: `v1.0`. Blocked by: APP-4, DEC-11, RUN-11. Changed on 2026-12-10: RUN-11 adds the outcome `UnknownSource` to `TestSourceResult`, and `source test` must map it (ADR 0007, section "Consequences").

---

# APP-7: Start an empty app with one command

Every later issue of `app` needs a frame that starts. `app` has no Spring Boot yet. The Product Owner decided on 2026-11-30 that each module follows the same rule for settings, so ArchUnit checks the rule from the start.

## Done when

- [ ] `java -jar` on the jar of `app` with `serve` starts a web server on `127.0.0.1:48763` that answers HTTP 404 to every path.
- [ ] No command and an unknown command print the usage and give exit code 2.
- [ ] `app/src/main/resources/application.yaml` is the only `application.yaml`, and holds only properties of Spring.
- [ ] `ArchitectureRules` rejects each way to read a setting that `modules.md` forbids, such as `@Value` or `System.getenv`.
- [ ] `app/README.md` names the packages of `app`, and the root `README.md` has a section "Run".

## Not included

- Every adapter, the command `index`, the Projects (APP-1) and the container (APP-8)

## Start here

- `modules.md`, section "Configuration properties"
- `technology-compatibility.md`, section 2: `Enable-Native-Access` for SQLite on JDK 25

---

To enter. Parent: "Configuration, wiring and CLI". Label: `task`. Milestone: `v1.0`. Blocked by: none. First comment:

> Proposal for the packages of `app`: the main class `BinocularApplication` in `at.ac.inso.busy.binocular.app`, the config classes in `config`, and one class with `@Configuration` for each wired adapter in `wiring`. Spring scans only these packages, so an adapter carries no Spring stereotype annotation, and `wiring` constructs its classes.
>
> Points of the first draft:
>
> - `ArchitectureRules` rejects `@ConfigurationProperties` outside a package `config` and in `core` or `core-testkit`, and rejects `@Value`, the `Environment` of Spring, `System.getenv` and `System.getProperty`. Each rule has an invalid fixture in `ArchitectureRulesTest`.
> - Only `app` has the plugin `spring-boot-maven-plugin`.
> - The manifest of the jar has `Enable-Native-Access: ALL-UNNAMED`.
> - A shared IntelliJ run configuration in `.run/` starts `serve`, and the item on `.run/` in `kickoff.md`, Phase 0, is ticked.

---

# APP-8: Build the container image and start it with docker compose

A contributor and an Operator start Binocular with Docker alone, without a JDK, a Rust toolchain or Node.js. This issue builds the frame of the image. VCS-15 adds the Rust library, and SHIP-2 adds the frontend and the reverse proxy (goal G8).

## Done when

- [ ] `docker compose up --build` in a fresh clone builds the image and serves on `http://127.0.0.1:48763`.
- [ ] The final image holds a Java 25 runtime and the jar, and no JDK, no source file and no Maven repository.
- [ ] `./mvnw` builds in a tree without `.git`, and still installs the git hooks in a clone and in a git worktree.
- [ ] A CI job builds the image for linux x86_64 and linux aarch64, and starts it.
- [ ] The process runs without root, and gets its settings from environment variables, such as `SERVER_PORT`.

## Not included

- The Rust library (VCS-15)
- The frontend, the reverse proxy and the clones (SHIP-2)
- Publishing an image (SHIP-6)

---

To enter. Parent: "Configuration, wiring and CLI". Label: `task`. Milestone: `v1.0`. Blocked by: APP-7. First comment:

> Probe of 2026-11-30: the build fails in a tree without `.git`, as in a container build. `./mvnw -N initialize` on the output of `git archive HEAD` ends with "git-build-hook-maven-plugin:3.6.0:configure … Could not find or initialise a local git repository".
>
> Points of the first draft:
>
> - A second build after a change of one Kotlin file downloads no dependency.
> - `compose.yml` has one service `backend`, publishes its port on `127.0.0.1` only, keeps its data in a named volume and has a health check.
> - The process ends within 10 s after `docker compose stop`, and no file holds a token.
> - `.dockerignore` leaves out `.git`, `target`, `.idea`, `.run` and `issue-drafts`.
> - The base images are pinned by digest, and Renovate updates them.
> - The section "Run" of the root `README.md` names `docker compose up --build`, and the required checks of the rulesets of `develop` and `main` gain the CI job.

---

# APP-9: Wire the command index with gix and SQLite

The first end-to-end slice needs a real `index` that reads a git repository into SQLite. This issue joins the command of APP-3, the run of `core`, the gix indexer and the SQLite store in `app`.

## Done when

- [ ] `java -jar app.jar index <project>` on the generated fixture repository stores the Facts of its Commits.
- [ ] `index` starts no web server.
- [ ] Ctrl+C on the process gives exit code 130, and the store holds the run as Cancelled.
- [ ] A bean of an adapter exists only in the wiring of its command.
- [ ] The run of `core` uses an `Executor` that `app` passes.

## Not included

- The Rebuild of the run and the answers (VCS-10)
- GitHub and GitLab (ITS-15, ITS-17)

---

To enter. Parent: "Configuration, wiring and CLI". Label: `task`. Milestone: `v1.0`. Blocked by: APP-1, APP-3, RUN-6, STO-2, VCS-2, VCS-3.

---

# APP-10: Print the skipped items, the totals and the token user

An Operator must see what a run skipped, and whether the store holds every item of the Provider (goal G4). `core` does not log, so the command `index` writes the skipped items from the Run summary.

## Done when

- [ ] `index` writes one log line for each skipped item, with its reason.
- [ ] The output shows for each Source the total of the Provider, the stored and the skipped items, the difference and the token user.
- [ ] `--json` holds the new fields.

## Not included

- The counting (RUN-9)

---

To enter. Parent: "Configuration, wiring and CLI". Label: `feature`. Milestone: `v1.0`. Blocked by: APP-3, RUN-16.

---

# APP-11: Wire the commands rebuild and source test

The commands of APP-6 must reach the use cases of `core`, the gix indexer and the SQLite store in a real process. This issue joins them in `app`.

## Done when

- [ ] `java -jar app.jar rebuild <project>` rebuilds every entity of the store of the fixture repository.
- [ ] `java -jar app.jar source test <project> <source>` prints the result for a repository, and for a path without a repository.
- [ ] The output names the API base URL of the Source and holds no token.

## Not included

- The start of a Rebuild without a command (APP-5)
- GitHub and GitLab (ITS-15, ITS-17)

---

To enter. Parent: "Configuration, wiring and CLI". Label: `task`. Milestone: `v1.0`. Blocked by: APP-6, APP-9, RUN-7. Changed on 2026-12-10: RUN-11 blocks APP-6, so APP-11 no longer lists RUN-11.
