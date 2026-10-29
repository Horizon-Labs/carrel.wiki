The `carrel` command does everything the app does, with JSON output for scripts. v0.1 has the first commands; more arrive with each version.

## Install from source

```bash
cargo install --path crates/carrel-cli
```

Or run it from a checkout with `cargo run --bin carrel -- <command>`.

## Commands

| Command | What it does |
| --- | --- |
| `carrel init [PATH] [--name NAME]` | Creates an archive (in the current folder if no path is given) and records its first history commit. `--allow-existing-files` creates it in a folder that already has files; they become uncataloged. Run inside an existing archive that has no history yet, such as one made by hand or by another program, it starts the history instead. |
| `carrel open [PATH]` | Chooses the archive to use when you run commands outside one. With no path, shows the current choice. |
| `carrel status` | Summarizes the archive: identity and format, items by kind, cards with problems, the latest change and who is writing. |
| `carrel show ITEM` | Shows an item's card. `ITEM` is the item's identifier, or the path of the item or its card (relative to the current folder or the archive root). |
| `carrel log [-n COUNT]` | Lists recorded changes, newest first. |
| `carrel ingest PATH... [--each \| --whole] [--dry-run]` | Proposes filing files and folders. Each argument is one item, and `--each` makes each entry in a folder its own item (folders named Downloads, Desktop or Inbox ask which you mean). For every new item it reads the text, drafts a card with the best text model available, and chooses a collection: your routing rules first, then the model, one level at a time, asked twice; poor or uncertain fits go to Holding. Each result is saved as a proposal for `carrel review`, and nothing moves until one is approved. Exact duplicates of archived items, or of others in the batch, are reported instead of proposed. `--dry-run` shows the plan without saving it. |
| `carrel review [--all]`, `carrel review show ID`, `carrel review reject ID...` | Lists proposals to file items, grouped by where they'd go, with their confidence; shows one (the card it would write, the destination and why); or rejects them, leaving the items where they are. IDs can be shortened to their last 8 characters, as the list shows them. Approving and holding arrive with filing. |
| `carrel providers` | Lists the providers on this device (text models and text extraction), what each offers, and which Carrel would use. Providers are programs named `carrel-provider-<name>` beside `carrel` or on `PATH`; see [docs/providers.md](https://github.com/HannahARose/carrel/blob/dev/docs/providers.md). |
| `carrel --version` | Prints the version and the archive format it writes. |

## Providers on a Mac

`carrel-provider-apple` gives Carrel Apple's native tools: so far, Apple's on-device model, PDF text through PDFKit, and OCR for images and scans through Vision. Build and install it from the repository:

```bash
swift build -c release --package-path apple/CarrelProviders --product carrel-provider-apple
```

```bash
cp apple/CarrelProviders/.build/release/carrel-provider-apple ~/.cargo/bin/
```

Then `carrel providers` lists it. Release builds will include it (#46).

## Local open models (any platform)

`carrel-provider-llama` runs open models through llama.cpp on macOS, Linux and Windows. Building it needs `cmake` (`brew install cmake` on a Mac):

```bash
cargo install --path crates/carrel-provider-llama --locked
```

Put a `.gguf` model in Carrel's models folder (`~/Library/Application Support/Carrel/models` on macOS, `~/.config/carrel/models` elsewhere, or `CARREL_MODELS_DIR`); `carrel providers` then lists it. A small instruct model such as Qwen2.5 0.5B Instruct (about 470 MB) is enough to try it. On a Mac with Apple Intelligence, Apple's model stays first (priority 100 against 50), and llama.cpp takes over what it can't handle.

## Which archive

Commands use, in order:

1. `--archive PATH`;
2. the archive containing the current folder;
3. the archive chosen with `carrel open`.

## Output for scripts

Add `--json` to any command for one JSON value on standard output. On failure, `--json` prints `{"error": "…"}` to standard error.

| Exit status | Meaning |
| --- | --- |
| 0 | Success |
| 1 | The command failed (for example, no such item, or the archive is being changed by someone else) |
| 2 | Usage mistake (unknown command or option) |

## What it keeps on this device

The CLI keeps two small files outside any archive, in `~/Library/Application Support/Carrel` on macOS or `~/.config/carrel` elsewhere (`$XDG_CONFIG_HOME` is respected). Set `CARREL_CONFIG_DIR` to use another folder, as the tests do.

- `identity.json`: this device's identifier and the person using it, created on first use and recorded in every history commit.
- `cli.json`: the archive chosen with `carrel open`.

## Writing safely

Commands that change an archive take the writer lock (`_System/writer.lock`, [FORMAT.md §8.4](https://github.com/HannahARose/carrel/blob/dev/FORMAT.md)) for as long as they write, so two programs never change it at once. `carrel status` shows who holds the lock. A lock file is only safe while one device uses the archive, so the CLI warns when an archive is in iCloud Drive or another synced folder.
