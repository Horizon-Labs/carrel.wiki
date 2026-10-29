# Roadmap

Progress is tracked on the [project board](https://github.com/users/HannahARose/projects/2); each phase has an epic issue with sub-issues.

## Releases

| Release | Scope | Phases |
| --- | --- | --- |
| [v1.0 — Mac + CLI, on-device](https://github.com/HannahARose/carrel/milestone/1) | Archive format, ingest and review, checkout and return, edit cards, git history and undo, Kopia backups, basic explorer and search | 1, 2, 3, 4a |
| [Beta 2 — Devices and intelligence](https://github.com/HannahARose/carrel/milestone/2) | iPad and iPhone apps, CloudKit, device scaling, restructure proposals, librarian and discovery, remote tiers, system integration | 4b, 5 |
| [Beta 3 — Sharing and long-term](https://github.com/HannahARose/carrel/milestone/3) | Offline collections, packages and peer archives, encrypted collections, web snapshots, format migration tools, CLI on Linux | 6 |

The rule for scoping: **defer features, not format.** Deferred features have their fields reserved in `FORMAT.md` v1, so later releases need no archive migration.

## Phases and gates

| Phase | Epic | Gate |
| --- | --- | --- |
| 1. Archive format, Rust core and CLI | [#2](https://github.com/HannahARose/carrel/issues/2) | A hand-built sample archive reads cleanly in Finder and Obsidian |
| 2. Ingest on Mac | [#3](https://github.com/HannahARose/carrel/issues/3) | A sample of a real backlog is filed end to end and approved |
| 3. Checkout, desk items and edit cards | [#4](https://github.com/HannahARose/carrel/issues/4) | One real project goes through a full checkout and return |
| 4a. Explorer and search | [#5](https://github.com/HannahARose/carrel/issues/5) | Any filed item can be found by browsing or searching |
| 4b. Librarian, discovery and restructuring | [#6](https://github.com/HannahARose/carrel/issues/6) | The first whole-archive restructure is reviewed and approved |
| 5. iCloud, iPad and iPhone | [#7](https://github.com/HannahARose/carrel/issues/7) | The iPad completes an ingest and a return while the Mac is offline |
| 6. Sharing and long-term features | [#8](https://github.com/HannahARose/carrel/issues/8) | — |

**v1.0 is done** when the owner uses Carrel daily on a Mac for two weeks.
