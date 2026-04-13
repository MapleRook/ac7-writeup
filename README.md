# AC7 Decoded + CodeHooks

Two repositories for reverse-engineering Ace Combat 7. One guesses, the other grades.

## The split

**AC7_Decoded** is the static half. Decrypted binary, extracted assets, inferred class layouts, reconstructed source tree. No running process. Everything here is inference from bytes on disk.

**AC7_CodeHooks** is the runtime half. Attaches to the live `Ace7Game.exe` via pymem, reads and writes real memory, runs hypotheses against observed state. This is where Decoded's guesses get graded.

Workflow: infer in Decoded, encode as a hypothesis in CodeHooks, verify against the running process, promote or discard.

## AC7_Decoded

**Binary handling.** Packaged assets ship under AES-256-ECB. The `.text` section is also encrypted at rest (Denuvo) and can't be recovered from disk alone. I dumped it at runtime into `text_decrypted.bin` (38 MB) and worked from there.

**Function mapping.** 203,915 function boundaries extracted from `.pdata`. Every one of them has a class home. Classes are inferred through vtable constructor chains, call-graph propagation, address-proximity clustering, and string/property fingerprinting.

**Classes.** 3,694 classes inferred, 1,020 of them with full layouts (field offsets, method lists); the rest are known-to-exist skeletons with just a size.

**Reconstructed source.** 3,356 `.cpp` files, 1,065 `.h` files, 238 MB total. Not compilable. It's a stub tree, not decompiled function bodies. You can point at any RVA in the binary and find its class home and what the signature looks like. It's a navigable map, not working source.

**Auto-validation.** On the final pass the validator caught and auto-fixed around 4,660 offset-out-of-bounds and callee-mismatch errors. Zero validation suspects remaining.

**Assets.** 24,746 extracted files (3 GB). 4,862 audio files (24 GB) from the AKPK banks. 60,955 pak entries indexed. Full PlayerPlane and Weapon DataTables decoded.

**Docs.** 83 markdown files in `docs/`, plus 10 `analysis_*_deep.md` technical references in the reconstructed tree.

Not a git repo. Single-author work.

## AC7_CodeHooks

**Core package.** `fdr/` (Flight Data Recorder). CLI entrypoint at `fdr_run.py`. Pure Python plus pymem. No Cheat Engine, no Lua.

**Hook engine.** `hooks.py` is a trampoline patcher. It places prologue patches (≥12 bytes) verified via Capstone, so the original instructions can be preserved and resumed. Each hook writes to a 16 KB shared ring buffer (512 entries × 32 bytes). Per call it captures function RVA, caller RVA, this-pointer, RDTSC timestamp, and XMM1 float arg.

**Schema.** `schema.py` holds around 40 offsets across `PlayerPlane`, `AAIPlane`, `Missile`, `Mission`, and `WeaponBase`. Each offset is a hypothesis, not a confirmed field.

**Hypothesis engine.** 18 testable claims in `hypotheses.json`. A 5-rule validator grades them: derived-vs-stored consistency, temporal continuity, bidirectional pointer integrity, range sanity, and state consistency.

**Current status.** 4 confirmed, 0 refuted, 11 untested across 15 scored claims (18 total in `hypotheses.json`; 3 aren't wired into the scorecard yet). 1 hook declared in schema (`PlayerPlane_Tick` at `0x0156E1C0`); trampoline infrastructure built, not actively installed in the latest recording. Most hypotheses are waiting on trigger conditions I can't reliably reproduce yet.

**Confirmed finds.**
- `PlayerPlane+0x1620` — speed in m/s, correlation `r=0.9908` with observed velocity (verified via `find_speed.py`)
- `PlayerPlane+0x0B30` — health (stored as HP × 10; max 12000 = 120 HP)
- `Missile+0x0438` — LifeTime countdown
- `Mission+0x0638` — PlayerPlane backref matches the discovered player pawn

**Recordings.** 9 timestamped sessions. 10 Hz adaptive sampling. JSONL structure: header, frames, hypotheses, events, footer.

## What this isn't

Not a mod framework. Not a trainer. CodeHooks is a read-mostly observation harness. It watches the game and asks it questions. Decoded is a stub map of the binary, not a decompilation. Together they let me ask "does this field actually mean what Decoded guessed it means" and get a grounded answer.

The goal is full internal documentation for the game. Point at any RVA, get back a class, a name, a behavior, and a verification status. We're not there yet. We're closer than we were.
