# Archive Format

An archive is an ordinary folder of collections, items and Markdown cards, plus a visible `_System` folder. The archive root is also an Obsidian vault. The authoritative spec will be `FORMAT.md` in the repository ([#9](https://github.com/HannahARose/carrel/issues/9)); this page is the overview.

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
    archive.json  FORMAT.md  glossary.md  rules/  tags/
    history/  inbox/<device-id>/  tasks/  devices/  proposals/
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

- Every item has a card beside it: `example-repo.md` next to `example-repo/`, `Paper.pdf.md` next to `Paper.pdf`. Nothing is written inside sealed bundles.
- **Frontmatter is app-owned, the body is the owner's.** Fields include `id`, `kind`, `collection`, `dates`, `location`, `tags`, typed `links`, `sensitivity`, `sealed`, `checksum_manifest`, `checked_out` and `generated_by`.
- History lives in the card as a History section of dated work-session entries. Auto-generated entries are marked pending until approved.
- Links between cards are standard relative Markdown links; Carrel rewrites them when items move.

## Design documents

- **`ARCHIVE.md`:** overall principles, top-level collections, the archive-wide tag vocabulary, sensitivity levels, naming conventions, custom link types and the size threshold for large items.
- **`_collection.md`:** purpose and scope, what doesn't belong, organization and naming, the card template, the collection's tag vocabulary, examples, related collections, its own change history, and a generated listing.

Models read the design documents along an item's path before filing anything.

## What lives outside the archive

The backup password (Keychain), per-device display preferences, and model files (re-downloadable). Everything else needed to continue on a new computer is inside the archive.
