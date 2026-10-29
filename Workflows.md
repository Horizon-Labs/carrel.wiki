# Workflows

## Ingest

Ingest places a new file or folder within the current structure. It never invents structure; anything that fits poorly goes to Holding.

1. **Intake:** drop zone, a watched Inbox folder, the Share sheet, a Finder action, the CLI, or a desk item being archived.
2. **Detect the kind:** project markers make a folder a hard-sealed bundle; regenerable folders (`node_modules`, `venv`, `build`) are left out of backups. Items over the size threshold prompt a choice: main archive, offline collection, or not archived. Re-downloadable software is flagged.
3. **Extract:** PDF text, OCR, metadata, and for bundles the folder tree, README and project files.
4. **Check duplicates** by checksum; likely duplicates are shown side by side.
5. **Classify sensitivity** on-device: public, personal, sensitive or restricted.
6. **Draft the card:** summary, type, tags (existing vocabulary first), links.
7. **Route:** owner rules first; the model chooses only among existing collections, using their design documents.
8. **Validate** every model output.
9. **Review:** proposals wait with a confidence level; sensitive items always wait.
10. **Archive:** move, verify, write the card, update listing and changelog, record history and a snapshot.

## Checkout and return

- **Checkout** copies an item to a working location (Desktop by default), saves a checksum manifest, locks the archive copy, and records the checkout in the card, `Active/` and history.
- **While out**, each work session (ended by 45 minutes without changes) produces a pending edit entry and a snapshot. Reminders: idle detection, a weekly digest and the menu bar list.
- **Return** compares the working copy with the manifest (or uses git for repositories), summarizes what changed, proposes card updates, snapshots, replaces and unlocks the archive copy, then asks what to do with the working copy.

## Desk items

Items in working folders that are tracked but not yet archived. They get cards, edit entries and snapshots, and are suggested for archiving after a period without edits.

## Restructure

A reviewable proposal to reorganize one section, made only when its benefit clearly beats its cost.

- **Signals:** many Holding or low-confidence items, overloaded or near-empty collections, tags recurring across distant collections, items often linked across branches.
- **Costs:** moves, data moved between drives, cards and links rewritten, outside references, familiar locations, recent churn.
- **Benefits:** cohesion, distinct siblings, balanced sizes, fewer poor fits, and a better **findability test** score (can a model find held-out cards by navigating the tree?).
- Approved proposals run as one change with one snapshot and are undone as a unit.

## Explore and the librarian

Browse collections and cards, discovery views (on this day, wander the stacks, timeline, archive map), and a librarian that searches cards, follows links, answers questions about documents on-device, and suggests interesting directions.
