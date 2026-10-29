# Design Principles

These principles settle conflicts between features. When two collide, the earlier one wins.

1. **Readable without the app.** Anyone with a file browser and a Markdown reader can understand the archive: what each collection is for, what each item is, and what happened to it.
2. **Self-contained.** Everything Carrel needs to understand an archive lives inside it. Delete the app, move the folder to a new computer, install a fresh copy, and carry on.
3. **Respect existing structure.** Repositories and other structured folders are stored whole and never altered inside. Some folders are kept intact simply because the owner prefers it.
4. **Private by default.** Documents stay on the owner's devices and are analyzed by on-device models and tools. Remote models are opt-in, see only minimized information, and never get file contents.
5. **Organization comes from the material.** Like a librarian, Carrel derives structure from what is actually in the archive and changes it only when the benefit clearly outweighs the cost of moving things.
6. **The owner is the expert.** A well-chosen question is often better than a guess, and answers are remembered.
7. **Portable core, native where it runs.** The core and the CLI run on macOS, Linux and Windows. On each platform Carrel uses the native tools where they exist (on Apple devices: Foundation Models, MLX, PDFKit and Vision) for better results, speed and smaller downloads, and loads portable tools where they don't. The Apple apps should feel like a missing piece of macOS, iPadOS and iOS.
8. **Scale with the device.** Every device can do every operation; stronger devices do it better and improve results from weaker ones.
