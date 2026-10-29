# Archive Format

An archive is an ordinary folder of collections, items and Markdown cards, plus a visible `_System` folder. The archive root is also an Obsidian vault.

**The authoritative specification is [FORMAT.md](https://github.com/HannahARose/carrel/blob/dev/FORMAT.md)** (v1.0 draft, CC BY 4.0). This page is a short overview; where they differ, FORMAT.md wins.

```
Archive/                              ← archive root = Obsidian vault
  ARCHIVE.md                          ← top-level design document
  README.md                           ← how to read this archive without the app
  Active/                             ← what is currently out of the archive
    _index.md                         ← dashboard of checked-out and desk items
    Checked out/   On desk/
  Holding/                            ← items ingest couldn't place well
  Journal/2026/2026-10.md             ← monthly log of work sessions
  Research/                           ← a collection (plain names)
    _collection.md                    ← its design document, with a permanent ID
    CHANGELOG.md                      ← what moved in or out, and why
    Projects/                         ← a subcollection
      example-repo/                   ← sealed bundle, untouched inside
      example-repo.md                 ← its card
      Paper.pdf
      Paper.pdf.md                    ← card for a loose file
  _System/
    archive.json  settings.json  FORMAT.md  glossary.md  rules/
    manifests/                        ← per-item file lists with SHA-256 checksums
    history.git/                      ← metadata history (git), work tree = archive root
    inbox/<device-id>/  queue/  devices/<device-id>/
    index/                            ← search embeddings, tagged with model ID
    cache.nosync/                     ← rebuildable, not synced by iCloud
  .obsidian/
```

## Item kinds and sealing

| Kind | What the app may do |
| --- | --- |
| Loose file | Move, rename, rewrite its card |
| Open folder | Reorganize its contents |
| Soft-sealed bundle (owner marks keep-intact) | Move whole; may add a README inside (on by default, can be turned off per bundle) |
| Hard-sealed bundle (detected project: `.git`, lockfiles, `.kicad_pro`, Xcode, Fusion, MATLAB) | Move whole; never add, change or rename anything inside |

## Cards

- Every item has a card beside it: `example-repo.md` next to `example-repo/`, `Paper.pdf.md` next to `Paper.pdf` (or `name.card.md` if the plain name is taken). A file is a card only if its frontmatter starts with `carrel: card`. Nothing is written inside sealed bundles.
- **Frontmatter is app-owned, the body is the owner's.** Fields include `id` (UUIDv7), `kind`, `title`, `item`, `summary`, `tags`, typed `links`, `dates`, `sensitivity`, `sealed`, `checksum`, `manifest`, `checked_out` and `generated`. Unknown fields are always preserved.
- Programs write in the body only inside managed sections marked with HTML comments, such as `<!-- carrel:history -->`. The History section holds dated work-session entries; auto-generated entries are pending callouts until approved.
- Links between cards are standard relative Markdown links; Carrel rewrites them when items move.

## Design documents

- **`ARCHIVE.md`:** overall principles, top-level collections, the archive-wide tag vocabulary, sensitivity levels, naming conventions, custom link types and the size threshold for large items.
- **`_collection.md`:** purpose and scope, what doesn't belong, organization and naming, the card template, the collection's tag vocabulary, examples, related collections, its own change history, and a generated listing.

Models read the design documents along an item's path before filing anything.

**Navigation:** `ARCHIVE.md` links every top-level collection, and each `_collection.md` links up to its parent and down to its subcollections and cards, so the whole archive can be browsed by following links from `ARCHIVE.md`. Subcollections inherit their ancestors' tag vocabularies and should stay within three levels of the root.

## What lives outside the archive

The backup password (Keychain), per-device display preferences, and model files (re-downloadable). Everything else needed to continue on a new computer is inside the archive.
