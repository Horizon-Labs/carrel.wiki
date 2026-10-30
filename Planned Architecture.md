> How Carrel is planned to grow beyond v0.2: the Mac background agent, sync through CloudKit, and providers on Windows. [[Architecture]] describes what exists today.


## Components

| Component | Responsibility |
| --- | --- |
| **Rust core** (`carrel-core`) | Archive format, cards, manifests, history (libgit2), coordinator logic, design documents, ingest, restructure and checkout logic. Portable: builds and is tested on macOS, Linux and Windows. Shared by every app and the CLI. |
| **FFI layer** (`carrel-ffi`) | UniFFI-generated Swift bindings; the core ships as an XCFramework. |
| **Providers** | Separate programs, named `carrel-provider-<name>`, that give the core platform-dependent capabilities (text models, text extraction, OCR, embeddings) over a small JSON protocol on standard input and output: [docs/providers.md](https://github.com/HannahARose/carrel/blob/dev/docs/providers.md). See below. |
| **Swift integrations** | Apple-only features the apps need beyond providers, called through UniFFI callback interfaces: CloudKit, file coordination and watching, Spotlight, App Intents, Finder integration. |
| **SwiftUI apps** | macOS, iPadOS and iOS. |
| **Background agent** (Mac) | A login item that owns models, the CloudKit lock, the backup schedule and file watching, so work sessions are tracked even when the app is closed. The app and CLI are its clients. |
| **`carrel` CLI** | Full participant on macOS, Linux and Windows, with `--json` output and an interactive terminal mode. Uses the same providers as the apps; on a Mac with the agent running, it becomes the agent's client. |
| **Network helper** | The only component allowed network access: model downloads, encrypted offsite backup uploads, and opt-in remote model calls through the privacy filter. |
| **Kopia** | Versioned, encrypted, deduplicated backups of file contents. Bundled helper on Mac. |

## Providers

Each platform-dependent capability is an interface in the core with several providers behind it. Carrel uses native tools wherever they're available, and loads portable ones where they aren't.

| Capability | Apple (`carrel-provider-apple`) | Windows (`carrel-provider-windows`, later) | Portable, any platform |
| --- | --- | --- | --- |
| Text model | Foundation Models; MLX for larger local models | Windows AI APIs (Phi Silica), Foundry Local | llama.cpp |
| PDF text | PDFKit | none | A Rust PDF reader |
| OCR | Vision | `Windows.Media.Ocr` | Tesseract, if installed |
| Embeddings | Natural Language, Core ML | ONNX Runtime with DirectML | A small open embedding model |

- **Separate programs** so each stays native (the Apple helper is ordinary Swift, shared with the Mac app), downloads stay small (the Mac build doesn't ship llama.cpp), and anyone can add a provider by speaking the protocol.
- **Choosing:** at startup each provider reports what it can do and how well; Carrel picks the best for each capability or the one chosen in settings, and falls back when one is missing.
- **Provenance:** cards record which provider and model produced their fields (FORMAT.md §5.6), so results from a weaker provider can be redone by a stronger device later.

## History and coordination

- Metadata history (cards, design documents, rules, move log) is a git repository; file contents are in Kopia.
- **One writer per operation:** a device claims the writer role, waits until it has the latest history head, commits, records the new head, and releases the role.
- Other devices submit approvals, notes and answers through per-device inbox folders, which never conflict.

| Storage | Coordinator |
| --- | --- |
| Local disk, one device | None |
| External disk shared between computers | Atomic lock file on the disk |
| iCloud Drive across devices | CloudKit lock record (device, lease, history head) |
| Other sync services | Future coordinators |

## Backups

Session snapshots for active items; permanent snapshots at checkout, return, ingest batches and restructures; a trim offer on return. A local backup drive is optional but recommended; offsite backup is optional. Devices without Kopia keep replaced versions in a holding folder until a Mac snapshots them.
