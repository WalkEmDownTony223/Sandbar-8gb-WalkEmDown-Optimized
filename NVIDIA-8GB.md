# Sandbar-8gb-WalkEmDown-Optimized: SandBar tuned for an 8 GB NVIDIA card

A fork of [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar)
(GPL-3.0, same license; all credit for the work it builds on is theirs and their sources').

Changes, tested on an RTX 4060 Ti 8 GB (driver 621.40, Ryzen 5 7600X, 32 GB, Windows 11 25H2, ReBAR on), Series S,
DLSS off:

- `VICTORY_POOL_MIRROR=0` by default. With the mirror the prison cell ran at 12-13 fps (card ~98 % busy); without
  it 29 fps, and the opening cutscenes 33.6 fps against 27.2. Their issue 11 reports the mirror also freezes faces.
  Turning the other memory-model parts off too broke a cutscene (speckled skin, a missing wall), so they stay on.
- `VICTORY_D3D12_BACKGROUND=0` by default (card losses on this PC without it, in our other tree).
- 64 MiB stack for the pipeline compile threads (`VICTORY_PIPELINE_STACK_MIB`; idea from ProjectLeonida/mandy#2929).
- Upstream pull requests 13 (heap-group alignment, by pwu2775-dev) and 14 (test fixture, by Kilvoctu).

Later checks with the same build: two 600 s opening runs 31.1 and 31.7 fps and a cell run 27.7 fps, no card loss.

2026-12-02: the other memory-model parts (card pools, heap hooks, card fills, land-in-place, no-guards,
coming-at-submit) are off too, with one frame ahead only, to stop one-frame geometry flashes; arena upload stays on.
Haze fix ported (`VICTORY_HAZE=0.15`). Details: docs/findings-8gb.md.

2026-12-02: writes kept for a skin or clothing bake are joined, not dropped, past their limit (from
ProjectLeonida/mandy 2ab0b4b9d, after TaynanGT).

2026-12-02 night: the water-light programs are on (`VICTORY_WATER_LIGHT=1`; without them the sea is dark navy), first-time
textures that fit reserved free room are let in (`VICTORY_CAP_FREE_PARTS`), and the title's exit calls and mouse hooks log
before ending the process. Measurements: docs/findings-8gb.md.

Small sample (one PC, a few runs). `--set VICTORY_POOL_MIRROR=1277` restores the original.

Credit for the work taken from [Mandy](https://github.com/ProjectLeonida/mandy) (ProjectLeonida/mandy): its authors
Kal0s-design (with TaynanGT before them) and KelboLive; see README Credits.
