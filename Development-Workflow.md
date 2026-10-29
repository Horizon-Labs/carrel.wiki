# Development Workflow

All project management happens on GitHub.

| Tool | Used for |
| --- | --- |
| **Issues** | Bugs, features, tasks, research and open questions, using the issue forms. Each roadmap phase has an epic; work items are its sub-issues. |
| **Labels** | `type:` (bug, feature, docs, task, question, research, epic), `area:` (part of Carrel), `priority:` (p0–p2), `status:` (needs design, blocked) |
| **Milestones** | Releases: v1.0, Beta 2, Beta 3 |
| **Project board** | [Carrel](https://github.com/users/HannahARose/projects/2): Status (Backlog, Ready, In progress, In review, Done), Phase, Priority and Size, with All issues, Board, Roadmap and v1.0 views |
| **Pull requests** | Every change, linked to its issue |
| **Wiki** | Design and reference documentation (this wiki) |

## Branches

| Branch | Purpose | How changes land |
| --- | --- | --- |
| `main` | Released versions only | Merge-commit pull requests from `dev` (releases) or `hotfix/*` |
| `dev` | Integration branch and repository default | Squash-merged pull requests from work branches |
| `feat/*`, `fix/*`, `docs/*`, `chore/*`, `research/*` | One change each, short-lived | Branched from `dev`, deleted after merge |
| `hotfix/*` | Urgent fix to a release | Branched from `main`, merged into `main`, then `main` merged back into `dev` |

`main` and `dev` are protected by rulesets: pull requests required, force-pushes and deletion blocked, review threads resolved before merge. CI checks become required once CI exists ([#11](https://github.com/HannahARose/carrel/issues/11)).

## Flow

1. Open or pick an issue; settle design first if it is labeled `status: needs design`.
2. Move it to **In progress** on the board and branch from `dev`.
3. Open a pull request into `dev` (`Closes #N`); the board shows it **In review**.
4. Squash-merge; the issue closes and moves to **Done**.
5. Release by merging `dev` into `main` and tagging the merge commit.

See also `CONTRIBUTING.md` in the repository.
