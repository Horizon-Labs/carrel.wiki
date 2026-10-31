# Roadmap

Each version is a [milestone](https://github.com/HannahARose/carrel/milestones) with an epic issue; progress is on the [project board](https://github.com/users/HannahARose/projects/2). Version numbers follow the rules in [[Development Workflow#versioning]].

## Toward 1.0

| Version | Contents | Epic | Gate |
| --- | --- | --- | --- |
| 0.1 | Archive format, Rust core and CLI | [#2](https://github.com/HannahARose/carrel/issues/2) | A hand-built sample archive reads cleanly in Finder and Obsidian |
| 0.2 | Ingest from the portable CLI: providers, interactive mode, releases for macOS, Linux and Windows | [#3](https://github.com/HannahARose/carrel/issues/3) | A sample of a real backlog is filed end to end and approved |
| 0.3 | Checkout, desk items and edit cards, in the CLI | [#4](https://github.com/HannahARose/carrel/issues/4) | One real project goes through a full checkout and return |
| 0.4 | Explorer and search, in the CLI | [#5](https://github.com/HannahARose/carrel/issues/5) | Any filed item can be found by browsing or searching |
| 0.5 | The Mac app, catching up with the CLI, and every interface fully capable ([Interfaces](Interfaces)) | [#84](https://github.com/HannahARose/carrel/issues/84) | The owner can do everything from the app that the CLI does |
| **1.0** | **First working release:** the Mac app plus the CLI on macOS, Linux and Windows, fully on-device | [#38](https://github.com/HannahARose/carrel/issues/38) | The owner uses Carrel daily for two weeks |

## After 1.0

| Version | Contents | Epic |
| --- | --- | --- |
| 1.1 | Librarian and discovery | [#6](https://github.com/HannahARose/carrel/issues/6) |
| 1.2 | Restructure proposals | [#34](https://github.com/HannahARose/carrel/issues/34) |
| 1.3 | macOS system integration: Finder, Share, Spotlight, App Intents | [#35](https://github.com/HannahARose/carrel/issues/35) |
| **2.0** | **iCloud, iPad and iPhone:** one archive across devices | [#7](https://github.com/HannahARose/carrel/issues/7) |
| 2.1 | Remote model tiers and the privacy filter | [#36](https://github.com/HannahARose/carrel/issues/36) |
| **3.0** | **Offline collections and sharing between archives** | [#8](https://github.com/HannahARose/carrel/issues/8) |
| 3.1 | Encryption, web snapshots, format migration tools | [#37](https://github.com/HannahARose/carrel/issues/37) |
| **4.0** | **Linux and Windows apps,** as fully capable as the Mac app; until then the CLI and interactive mode are fully capable there | [#270](https://github.com/HannahARose/carrel/issues/270) |

Later versions are a plan, not a promise; their order may change.

**Why the CLI comes first:** the core holds all the logic, so the CLI and its interactive mode exercise everything without a UI in the way, on every platform from the start. The Mac app (0.5) then catches up over the same core and providers.

The rule for scoping: **defer features, not format.** Deferred features have their fields reserved in `FORMAT.md` v1, so later versions need no archive migration.
