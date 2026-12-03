# Known stops, by address

When the game stops, `%LOCALAPPDATA%\VIctory\data\7952987A\crashes.log` gets an
entry like this one:

```
VIctory: unhandled exception 0x80000003 at victory-image-b99f876b74d4a77f.dll+0x2219650
```

The part after `+` is where in the game the stop happened. `b99f876b…` is the
game's Series 1.0.2.1 executable; the addresses below are for that build. Look
for yours here before opening an issue. If it is listed, add your logs to the
issue named there rather than opening a new one.

Each entry says what is known, and nothing more. "Cause not known" means just
that.

## `+0xa1fa8e`: while the prologue streams in

- **What you see:** the game stops by itself, and its crash reporter tries to send a report (the runtime blocks it).
  An access violation, reading an address that differs from run to run.
- **Seen:** three dumps from one PC (RTX 4060 Ti 8 GB, Series S, held at 30), about two minutes after loading a save
  at the start of the prologue. Roughly 3 of 40 runs that loaded this save.
- **Cause:** not known. The memory status line just before it in the log (`the title asks the system's memory status
  ... available_mb=0`) comes from the crash reporter and is not the cause.
- **From the dumps:** the faulting instruction is `vmovss xmm1, [rsi+0x30]` in the title's function at `+0xa1f6f0`,
  which is handed a draw item (items 0xf0 bytes apart). `rsi` is an index from that item times 0xb0, added to the
  base of a global array (pointer at `0x147c177d0`). The index is garbage, so the address is unmapped or never
  committed. Stack: `+0xa1fa8e` < `+0x32972e6` < `+0x3297170` < `+0x7e5c25` < `+0x43c4591` < `+0x43c4314` <
  `+0x2215eca`. What writes the bad value is not known.
- **Eight dumps (2026-12-02 and 03):** in all eight the draw item's field at `+0xac` is a small number
  (`0x26` to `0x7c`). The function uses it to pick a 0x150-byte entry of the array whose pointer is at
  `0x147c177c0`, and takes the index from that entry's field at `+0x58`. So the bad value is in that entry
  (or the array pointer), not in the draw item. The dumps do not hold the array. One of the eight was a run
  with `VICTORY_VRAM_BUDGET_MB=6144`; the others were without it.
- **The array, saved at two later stops (2026-12-03):** part of it is overwritten by something else, records that
  read as floating-point positions and packed normals. One time about 1.6 KB over six entries, one time five other
  entries. Where that foreign data is unchanged, the entries' own bytes still show through, as they would if only
  changed bytes had been written over them. This runtime copies shader results back into title memory that way, so a
  late copy-back into reused memory is a suspect. It is **not proven**: the writer has not been caught. The array
  is rebuilt every frame in memory that shaders also write, so writes near it are normal.
- **Survived since 2026-12-03:** when this load faults, it is done again from 256 bytes of zeros, so that one draw
  item gets no transforms and the game goes on (the log says `a draw item's transforms are not there`;
  `VICTORY_SKIP_BAD_TRANSFORM=0` stops as before). The overwrite itself is not fixed: other fields of the damaged
  entries are damaged too and may show or stop something else.
- **How it was checked:** a test run had the field at `+0x58` overwritten from outside with a bad index, as in the
  dumps. The guard fired 128 times, the run lasted its full 200 seconds and the picture was intact afterwards. A
  stop that happens by itself has not yet been seen with the working guard (20 runs of the same save had none).

## `+0x2219650`: Series S with DLAA

- **What you see:** `0x80000003` during the boot screens, at every start since
  a settings change. The registers read `rdx = rdi = 0x882000` and
  `r8 = rsi = 0x10000`.
- **What it is:** the Series S game stops when its scene is DLAA's 1920x1080
  (CONSOLE: SERIES S with DLSS at DLAA, or SERIES S PICTURE: 1920X1080 (DLAA)).
- **What to do:** edit `%LOCALAPPDATA%\victory\sandbar-settings.txt`:
  - change `VICTORY_MENU_S_RES=1080` to `720`. On Series S that line sets the
    DLSS mode, so changing `VICTORY_MENU_DLSS` alone is not enough;
  - or change `VICTORY_MENU_CONSOLE=series-s` to `series-x`. Series X runs DLAA;
  - or delete the file.
- **Fix:** #750. **Reports:** #707, #710, #969, #1130, #1152, #1210, #1228.

## `+0x2237178` or `+0x2237320`: the game's package mounts

- **What you see:** within a second of the start, at `System Init`, frame 0.
  `+0x2237178` is an `0x80000003`, and `+0x2237320` a read of address 0. Both
  sit under `+0x2236dae` in the stack. In #1102's log the game opens
  `appdata0.rpf` and no other archive.
- **What it is:** the game sets up its package mounts (`packroot:/`,
  `packcache:/config`) and one step failed. This comes from a static reading of
  the function in Marvisak/VIctory#8. Upstream reproduced it by removing
  `appdata0.rpf` (Marvisak/VIctory#12). In #1102, an `appdata0.rpf` of the right
  size but other contents stopped here, and a copy from another source got
  past it.
  At `+0x2237178`, the registers `rax = rbx = rcx = 0`, `rdx = 0x66` are the ones a missing
  `appdata0.rpf` gives.
- **What to do:**
  - Keep `game_scarlett_master.exe` in the folder that holds the package's
    archives. VIctory maps the game's `G:` drive to the executable's folder. In
    #1255 the executables were at the root and the package one folder deeper,
    so the game's lookup of `G:\appdata0.rpf` missed.
  - Check the archives are there under their own names: a download's second
    copy is saved as `appdata0 (1).rpf`, which the game never opens (#1190).
  - Use the `appdata0.rpf` of the same package as the executable (#1102).
  - #1217 checks both before the start.
- **Reports:** #1102, #1190, #1255.

## `+0x1ce6e13`: the game's check of its data

- **What you see:** an `0x80000003` at `System Init`, frame 0, right after the
  first archives open, often right after `levels.rpf`.
- **What it is:** the game's own check of its data at start. In #474 five
  archives were cut short. In #1102 it came once a mismatched `appdata0.rpf` had
  been replaced, so other files did not match either.
- **What to do:** check the 12 archives beside the executable against the sizes
  listed in #474, and take them all from one complete copy of the package.
- **Reports:** #474, #602, #727, #1102.

## `+0x29defb1`: damaged game files of the right size

- **What you see:** an `0x80000003` one to four minutes into the start, while
  the loading screen is up. The stack is `+0x2225c03`, `+0x21b7851`,
  `+0x2afe5c3`.
- **What it is:** a lookup table of the game's own is left almost empty. In
  Marvisak/VIctory#3492, three files had the right sizes but zero-filled blocks,
  written by a download that was paused and resumed. One of them was
  `pack\story000_restofworld\story000_restofworld.rpf`, with its first 16 MiB
  zeroed. Replacing them ended the stop.
- **What to do:** check the files themselves, including the `pack` folder.
  Every `.rpf` should start with the bytes `9FPR`. #1217 checks that before the
  start. Blocks zeroed further into a file only show by comparing whole-file
  hashes with a copy known to be good.
- **Reports:** #1250.

## `+0x2215c35` or `+0x23cf683`: the game's hang watchdog

- **What you see:** a write to address 0 on a thread of the game's own (its
  thread starts at `+0x2215eca`). Before it, frames stop coming for 10 seconds or
  more: the picture freezes, and the sound may go on.
- **What it is:** the game crashes on purpose when its main loop's heartbeat
  has not changed for 30 one-second ticks (#1428 found the loop). It shows what
  stalled, not why.
- **What to do:** if it happens on the first start after a new `victory.exe`,
  the shaders are most likely being made again. Run F1, PRELOAD SHADERS (or
  `victory.exe play --preload`) once. The maintainer follows these stalls in
  #628, and #846 and #990 hold more of them. To see what the stall turns into,
  a diagnostics build can keep the game going through it:
  `--set VICTORY_POKE=71b6340:1` sets the watchdog's quit flag (#1428).
- **Reports:** #628, #846, #990, #1031, #1100, #1180, #1221, #1419.

## `+0x3e42541`: after the title screen

- **What you see:** an `0x80000003` a few seconds after pressing A on the title
  screen. The stack has 21 frames, and some registers are the same on every PC:
  `rcx = 0x1f31873945e`, `rsi = 0xf98c39ca2f0cd62a`,
  `rdi = 0x29db39a8e9fc1f17`.
- **What it is:** a check of the game's own; the cause is not known. In #345,
  another player said a corrupted game file had caused the same stop for them.
- **What to do:** check the archives as above, then add your logs to #421.
- **Reports:** #345, #421, #595, #1234.

## `+0x1dac734`: during Game Init

- **What you see:** an `0x80000003` on a thread at start, in `Game Init`, after
  the game's audio set-up. The stack is `+0x5b97b29`, `+0x63e78`, `+0x4eaa05a`,
  `+0x221c29c`, `+0x2215eca`. The registers read `rdx = 0x…00000001` and
  `r8 = r9 = 0xffffffff00000000`.
- **What it is:** a check of the game's own; the cause is not known. It has been
  seen on quite different PCs (AMD and Intel processors, 16 and 32 GB, Series X
  and Series S).
- **Reports:** #790, #1100.

Later on 2026-12-02 it stopped 2 of 6 uncapped runs standing in the prison cell. The same crash had
happened earlier that day before the build those runs used.
