# Findings on an 8 GB NVIDIA card

Test PC: RTX 4060 Ti 8 GB, driver 621.40, Ryzen 5 7600X, 32 GB, Windows 11 25H2, resizable BAR on.
Title: Series S profile, DLSS off, 1920x1080 picture. Frame rates are averages of the game's own
5-second counts with more than 500 draws; a few runs each, so differences of about 1 fps are noise.
"Our earlier tree" is [VIctory-NVIDIA-8GB](https://github.com/WalkEmDownTony223/VIctory-NVIDIA-8GB-WalkEmDownTony223).

## Frame rates

| Run | Opening cutscenes | Prison cell |
|---|---|---|
| Our earlier tree | 23-24 | about 27 |
| SandBar, its defaults | 27.2 | 12-13 |
| SandBar, whole memory model off | 31.6 (picture broken, see below) | 29-30 |
| SandBar, pool mirror off (this fork) | 31.1-33.6 | 27.7-29 |
| This fork held at 30 (`--fps 30`) | 27.9-29.0 | not measured |

Held at 30, about 60-75 % of 5-second stretches reach 29 fps or more.

## What mattered

- **Pool mirror** (`VICTORY_POOL_MIRROR`): the cause of the slow cell (card about 98 % busy with it). Turning off
  only land-in-place did nothing. Turning off all four memory-model parts gave the same speed but broke a kitchen
  cutscene (speckled skin, the wall behind the character missing), so only the mirror is off.
- **Card losses**: none seen with this fork in runs of up to 10 minutes. In the earlier tree,
  `VICTORY_D3D12_BACKGROUND=0` stopped them; it is a default here too.

## What did not help

| Tried | Result |
|---|---|
| 6 GB video-memory budget, 1.5 GB memory-arena limit, memory saver (with the mirror on) | cell still 12-14 fps |
| `VICTORY_TEXTURE_SOFT_MB=2000`; residency priority with a 1.5 GB arena limit | no change in fps or card memory |
| `VICTORY_SUBMIT_FRAMES=1` or `3` | none |
| `VICTORY_PLACED_READS=1`, `VICTORY_PLACED_FILLS=1` | none; refused submissions unchanged |
| `VICTORY_LAND_IN_PLACE=0` | refused submissions fall from 0.59 to 0.01 a frame, frame rate unchanged (28.7 fps) |

## Flashing (2026-12-02)

Recorded walks (every frame the screen grabber caught, about 20 a second) found one-frame faults: black wedges on
the ceiling and floor, black patches on walls, a gate vanishing. Counts vary a lot between identical walks, so only
large differences mean anything.

| Walk | Result |
|---|---|
| Previous defaults | large faults (hundreds to thousands of flagged blocks), 39-124 events |
| Old tree's texture settings | worse |
| Conservative timing only | no change |
| Two timing shortcuts off (relay, card steps) | worse, 15 fps |
| Threaded translation off | worse |
| Arena upload off / card pools off | broke characters and walls / partial |
| Memory model off except arena upload, one frame ahead | 38-42 events, all small (max 61 blocks), 28 fps |

The last row is now the default.

### Black wedges at the cash store (open)

The prologue's cash-store robbery waits at "Hold to aim" with the camera still, so every flash there is a fault.
Single frames with a large dark wedge beside the counter sign, in 65-300 s of recording per run:

| Variant | Runs | Frames with a wedge, per run |
|---|---|---|
| Haze correction off (`VICTORY_HAZE=1`) | 4 | 0, 0, 0, 0 (of 880-2,591) |
| Haze correction on (default, 0.15) | 2 | 110 of 4,871; 0 of 897 |
| On, nearly no thinning (0.999) | 1 | 65 of 2,608 |
| On, with an indirect flush added (does nothing at default settings) | 2 | 0 of 2,334; 23 of 1,105 |
| On, only the texture state moves, nothing thinned (test build) | 3 | 25 of 1,092; 25 of 1,107; 20 of 876 |
| On, plain barriers instead of the state tracker's (test build) | 3 | 2 of 1,390; 18 of 869; 1 of 1,402 |
| On, no state moves at all (test build) | 3 | 3 of 867; 1 of 1,112; 16 of 1,414 |
| On, only the textures looked up, nothing recorded (test build) | 2 | 0 of 1,322; 1 of 1,356 |

What this says: the wedges show with the haze pass present and have not shown with it off. Neither the amount of
thinning, nor the state moves alone, nor the dispatch alone explains them. Looking the textures up without recording
anything nearly removes them, so it is the recording at that point in the frame that brings them out, whichever part
is recorded. None of the test builds is a fix, so none was kept. Rates vary a lot from run to run; one run proves little here.

If the wedges bother you more than the veil in the day room, `--set VICTORY_HAZE=1` turns the correction off.

**Correction:** this page briefly said these wedges were fixed by an indirect flush. They were not.

### Seen at the same time, not fixed

- At the cash store the sunlit surfaces glow white. Public console footage of the same moment shows the same, so
  this is the game's own look. The fault there is the rare single frame drawn without the glare (about one in
  150 s).
- One-frame thin stretched lines at the cell window (also seen before the fix).
- Long play not checked.
- The game itself sometimes crashes (it writes its own crash report, which the runtime keeps from being sent).
  Seen in several test runs, including ones from before the haze correction; the cause is not known. The three
  crash dumps looked at are the same stop: `+0xa1fa8e` (see [crash-addresses.md](crash-addresses.md)).

## The boat checkpoint (2026-12-02)

First runs of the "Follow the plane" boat scene on this fork: the cutscene, then scripted driving,
with the game capped at 30 fps. Averages of the one-second frame-rate lines in each part; the
drives take different paths, so runs differ by several fps on their own.

| Settings | Cutscene | Driving | Parked at the dock |
|---|---|---|---|
| Defaults (three runs; cutscene also from a fourth) | 26.9-28.2 | 25.0 / 28.9 / 25.3 | 24.9 / 29.8 / 26.6 |
| Memory-model parts on (two runs) | 27.5 / 28.0 | 25.1 / 24.2 | 30.1 / 23.2 |

"Parts on" is card pools, heap hooks, card fills, land-in-place, no-guards, heap pass at submit and
two frames ahead; the pool mirror stayed off. They gave no gain in frame rate, so they stay off.

With the defaults the water, boat and characters looked right in sampled screenshots, and no black
flash was found in the recordings (the detector's three hits showed no fault when looked at). One of the two
runs with the parts on showed a large black patch flashing for single frames beside the boat among
the mangroves. No default run stopped at that spot, so whether the parts cause it is not known.

## ProjectLeonida/mandy, checked again (2026-12-02, at f3865cae8)

- **Taken:** physical-page writes kept for the next one-shot skin or clothing bake are now joined
  when there are too many, not dropped (mandy 2ab0b4b9d, after TaynanGT's fix in
  TaynanGT/Vice-Tay). Dropped writes leave a bake reading old texture bytes. Its test passes; whether
  this PC ever reaches the limit in game has not been observed.
- **Two switches mandy turns on** that exist here but are off (`VICTORY_STORE_BESIDE=1`,
  `VICTORY_TITLE_PRIORITIES=0`): no gain. Standing in the prison cell, uncapped, median frame 32.5 and
  34.6 ms without them, 32.3 and 34.4 ms with them. Left off.
- Of those six runs, two stopped with the `+0xa1fa8e` crash (one with the switches, one without).
- Not taken: its per-heap list of physical-page writes (this title binds one view heap).

## Dark water, refused textures and exit logging (2026-12-02, night)

### The sea was darker than it should be

This fork leaves two water-light programs (`5dc3b25986622949`, `6f225b641c5b0708`) out on 32-lane
cards, because its authors reported dark squares with them. Without them the sea on this PC is a
dark navy; with `VICTORY_WATER_LIGHT=1` it is turquoise. `victory play` now sets it. The boat scene
held 30.0 fps both ways in a same-view comparison (one run each), and six later drives with it on,
past the bridge, rocks and mangroves, showed no dark squares in the screenshots looked at (four of the six).
The F1 menu's WATER LIGHT row turns it off.

### First-time textures were refused while room was free

On a full card the limit that keeps 512 MB free counted space already set aside for textures, and
still empty, as used. In the boat scene about 200,000-800,000 first uploads per run were refused
this way. A texture that fits a free part of that space is now let in
(`VICTORY_CAP_FREE_PARTS=0` restores the old rule).

| Boat scene, held at 30 | Before | After |
|---|---|---|
| First uploads refused, same-view runs (two each) | 480,000 and 526,000 | 17 and 4,760 |
| Same view | 30.0 fps | 30.0 fps |
| Driving (three runs each) | 25.8 / 25.8 / 27.7 fps | 25.6 / 26.0 / 26.4 fps |
| Parked at the dock (three runs each) | 21.9 / 26.3 / 28.4 fps | 22.1 / 23.7 / 24.4 fps |
| Card memory in the same view | about 6,860 MB | about 6,990 MB |

The drives take different paths, so those rows overlap and show no clear cost; a small one at the
dock is not ruled out. **A better picture is not established:** flat neon-green foliage appeared in
one cutscene frame in one of five runs without the change and in none of five with it.

### A crash when starting to drive the boat

A player saw the game close just after taking the wheel, with nothing in the log, no crash record
and no Windows event. It did not happen again in later scripted drives, including one with real
mouse and keyboard input, so the cause is unknown. The title's exit calls and the mouse hooks now
write a line and flush the log before ending the process, so a repeat should leave a trace.

## Shader signature names (2026-12-03)

Ported from ProjectLeonida/mandy (6641b9945). The shader container we write now gives every input and
output element its own copy of its name in the validation table, instead of sharing one copy between
elements with the same name. The newer DirectX validator rejects the shared form for some barycentric
pixel programs. The shader tests pass with that validator (549 passed, 14 ignored) and the new test
for the name table is included.

Checked in game: one prison cell run, 30.0 fps median, no crash; the same 3 recorded pipelines have no
host pipeline as before. No visible change or frame rate change is claimed.

## SandBar 0.3.1 merged (2026-12-03)

Upstream SandBar up to 004eef617 is now in this fork, with our defaults kept.

| Measured here | Before the merge | With 0.3.1 |
|---|---|---|
| Prison cell, uncapped, median | 29.1 and 30.0 fps (two runs) | 31.4-32.2 fps (six runs) |
| Card memory in the cell | about 7.2 GB | about 5.8 GB |
| Boat scene, same view, held at 30 | 30.0 fps | 30.0 fps |
| Boat driving, held at 30 | 25.6-27.7 fps | 26.0 and 30.0 fps (two runs, different views) |

* The memory saving comes from upstream's `VICTORY_POOL_SMALL=1`: with `0` the card held 6.9-7.0 GB
  against 5.9-6.1 GB (three runs each at the boat).
* **`VICTORY_EXACT64` is off here** (upstream: on). With it on, eyeglasses and a pale object glowed
  white in the prologue's interrogation, in two of two runs. It runs 19 programs in the title's shader
  file that are otherwise left out on a 32-lane card (the build before the merge left them out too).
  `--set VICTORY_EXACT64=1` runs them.
* **Your F1 menu choices do not carry over:** upstream now reads
  `%LOCALAPPDATA%\victory\sandbar-settings.txt`, not `victory-settings.txt`.
* A 12-minute scripted prison walk had no crash.

Not fixed: the title crash at `+0xa1fa8e` still happens (one of three cell runs one evening). A boat in
one cutscene was drawn black in two of about ten runs with the merged build and in none of six repeats
made to find it; none of 17 earlier runs showed it. Its cause is unknown.

## 6 GB video-memory limit, retested without the mirror pool (2026-12-03)

Prison cell, uncapped, three runs each, interleaved (RTX 4060 Ti 8 GB, Series S).

| setting | fps (median of the last 90 s) | card memory in use | status lines with no texture room |
|---|---|---|---|
| default (budget about 6.9 GB) | 32.2 / 32.0 / 31.9 | 5.8 GB | about 1 in 7 |
| `VICTORY_VRAM_BUDGET_MB=6144` | 31.3 / 31.8 (a third run crashed) | 5.35 GB | 4 to 7 in 10 |
| the same with `VICTORY_MEMORY_CARD_MB=1536` | 32.1 / 32.3 / 32.0 | 5.33 GB | about 7 in 10 |

The limit frees about 450 MB and gains no speed, and textures wait for room much more often. Not made a
default. The crashed run was the `+0xa1fa8e` stop ([crash-addresses.md](crash-addresses.md)).

## The `+0xa1fa8e` stop is survived (2026-12-03)

Part of an array the game builds each frame gets overwritten by what reads as vertex data, and the game then stops on
an index taken from it. The guard and what is known are in [crash-addresses.md](crash-addresses.md). A first version
of the guard never fired, because the runtime rewrites the instruction just before the faulting one. No frame rate
change is expected: the guard only runs when the game would have stopped (32 fps in the cell after the test above,
diagnostics build, no cap).

For finding the writer, diagnostics builds have `VICTORY_LAND_WATCH=<rva>:<len>`, which reports copy-backs over
entries that look live, and `VICTORY_CRASH_SAVE=@<rva>:<len>`, which saves what a pointer points to at a crash.

## Open

- Dips below 30 come in shots with 4,000-5,000 draws; the processor's frame preparation (copies, waits) grows there.
- Small black flashes reported by a player; the log shows the card often out of room for new textures and blank
  stand-ins in their place. Not yet confirmed as the cause.
- The card often sits 100-200 MB over its video-memory budget.
- Not tested: long play sessions, DLSS.
