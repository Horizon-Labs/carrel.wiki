# Architecture

## Components

| Component | Responsibility |
| --- | --- |
| **Rust core** (`carrel-core`) | Archive format, cards, manifests, history (libgit2), coordinator logic, design documents, ingest, restructure and checkout logic. Shared by every app and the CLI. |
| **FFI layer** (`carrel-ffi`) | UniFFI-generated Swift bindings; the core ships as an XCFramework. |
| **Swift connectors** | Everything platform-specific, called by the core through callback interfaces: Foundation Models, MLX (mlx-swift), PDFKit and Vision, CloudKit, file coordination and watching, Spotlight, App Intents, Finder integration. |
| **SwiftUI apps** | macOS, iPadOS and iOS. |
| **Background agent** (Mac) | A login item that owns models, the CloudKit lock, the backup schedule and file watching, so work sessions are tracked even when the app is closed. The app and CLI are its clients. |
| **`carrel` CLI** | Full participant with `--json` output. On Mac it talks to the agent; elsewhere it runs standalone with llama.cpp models and a disk lock. |
| **Network helper** | The only component allowed network access: model downloads, encrypted offsite backup uploads, and opt-in remote model calls through the privacy filter. |
| **Kopia** | Versioned, encrypted, deduplicated backups of file contents. Bundled helper on Mac. |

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
