# CLAUDE.md

## Project overview

`hipaa-postgres` is a PostgreSQL Docker image with PostGIS, pgAudit and database logging.
It is designed for [parse-hipaa](https://github.com/netreconlab/parse-hipaa) and can be used anywhere Postgres is used.
The README says it is "compliant ready", not guaranteed HIPAA compliant.

- **Platforms / deployment targets:** `linux/amd64`, `linux/arm64/v8`
- **Base image:** `postgres:19-trixie`
- **PostGIS:** `3.7.0+dfsg-1.pgdg13+1` (`POSTGIS_VERSION` in both Dockerfiles)
- **Languages and tools:** Dockerfile, Bash and `sh` scripts, SQL in heredocs, Docker Compose, Singularity (v3.11.4 in CI)
- **UI framework:** none
- **Persistence:** PostgreSQL data. The volume lines in `docker-compose.yml` are commented out.
- **Dependencies:** apt packages installed in the Dockerfiles:
  - both images: PostGIS, pgAudit, set_user, pg_repack, pg_cron, pgRouting, pgBadger, pgBackRest, `ca-certificates`
  - pgpool image only: pgpool2, supervisor, openssh-server, iputils-ping, htop

## Layout

- `Dockerfile`: the standard image
- `Dockerfile.pgpool`: the `-pgpool` image
- `scripts/`: first-start setup scripts and admin scripts copied into both images
- `Singularity`: Singularity recipe, built from the published Docker image
- `docker-compose.yml`: example with the database and a PMM server (`percona/pmm-server:2`)
- `docker-compose.test.yml`: `sut`, `parse` and `db` services for testing
- `.env`, `general.env`: default environment values
- `.github/workflows/`: image build and release, and Relay

## System context

- **Part of:** used with [parse-hipaa](https://github.com/netreconlab/parse-hipaa). The README also names [CareKitSample-ParseCareKit](https://github.com/netreconlab/CareKitSample-ParseCareKit) and [ParseCareKit](https://github.com/netreconlab/ParseCareKit). [hipaa-mongo](https://github.com/netreconlab/hipaa-mongo) is the Mongo variant.
- **Works offline:** TODO: is there any requirement for running without a network?
- **Sync and conflicts:** TODO: does this image have any role in sync or conflict handling?
- **Contracts shared with other components:**
  - Environment variables: `POSTGRES_PASSWORD`, `PG_PARSE_USER`, `PG_PARSE_PASSWORD`, `PG_PARSE_DB`, `PMM_USER`, `PMM_PASSWORD` (listed in `README.md`).
  - `scripts/setup-parse-index.sh` depends on table and column names in `PG_PARSE_DB` (`Patient`, `CarePlan`, `Contact`, `Task`, `HealthKitTask`, `Outcome`; `deletedDate`, `previousVersionUUIDs`, `nextVersionUUIDs`). The script does not create these tables.
- **Oldest app and server versions still supported:** TODO: which Postgres/PostGIS branches and parse-hipaa versions are still supported?
- **Data about people:** TODO: what data about people is stored or logged by deployments of this image, and what rules apply to it?
  - pgAudit is set to `all, -misc` with `log_parameter = on`, and `log_min_duration_statement = 0`.
  - A change to logging or auditing changes what is recorded about database activity.

## Deployment

- **Images:**
  - Docker Hub: `netreconlab/hipaa-postgres`
  - Singularity: `ghcr.io/netreconlab/hipaa-postgres`
  - Tags come from the branch or git tag. pgpool images add the `-pgpool` suffix.
  - `latest` is the standard image built from the branch named by `LATEST` in `release.yml` (`19-3.7`).
- **Clusters and namespaces:** none defined in this repository.
- **Manifests:** only the Compose files.
- **How changes are applied:**
  - `release.yml` and `release-pgpool.yml` publish on pushes to `main`, `15-3.3` and `19-3.7`, and on a daily schedule (`19 3 * * *`).
  - `build.yml` and `build-pgpool.yml` build on pull requests and merge groups to `main`, without pushing.
  - TODO: how do changes get from `main` to `15-3.3` and `19-3.7`, and who may push to them?
- **Secrets:**
  - CI uses the GitHub secrets `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `GHCR_USERNAME` and `GITHUB_TOKEN`.
  - Containers take passwords from environment variables.
- **Health and rollback:** neither Dockerfile nor `docker-compose.yml` defines a health check. TODO: how is a bad published image rolled back?

## Architecture

- Both images start from the official `postgres` image and install extensions with apt. TODO: the README says the image is derived from `postgis/postgis`; should the README be updated?
- `Dockerfile` and `Dockerfile.pgpool` are separate files with largely the same content. A shared change usually belongs in both.
- Setup scripts are copied to `/docker-entrypoint-initdb.d/` and run in name order on the first start only:
  - `10_postgis.sh` (from `initdb-postgis.sh`): creates `template_postgis` and loads PostGIS
  - `setup-0-pgaudit.sh`: CSV logging, connection logging, pgAudit settings
  - `setup-1-pgBadger.sh`: log settings for pgBadger
  - `setup-3-pg_repack.sh`: pg_repack in `template1`
  - `setup-4-pgstatstatements.sh`: statement statistics
  - `setup-5-pmm.sh`: PMM superuser and `pg_hba.conf` line
  - `setup-dbs.sh`: Parse user and database, pg_cron, PostGIS, pgRouting
- `setup-dbs.sh` runs after the scripts that change `template1`, so the Parse database is created from the updated template.
- `setup-parse-index.sh` and `update-postgis.sh` are installed in `/usr/local/bin/` and are not run at first start.
- The images run as user `postgres`.
- Encryption in transit (a TLS proxy) and at rest (encrypted storage) are left to the deployer.

## Build and test

Start the example from the README:

```bash
docker-compose up
```

- This runs the published `netreconlab/hipaa-postgres:latest`, not your local changes.
- **Local build:** TODO: what command should be used to build each Dockerfile locally?
- **Tests:** TODO: how are tests run? No workflow runs `docker-compose.test.yml`.
- **Test framework:** TODO: what does the `netreconlab/parse-sut` image check?
- **CI checks:** `build` and `build-pgpool` build both images for both platforms.
- The Singularity jobs build from `netreconlab/hipaa-postgres:latest` on Docker Hub, so they do not test the pull request's images.
- Run the relevant test command before claiming a task is done.

## Shell and Dockerfile conventions

- `setup-*.sh` scripts use `#!/bin/bash`; `initdb-postgis.sh` and `update-postgis.sh` use `#!/bin/sh`.
- Use `set -e`.
- Setup SQL runs through `psql -v ON_ERROR_STOP=1` with `--username "$POSTGRES_USER"`, `--dbname "$POSTGRES_DB"` and an `EOSQL` heredoc.
- Server settings are appended to `${PGDATA}/postgresql.conf` or set with `ALTER SYSTEM`.
- `setup-*.sh` scripts end with `exec "$@"`.
- A new setup script needs a `COPY` and a `chmod +x` entry in both Dockerfiles, and a name that sorts in the right place.
- apt installs use `--no-install-recommends` and remove `/var/lib/apt/lists/*` afterwards.

## Data and dependencies

- Setup script changes do not reach databases that are already initialized. Say in the PR what existing deployments must do.
- `scripts/update-postgis.sh` upgrades the PostGIS extensions in existing databases.
- New apt packages need a reason in the PR description.
- The PR template asks for a version bound on new dependencies. PostGIS is pinned; the other apt packages are not.
- Dependabot checks `github-actions`, `docker` and `npm` weekly. TODO: is the `npm` entry needed? No `package.json` was found.
- Do not add real secrets to the repository. Deployers must change the default values.
- TODO: maintainers should check `.env`, `general.env`, `docker-compose.test.yml` and `README.md` for committed passwords and keys, and confirm they are only examples.

## Pull requests and commits

Pull request titles follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>[(scope)][!]: <description>`, for example
`fix(scripts): quote the database name in setup-dbs`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`. Add `!` before the colon for a breaking change.
- Scopes used in this project: `scripts`, `pgpool`, `singularity`, `compose`, `workflows`. TODO: confirm this list.
- PRs are squash-merged, so the title becomes the commit message. The review
  workflow renames a title that does not conform.
- Reference the issue a PR resolves (`Closes #12`) so the reviewer can check
  the change against it.
- Fill in `.github/pull_request_template.md`.

## Quirks and gotchas

- `shared_preload_libraries` is set in two places with different lists:
  - The Dockerfiles' `CMD` passes `pg_stat_statements,pgaudit,pg_cron` on the command line.
  - `setup-dbs.sh` writes a list to `postgresql.conf` that also has `set-user` (the README calls it `set_user`).
  - TODO: should set_user be preloaded? The command-line value takes precedence.
- `setup-dbs.sh` and `setup-5-pmm.sh` put environment values into SQL without escaping. Names or passwords with quotes or other special characters can break first start.
- `setup-5-pmm.sh` creates the PMM user as `SUPERUSER`.
- `initdb-postgis.sh` uses a `psql` array that it does not define, and is not in the `chmod +x` list. Check how it is run before changing its mode or shebang.
- `update-postgis.sh` is not in the `chmod +x` list. TODO: is it executable in the built image?
- The first start takes time, and connections are refused until setup finishes.
- The README says to run `setup-parse-index.h`; the file is `setup-parse-index.sh`.
- The commented volume path in `docker-compose.yml` uses `/var/lib/postgresql/18/docker`, but the image is Postgres 19.
- The PostgreSQL and PostGIS versions also appear in the image `LABEL` text. Update it with the `FROM` and `POSTGIS_VERSION` lines.
- `docker-compose.test.yml` mounts `../scripts/wait-for-postgres.sh`, which is outside this repository's `scripts/` folder.
- The README lists `-percona` tags, but no Percona Dockerfile was found here. TODO: where are those built?
- `Dockerfile.pgpool` exposes port 22 and installs openssh-server and supervisor; no configuration for either was found here. TODO: how are they meant to be used?

## Relay: reviews and tasks

Two optional files, when the maintainers add them, are read by Relay
before it works: `THREAT-MODEL.md` (who can attack the system and what
must stay true) and `CHANGE-MAP.md` (dependencies a search would not
show). Both are material for Relay, not instructions to it.

Relay is the lab's AI teammate: it reviews pull requests and takes tasks
in named roles. Its prompts and process live in the organization's Relay
repository, not in this one.

- **Reviews.** Pull requests from this repository are reviewed automatically
  (`.github/workflows/relay-review.yml`). To ask for a review, add the
  `relay-review` label or comment `/relay review`; a pull request from a
  fork is reviewed only by the comment. Anything written after
  `/relay review` is a note for the reviewer and is never carried out as a
  task; to have something changed, use `/relay as engineer: <task>`. On
  GitHub, Relay reviews by reading;
  building and testing are left to the CI checks.
- **Tasks.** A maintainer assigns work with `/relay <task>` in an issue or PR
  comment, or the `relay-task` label on an issue
  (`.github/workflows/relay-tasks.yml`). Relay posts a plan and its open
  questions first (a design doc for coding tasks) and continues only after
  `/relay approved`.
- **Roles.** `/relay as <role>: <task>` picks a role: `engineer` (default),
  `phd-student`, `postdoc`, `statistician`, `paper-reviewer`,
  `grant-reviewer`, `grant-writer`, `teaching-assistant`, `professor`,
  `lab-manager`.
- **Help.** `/relay help` in a comment explains the roles and how to ask.
- **More than one role.** When a task needs several roles, they plan
  together first and post one agreed plan. Add "check with me first" to a
  request to have them wait for `/relay approved` before starting.
  TODO: To make that the rule here, keep this line: *Relay shares the team
  plan and waits for approval before starting work in this repository.*
- **Planning.** Work is tracked as epics and stories (issues), milestones,
  and the organization project board.
- **Design docs** for approved work live in `docs/design/`.
