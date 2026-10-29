# Models and Privacy

## Model tiers

| Tier | What it is | Where data goes |
| --- | --- | --- |
| 0. Built-in tools | Text extraction, OCR, git, checksums, embeddings, clustering, rules | On device |
| 1. Platform on-device model | Apple's Foundation Models; on Windows, the Windows AI APIs (later) | On device |
| 2. Local open model | MLX on Apple-silicon Macs that can run it; llama.cpp everywhere else; loaded on demand | On device |
| 3. Private Cloud Compute | Apple's attested cloud model | Minimized information only, opt-in |
| 4. External providers | Any provider, with presets for common ones | Minimized information only, opt-in |

v1 uses tiers 0–2 only. Every tier is reached through a provider ([[Architecture#providers]]), so the same tasks run on any platform with whatever tools it has.

## Device scaling

- Each device records a capability profile (memory, models, tools, power, a short self-benchmark).
- Every task has a minimum and a preferred level. Below-preferred results are re-checked later by a stronger device, which proposes improvements for approval.
- One embedding model is shared by all devices of an archive. It is chosen at archive creation and can be changed later by re-embedding in the background.

## Early benchmark

A first comparison on public test documents found Apple's on-device model good at summaries but weak at routing from folder names alone, while a 35B-class local MoE model (4-bit, MLX) routed every test document correctly at about half the time, using about 23 GB of memory. Design documents as routing context and automatic output validation came out of this.

## Privacy filter (remote tiers)

- **Network isolation:** the main app has no network access; only the network helper does.
- **Tools, not files:** remote models call read-only tools (`list_section`, `get_summary`, `ask_local`, `similarity`, `section_stats`, `ask_user`) and never receive file contents.
- **Pseudonymization:** names, emails and identifiers are replaced with placeholders on-device.
- **Sensitivity levels** limit what is described: restricted items appear only as their type and year.
- **Preview and log:** you see exactly what will be sent; everything sent is logged in the archive.
- **Results are applied locally** through the normal review screen. Remote models never move files.
- **Agent-safe CLI output** passes through the same filter.
