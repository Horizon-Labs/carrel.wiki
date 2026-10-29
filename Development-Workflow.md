# Development Workflow

All project management happens on GitHub.

| Tool | Used for |
| --- | --- |
| **Issues** | Bugs, features, tasks, research and open questions, using the issue forms. Each roadmap phase has an epic; work items are its sub-issues. |
| **Labels** | `type:` (bug, feature, docs, task, question, research, epic), `area:` (part of Carrel), `priority:` (p0–p2), `status:` (needs design, blocked) |
| **Milestones** | One per version (v0.1 … v3.1); see [[Roadmap]] |
| **Project board** | [Carrel](https://github.com/users/HannahARose/projects/2): Status (Backlog, Ready, In progress, In review, Done), Priority, Size and Milestone, with All issues, Board, Roadmap and Road to 1.0 views |
| **Pull requests** | Every change, linked to its issue |
| **Wiki** | Design and reference documentation (this wiki) |
| **GitHub Pages** | [Code documentation](https://hrose.me/carrel/) for every crate, rebuilt from `dev` on each change |

## Branches

| Branch | Purpose | How changes land |
| --- | --- | --- |
| `main` | Released versions only | Merge-commit pull requests from `dev` (releases) or `hotfix/*` |
| `dev` | Integration branch and repository default | Squash-merged pull requests from work branches |
| `feat/*`, `fix/*`, `docs/*`, `chore/*`, `research/*` | One change each, short-lived | Branched from `dev`, deleted after merge |
| `hotfix/*` | Urgent fix to a release | Branched from `main`, merged into `main`, then `main` merged back into `dev` |

`main` and `dev` are protected by rulesets: pull requests required, force-pushes and deletion blocked, review threads resolved before merge. The **CI passed** check is required: it covers formatting, clippy, tests and doctests on macOS and Linux, and a docs build that fails on broken doc links. Auto-merge is allowed.

## Flow

1. Open or pick an issue; settle design first if it is labeled `status: needs design`.
2. Move it to **In progress** on the board and branch from `dev`.
3. Open a pull request into `dev` (`Closes #N`); the board shows it **In review**.
4. Squash-merge once "CI passed" succeeds, or turn on auto-merge so GitHub merges it the moment it does; the issue closes and moves to **Done**.
5. Release by merging `dev` into `main` and tagging the merge commit (`v0.1.0`).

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
