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

## Open

- Dips below 30 come in shots with 4,000-5,000 draws; the processor's frame preparation (copies, waits) grows there.
- Small black flashes reported by a player; the log shows the card often out of room for new textures and blank
  stand-ins in their place. Not yet confirmed as the cause.
- The card often sits 100-200 MB over its video-memory budget.
- Not tested: long play sessions, DLSS.
