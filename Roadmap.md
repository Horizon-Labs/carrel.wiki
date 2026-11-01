# Roadmap

Each version is a [milestone](https://github.com/Horizon-Labs/carrel/milestones) with an epic issue; progress is on the [project board](https://github.com/users/HannahARose/projects/2). Version numbers follow the rules in [[Development Workflow#versioning]].

## Toward 1.0

| Version | Contents | Status | Epic | Gate |
| --- | --- | --- | --- | --- |
| 0.1 | Archive format, Rust core and CLI | Done | [#2](https://github.com/Horizon-Labs/carrel/issues/2) | A hand-built sample archive reads cleanly in Finder and Obsidian |
| 0.2 | Ingest from the portable CLI: providers, interactive mode, releases for macOS, Linux and Windows | [Released](https://github.com/Horizon-Labs/carrel/releases/tag/v0.2.0) | [#3](https://github.com/Horizon-Labs/carrel/issues/3) | A sample of a real backlog is filed end to end and approved |
| 0.3 | Checkout, desk items and edit cards, in the CLI | [Released](https://github.com/Horizon-Labs/carrel/releases/tag/v0.3.0) | [#4](https://github.com/Horizon-Labs/carrel/issues/4) | One real project goes through a full checkout and return |
| 0.4 | Explorer and search, in the CLI | [Released](https://github.com/Horizon-Labs/carrel/releases/tag/v0.4.0) | [#5](https://github.com/Horizon-Labs/carrel/issues/5) | Any filed item can be found by browsing or searching |
| 0.5 | The Mac app, catching up with the CLI, and every interface fully capable ([Interfaces](Interfaces)) | [Released as 0.5.1](https://github.com/Horizon-Labs/carrel/releases/tag/v0.5.1) | [#84](https://github.com/Horizon-Labs/carrel/issues/84) | The owner can do everything from the app that the CLI does |
| 0.6 | The librarian and discovery, better questions, reminders, and every setting and card field in every interface. **Also restructure proposals and crawlers,** planned for 0.7 and built in time for this release. | [Released](https://github.com/Horizon-Labs/carrel/releases/tag/v0.6.0) | [#6](https://github.com/Horizon-Labs/carrel/issues/6), [#34](https://github.com/Horizon-Labs/carrel/issues/34) | The librarian's ([v0.6 gate](https://github.com/Horizon-Labs/carrel/blob/dev/docs/v0.6-gate.md)) and restructuring's ([restructure gate](https://github.com/Horizon-Labs/carrel/blob/dev/docs/v0.6-restructure-gate.md)) |
| 0.7 | macOS system integration: Finder badges and actions, Add to Archive and Share, Quick Look, Spotlight, App Intents ([design](https://github.com/Horizon-Labs/carrel/blob/dev/docs/design/macos-integration.md)); and restructure proposals that find more to propose ([#435](https://github.com/Horizon-Labs/carrel/issues/435)) | In progress: most of it is on `dev`; around Nov 3 | [#35](https://github.com/Horizon-Labs/carrel/issues/35) | Filing, finding, checking out and returning from Finder, Share, Spotlight and Shortcuts for a week ([v0.7 gate](https://github.com/Horizon-Labs/carrel/blob/dev/docs/v0.7-gate.md)) |
| 0.8 | iCloud, iPad and iPhone: one archive across devices, with a CloudKit writer lock and inboxes | Next: design to come; around Nov 10 | [#7](https://github.com/Horizon-Labs/carrel/issues/7) | The iPad completes an ingest and a return while the Mac is offline |
| **1.0** | **First working release:** the Mac, iPad and iPhone apps and the CLI on macOS, Linux and Windows, fully on-device, signed, with the deferred gates run | Around Nov 30 | [#38](https://github.com/Horizon-Labs/carrel/issues/38) | The owner uses Carrel daily for two weeks |

The dates are rough targets (set 2026-11-01), from the pace so far, and they're also the milestones' due dates. 1.0's includes the owner's two weeks of daily use; anything that needs the owner's devices, such as iPad and iPhone builds or CloudKit, moves with their time.

## After 1.0

| Version | Contents | Rough target | Epic |
| --- | --- | --- | --- |
| 1.1 | Remote model tiers and the privacy filter | Mid-December 2026 | [#36](https://github.com/Horizon-Labs/carrel/issues/36) |
| 1.2 | Offline collections and sharing between archives | Mid-January 2027 | [#8](https://github.com/Horizon-Labs/carrel/issues/8) |
| 1.3 | Encryption, web snapshots, format migration tools | Mid-February 2027 | [#37](https://github.com/Horizon-Labs/carrel/issues/37) |
| **2.0** | **Linux and Windows apps,** as fully capable as the Mac app; until then the CLI and interactive mode are fully capable there | Spring 2027 | [#270](https://github.com/Horizon-Labs/carrel/issues/270) |

## How the plan has changed

- **2026-10-31:** reordered to build the librarian, restructure proposals, macOS integration and iCloud with iPad and iPhone before 1.0's two weeks of daily use.
- **2026-11-01:** v0.6.0 shipped restructure proposals and crawlers along with the librarian, so v0.7 as planned was dropped and the versions after it moved up one: macOS integration became 0.7 (it was 0.8), and iCloud, iPad and iPhone 0.8 (it was 0.9).

Each milestone's gate is checked before 1.0, with the others. Later versions are a plan, not a promise; their order may change, and a release is named for what's ready when it ships.

**Why the CLI comes first:** the core holds all the logic, so the CLI and its interactive mode exercise everything without a UI in the way, on every platform from the start. The Mac app (0.5) then caught up over the same core and providers.

The rule for scoping: **defer features, not format.** Deferred features have their fields reserved in `FORMAT.md` v1, so later versions need no archive migration.
