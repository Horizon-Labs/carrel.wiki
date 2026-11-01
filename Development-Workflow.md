# Development Workflow

All project management happens on GitHub.

| Tool | Used for |
| --- | --- |
| **Issues** | Bugs, features, tasks, research and open questions, using the issue forms. Each roadmap phase has an epic; work items are its sub-issues. |
| **Labels** | `type:` (bug, feature, docs, task, question, research, epic), `area:` (part of Carrel), `priority:` (p0–p2), `status:` (needs design, blocked) |
| **Milestones** | One per version (v0.1 … v2.0); see [[Roadmap]] |
| **Project board** | [Carrel](https://github.com/orgs/Horizon-Labs/projects/1): Status (Backlog, Ready, In progress, In review, Done), Priority, Size and Milestone, with All issues, Board, Roadmap and Road to 1.0 views |
| **Pull requests** | Every change, linked to its issue |
| **Wiki** | Design and reference documentation (this wiki) |
| **GitHub Pages** | [Code documentation](https://horizon-labs.github.io/carrel/) for every crate, rebuilt from `dev` on each change |

## Branches

| Branch | Purpose | How changes land |
| --- | --- | --- |
| `main` | Released versions only | Merge-commit pull requests from `dev` (releases) or `hotfix/*` |
| `dev` | Integration branch and repository default | Squash-merged pull requests from work branches |
| `feat/*`, `fix/*`, `docs/*`, `chore/*`, `research/*` | One change each, short-lived | Branched from `dev`, deleted after merge |
| `hotfix/*` | Urgent fix to a release | Branched from `main`, merged into `main`, then `main` merged back into `dev` |

`main` and `dev` are protected by rulesets: pull requests required, force-pushes and deletion blocked, review threads resolved before merge. The **CI passed** check is required: it covers formatting, clippy, tests and doctests on macOS and Linux, a docs build that fails on broken doc links, the Swift package (XCFramework build, Swift tests, iOS Simulator build), dependency checks with `cargo-deny` (vulnerabilities, unmaintained crates, licenses and sources, as set in `deny.toml`), and a security audit of the workflows with zizmor. CI also runs weekly, so new advisories against existing dependencies show up. On `dev`, **Linked issue** is required too: the pull request must say which issue it is for. Auto-merge is allowed.

## Flow

1. Open or pick an issue; settle design first if it is labeled `status: needs design`.
2. Move it to **In progress** on the board and branch from `dev`.
3. Open a pull request into `dev` with `Closes #N` (or `Part of #N` for a piece of a larger issue) in the description. The pull request and its issue move to **In review**, or **In progress** while it is a draft, and it gets `area:` labels from the files it changes.
   Title it as a short imperative sentence saying what changes ("Add the first carrel commands: init, open, status, show and log"): no `feat:`-style prefix and no issue number, since squash merging makes the title the commit message on `dev`. Labels already record the kind and area, and the description links the issue, so the title is only checked in review, not by CI.
4. Squash-merge once "CI passed" succeeds, or turn on auto-merge so GitHub merges it the moment it does; the issue closes, and both move to **Done**.
5. Release by merging `dev` into `main` and tagging the merge commit (`v0.1.0`).

## Automation

| Workflow | What it does |
| --- | --- |
| **Project board** (`project.yml`) | Pull requests from forks get no secrets, so they're moved by hand. Adds new issues to the board in **Backlog**. Moves pull requests and the issues they close to **In review** when opened (**In progress** for drafts) and to **Done** when merged; an issue closed as completed moves to **Done**. **Ready** and **In progress** are otherwise set by hand. |
| **Labeler** (`labeler.yml`) | Adds `area:` labels to pull requests from the paths they change, as listed in `.github/labeler.yml`. |
| **Docs hygiene** (in `ci.yml`) | Spell check with typos (`_typos.toml`), Markdown lint with markdownlint-cli2 (`.markdownlint-cli2.yaml`; the sample archive is left out) and a link check with lychee. On pull requests the link check covers only links within the repository; the weekly run checks external links too. |
| **Dependabot** (`.github/dependabot.yml`) | Weekly pull requests into `dev` updating Rust crates and GitHub Actions: minor and patch updates grouped, major ones separately, each release at least a week old. Its pull requests are exempt from **Linked issue**. |
| **Pull request checks** (`pr-checks.yml`) | **Linked issue:** fails unless the description has `Closes`/`Fixes`/`Resolves`, `Part of` or `Refs` followed by an issue number, or the sidebar links an issue. Bots are exempt. |

The repository's own token can't edit a user's project, so the board workflow uses a `PROJECT_TOKEN` repository secret: a classic personal access token with only the `project` scope. Without the secret it does nothing and says so in the run's log. To set it up, create the token at [github.com/settings/tokens](https://github.com/settings/tokens), then add it under the repository's **Settings → Secrets and variables → Actions** as `PROJECT_TOKEN`.

### Rules for workflows

- Pin every action to a full commit SHA, with its version in a comment (`uses: owner/action@<sha> # v1.2.3`). Dependabot keeps them current.
- Grant only the permissions a job needs, at the job level where they differ, with a comment saying why.
- Pass event data to scripts through `env:`, never by expanding `${{ }}` inside `run:`.
- Avoid `pull_request_target`; the labeler is the exception, since it runs no code from the pull request.
- Run `zizmor .` and `actionlint` before pushing a workflow change; CI runs zizmor too.

## Versioning

Versions are `MAJOR.MINOR.PATCH`, numbered by how much the app changes for the person using it, the way iOS versions are:

| Part | When it goes up | Example |
| --- | --- | --- |
| **MAJOR** | A large change in how you use Carrel | 2.0 adds iCloud, iPad and iPhone |
| **MINOR** | A smaller feature | 1.2 adds restructure proposals |
| **PATCH** | Bug fixes only | 1.2.1 |

- **0.x until the first working version.** Each 0.x minor completes one roadmap phase, and anything may change between them. 1.0 is the first release meant for daily use.
- **Pre-releases** add a suffix: `-alpha.N` for early builds, `-beta.N` for feature-complete builds (TestFlight builds are betas), `-rc.N` for release candidates, for example `1.0.0-rc.2`.
- **One version for everything:** the apps and the CLI share the version in the Cargo workspace; the Apple build number increases with every TestFlight or App Store build.
- **The archive format is versioned separately** in `FORMAT.md` and aims never to break compatibility, so app versions say nothing about format changes.
- Releases are tagged `vMAJOR.MINOR.PATCH` on `main`, each with GitHub release notes.

See also `CONTRIBUTING.md` in the repository.
