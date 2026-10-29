# Foundational Rules

These rules fix how items, changes and removals behave. They shape the card format and `FORMAT.md`.

| Topic | Rule |
| --- | --- |
| Outside edits | A setting with three modes. Default: every change made outside Carrel to an archived item (a Finder move, an Obsidian edit, a manual delete) is flagged for review before it is recorded. Alternatives: reconcile automatically, or treat as drift and offer to undo. |
| Identity and versions | One item = one card with a permanent ID. Edits through checkout and return are versions of the same item. Files meant to coexist (preprint and published, final and annotated) are separate items joined by a `version-of` link. |
| Removal | **Deaccession:** the item leaves and a tombstone card records what and why; still recoverable from backups. **Purge:** erased from files, history and snapshots after explicit confirmation; the log records only that a purge happened. |
| Links | Typed links: `version-of`, `part-of`, `derived-from`, `cites`, `about`, `related`, plus custom types defined in `ARCHIVE.md`. |
| Items without files | A card can describe a physical object, a URL, an email thread or something stored elsewhere. Web pages can optionally be saved as a local snapshot. |
| Encryption | Optional encrypted collections, keyed from the Keychain. Cards keep only chosen metadata. `FORMAT.md` documents decryption without Carrel. |
| Format evolution | `FORMAT.md` is versioned. A newer Carrel migrates an older archive through a reviewable proposal with a snapshot first; an older Carrel opens a newer archive read-only. |
| Multiple people | Not in v1, but history and inboxes record person plus device from the start. |
| Autonomy limit | Automation may file items and write entries once rules earn trust. Regardless of settings, Carrel never deletes, purges, restructures or sends anything off the owner's devices without asking. |
| Scale target | Smooth at about 1 million files, 10 TB and 100,000 cards. |

**Card kinds:** loose file, open folder, soft-sealed bundle, hard-sealed bundle, physical object, URL (with optional snapshot), external reference, tombstone.
