# Sandbar-8gb-WalkEmDown-Optimized

[SandBar](https://github.com/SandBar-developer/VIctory-SandBar) tuned for **8 GB NVIDIA cards**. GPL-3.0 like the original; the work this builds on is theirs and their sources'.

## What this fork changes

| Change | Why |
|---|---|
| Memory-model parts off by default: card pools, heap hooks, card fills, land-in-place, no-guards, heap pass at submit; one frame ahead only (`VICTORY_SUBMIT_FRAMES=1`) | Recorded prison walks showed one-frame black wedges, missing walls and gates with them on; off, only small flickers. Upload-by-notice stays on (off, characters broke). |
| Haze fix `VICTORY_HAZE=0.15` (ported from our 8 GB tree) | Removes the brown veil in fogged rooms; the sky keeps its light. |
| `VICTORY_POOL_MIRROR=0` by default | With the mirror the prison cell ran at 12-13 fps (card about 98 % busy); without it 28-29 fps. Their [issue 11](https://github.com/SandBar-developer/VIctory-SandBar/issues/11) reports the mirror also freezes faces. (See the first row for the other memory-model parts.) |
| `VICTORY_WATER_LIGHT=1` by default | Without the two water-light programs the sea is a dark navy; with them it is turquoise, at the same frame rate on this PC. |
| First-time textures that fit already-reserved free room are let in (`VICTORY_CAP_FREE_PARTS`) | They were refused by a keep-free limit that counted that room as used. No clear change in frame rate; a picture gain is not established. |
| `VICTORY_D3D12_BACKGROUND=0` by default | The driver does no shader work in the background. In our other tree this stopped graphics-card losses on this PC. |
| 64 MiB stack for the pipeline compile threads (`VICTORY_PIPELINE_STACK_MIB`) | Guards against a stack overflow in NVIDIA's compiler (idea from ProjectLeonida/mandy#2929). |
| Upstream pull requests [13](https://github.com/SandBar-developer/VIctory-SandBar/pull/13) (pwu2775-dev) and [14](https://github.com/SandBar-developer/VIctory-SandBar/pull/14) (Kilvoctu) | Heap-group size alignment; a failing test fixture. |
| Each shader signature element gets its own copy of its name (from ProjectLeonida/mandy 6641b9945) | The newer DirectX validator rejects the shared form for some programs. No visible or frame rate change seen here. |
| SandBar 0.3.1 merged (up to 004eef617), with `VICTORY_EXACT64=0` | Cell 29-30 to 31-32 fps, card memory about 7.2 to 5.8 GB. `VICTORY_EXACT64=1` made eyeglasses glow white here. |
| The `+0xa1fa8e` stop is survived: a draw item whose transforms are not there is drawn with none (`VICTORY_SKIP_BAD_TRANSFORM=0` stops as before) | The game stopped in roughly 1 of 10 runs that loaded the prologue save. Checked in game by damaging the same field on purpose: 128 hits, the game ran on. The damage itself is not fixed. [Details](docs/crash-addresses.md). |

## Measured

RTX 4060 Ti 8 GB, driver 621.40, Ryzen 5 7600X, 32 GB, Windows 11 25H2, resizable BAR on; Series S, DLSS off.

| Scene | This fork | SandBar's defaults |
|---|---|---|
| Opening cutscenes (average) | 31-34 fps | 27.2 fps |
| Prison cell | 31-32 fps (0.3.1 merged, 2026-12-03; card about 5.8 GB) | 12-13 fps (before 0.3.0) |
| Opening, held at 30 (`--fps 30`), before the 2026-12-02 morning changes | 27.9-29.0 fps | not measured |
| Opening, held at 30, current build | 27.6 fps | not measured |
| Prison walk (recorded), current build | 27.8 fps | not measured |
| Boat scene, same view, held at 30 | 30.0 fps | not measured |
| Boat driving, held at 30 (three runs) | 25.6-26.4 fps | not measured |

For comparison, our earlier tree: 23-24 fps in the opening, about 27 in the cell. Everything tried, including what
did not help: [docs/findings-8gb.md](docs/findings-8gb.md).

**Held at 30** (`--fps 30`, opening cutscenes, five 450 s runs): average 27.9-29.0 fps; about 60-75 % of 5-second
stretches at 29 fps or more. The dips come in heavy shots (4,000-5,000 draws) where the processor's copy work is the
limit. `VICTORY_SUBMIT_FRAMES=1` or `3`, `VICTORY_LAND_IN_PLACE=0` and smaller texture budgets made no measurable
difference.

Two 10-minute opening runs and a cell run had no card loss. One PC and a few runs: your numbers will differ. Not tested yet: long play sessions and DLSS. `--set VICTORY_POOL_MIRROR=1277` restores the original behaviour. Details: [NVIDIA-8GB.md](NVIDIA-8GB.md).

The original SandBar README follows.

---

# VIctory-SandBar

VIctory-SandBar runs an Xbox Series title's own executable natively on Windows,
with its graphics translated to Direct3D 12. It continues the
[VIctory](https://github.com/Marvisak/VIctory) line of work (DLSS, frame
generation, the F1 menu), and its own focus is the memory model: the title's
memory placed in the card's memory over resizable BAR ("ReBar"), instead of
copied there every frame.

![Before and after: where the title's memory lives and what is copied](docs/images/memory-model.png)

> [!IMPORTANT]
> **Requires Windows 11 version 24H2 or newer, a GeForce RTX 30 series or newer
> card, and resizable BAR enabled.**
>
> SandBar's memory model puts the title's memory in the card's memory through
> resizable BAR ("ReBar"), using Direct3D 12 GPU upload heaps. Microsoft's runtime
> offers them only on Windows 11 24H2 (build 26100) and newer, and only when the
> **whole** of the card's memory is visible through ReBar. Windows 10 and Windows 11
> 23H2 or older never offer them, even with ReBar on. **GeForce RTX 20 and GTX 16
> cards have no ReBar support from NVIDIA**, so they cannot use it at all.
>
> - Check your Windows version with `winver`: it must say 24H2 or newer.
> - Update your graphics driver (NVIDIA 531.41 or newer is needed; use the latest).
> - In the motherboard BIOS: boot in UEFI mode with **CSM off**, and turn on **Above 4G
>   Decoding** and **Re-Size BAR Support**. An old motherboard BIOS may need an update
>   to show these options.
> - Check that the NVIDIA Control Panel's Help > System Information shows
>   **Resizable BAR: Yes** (or GPU-Z shows Resizable BAR: Enabled).
> - Still "No" on an **RTX 3060 Ti, 3070, 3080 or 3090**? Many of these cards, made
>   before spring 2021, need a graphics card firmware (VBIOS) update before ReBar
>   works: NVIDIA's
>   [Resizable BAR Firmware Update Tool](https://nvidia.custhelp.com/app/answers/detail/a_id/5165)
>   for Founders Edition cards, or your card maker's support page for its model
>   (ASUS, MSI, Gigabyte, Zotac, EVGA, Palit, Gainward, Galax/KFA2, Inno3D...). Never
>   flash firmware meant for another card. Laptops: ReBar depends on the laptop
>   maker's BIOS updates.
> - Without all of this, the game still runs, without the card pools and a little
>   slower, and says so in a message box at start.

> **No game files, code or assets are included.** You need your own legally
> obtained copy of the title. Not affiliated with or endorsed by the title's
> developer or publisher, nor by NVIDIA. See
> [docs/asset-policy.md](docs/asset-policy.md).

## Download

**[Latest release](https://github.com/SandBar-developer/VIctory-SandBar/releases)**:
a zip with `victory.exe` and the rig launcher `Play-MyRig.cmd`. No game files.

## Quick start

1. Put the zip's contents next to `game_scarlett_master.exe` in **your own
   dump** of the title's Xbox Series build v1.0.2.1.
2. Double-click `victory.exe` (or `Play-MyRig.cmd`, which checks the PC first
   and picks settings: [docs/rig-launcher.md](docs/rig-launcher.md)). Windows
   may say the publisher is unknown: "More info", then "Run anyway".
3. The first start asks once to download NVIDIA's DLSS files (about 70 MB), and
   builds every shader before the first frame. This takes a while, once per
   version.
4. Press **F1** in the game for settings, **F3** for the stats panel. Every
   setting: [docs/settings.md](docs/settings.md). SandBar saves them in its own
   `sandbar-settings.txt`; a `victory-settings.txt` from another build is not
   read, so its choices (frame rate cap, DLSS mode and the rest) do not carry over.
5. If the memory model misbehaves, turn its parts off one at a time with a line
   such as `VICTORY_POOL_MIRROR=0` in
   `%LOCALAPPDATA%\victory\sandbar-settings.txt`
   ([how](docs/memory.md#defaults-and-turning-one-off)).

## Requirements

- **Windows 11 24H2 or newer, an RTX 30 series or newer card, and resizable BAR
  on** for the memory model (see the note at the top). Windows 10, older
  Windows 11 and RTX 20 / GTX 16 cards run without it.
- A CPU with AVX2, 32 GB of RAM or more, an SSD.
- An NVIDIA GeForce RTX card (RTX 20 or later: shader model 6.6 and mesh
  shaders) with a recent driver. GTX 10 and 16 cards do not work.
- Frame generation: DLSS on RTX 40 and 50, FSR 3 (2x) on RTX 20 and 30
  ([docs/dlss.md](docs/dlss.md#frame-generation-what-your-card-supports)).
- The Series X profile fills a 10 GB card; on 8 GB, use Series S.
- Windows 10: the first start offers Microsoft's newer Direct3D 12 runtime
  (about 22 MB), which the shaders need.

## Results

One PC: RTX 3080 10 GB with resizable BAR, Ryzen 9 7900X3D.

| Profile | Before this work | Now |
|---|---|---|
| Series S, 1280x720, no DLSS, standing still | 21.7-22.7 fps, 1% low about 10 | **28.9 fps** (0.2.0: 26.0) |
| Series X, DLSS Performance to 2560x1440 | | about **21 fps** |
| Series X, DLSS Quality to 2560x1440, the prison yard (a diagnostics build) | 0.3.0 could hang at the start | **23-24 fps**, 1% low about 12 |

It also uses less memory: about 7.1 GB of video memory and 18.5 GB of RAM in
that scene. A frame takes as long as the slower of the CPU and the card; here
the card is about 84% busy. Please report
your card and frame rate. Details: [docs/memory.md](docs/memory.md#measured-results).

## Known issues

- Series X with DLSS could fail to start, or freeze so hard that only a restart
  of Windows ended it (#6, #17). Fixed in 0.3.1: DLSS's CUDA no longer takes
  52 GB of the game's address space, and a full address space is refused at once
  instead of searched without end.
- Some faces may still load gray at times (likely video memory on a 10 GB card).
  Faces that stayed frozen in their rest pose (#8, #9, #11) move again since 0.3.0.
- Smeared reflections, and indoor reflections that show only the sky for a moment
  after the view changes, are being looked into.
- Resizable BAR placement is new and tested on one card. If it fails, the game
  goes on without it and a message box says why: Ctrl+C copies the text, Yes
  opens the report form.
- `victory.exe` is not signed, so Windows and some antivirus programs warn.
  Windows Defender has flagged it for some players. That is a false positive
  from what an emulation layer has to do: it loads another program's code into
  its own process, patches a few of its instructions, hooks its imports and
  memory writes, makes memory executable, and is linked with lower address
  randomisation (`/HIGHENTROPYVA:NO`, so the card's memory can be mapped where
  the game expects it). New, unsigned files from a small project also have no
  reputation yet. Check the zip's SHA-256 against the release page, or build it
  yourself from source (below); if Defender quarantines it, you can restore it
  and add an exclusion for its folder, or report the false positive to Microsoft
  at <https://www.microsoft.com/wdsi/filesubmission>.
- No ray tracing by default; the first run of a new build stutters until
  shaders are built. More in
  [docs/troubleshooting.md](docs/troubleshooting.md#known-problems).

## Building from source

Needs [Rust](https://rustup.rs) and the Visual Studio Build Tools with
"Desktop development with C++".

```powershell
git clone https://github.com/SandBar-developer/VIctory-SandBar
cd VIctory-SandBar
cargo build --release --locked -p victory
.\target\release\victory.exe play 'D:\Games\MyDump\game_scarlett_master.exe'
```

The script launcher, its options, Steam and data folders:
[docs/launcher.md](docs/launcher.md).

## Reporting issues

Search, then report at
[the issues page](https://github.com/SandBar-developer/VIctory-SandBar/issues).
Attach both logs (the play log in `%LOCALAPPDATA%\victory\logs\` and
`crashes.log`), your GPU, Windows version and release; see
[docs/troubleshooting.md](docs/troubleshooting.md#before-you-report-a-problem).

## Docs

- [docs/settings.md](docs/settings.md): the F1 menu, controls, pads.
- [docs/launcher.md](docs/launcher.md): first start, Steam, building, script launcher options.
- [docs/rig-launcher.md](docs/rig-launcher.md): `Play-MyRig.cmd`.
- [docs/memory.md](docs/memory.md): the memory model, measurements, switches.
- [docs/dlss.md](docs/dlss.md): DLSS, frame generation, MFG Unlocker.
- [docs/troubleshooting.md](docs/troubleshooting.md): common errors.
- [docs/windows-memory.md](docs/windows-memory.md): RAM and VRAM limits on Windows.
- [docs/crash-addresses.md](docs/crash-addresses.md): known crash addresses.
- [docs/architecture.md](docs/architecture.md), [docs/findings.md](docs/findings.md),
  [docs/fork-ray-tracing.md](docs/fork-ray-tracing.md),
  [docs/unified-memory-classes.md](docs/unified-memory-classes.md),
  [docs/linux-proton.md](docs/linux-proton.md) (experimental).

## Credits

A tree of other people's work with a little on top; the history is kept.

- **[Mandy](https://github.com/ProjectLeonida/mandy)** (ProjectLeonida/mandy) and its contributors, for
  work this fork took after SandBar: keeping the writes of one-shot bakes (2ab0b4b9d by Kal0s-design,
  after TaynanGT), one signature name per element (6641b9945 by KelboLive), and the larger pipeline
  compile stack (the idea of ProjectLeonida/mandy#2929).
- **trustno1-coder**, who maintains the
  [NVIDIA fork](https://codeberg.org/TrustNo1-Coder/VIctory-NVIDIA) this project continues,
  and everyone who sent it pull requests: everything above the memory model.
- **[foxhound](https://github.com/readmet3xt-lab/foxhound)** by
  readmet3xt-lab: the base of that work since 2026-11-26, and through it:
- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its
  contributors: the loader, the runtime services, the Direct3D 12 back end and
  the shader recompiler.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**,
  **[avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX)**,
  **[codec-d/cool_fox](https://github.com/codec-d/cool_fox)**,
  **[DexNom/VIctory](https://github.com/DexNom/VIctory)**,
  Leonida (Mandy), Kelvaroq's fork, Neptune, xcl, and the others foxhound's README
  names.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**:
  ported here by hand, among them the descriptor-heap record switches
  (`VICTORY_SYNC_FINE`, `VICTORY_SPANS_QUICK`, `VICTORY_HEAP_SYNC_AT_SUBMIT`),
  the frame-rate switch and the texture-queue work; the commits name the
  Belobug commits they came from.
- **[lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem)**: sharing
  the title's memory between CPU and GPU by residency instead of by copies,
  done there with a driver patch on Linux/RADV, was the inspiration for this
  fork's memory model. No code of it is used here.
- Testing save sharing (F1 > EXPORT SAVE / IMPORT SAVE) with their own saves:
  [DueTonight](https://github.com/DueTonight) and
  [mikan123pro](https://github.com/mikan123pro).
- NVIDIA Streamline, DLSS and Reflex are NVIDIA's; they are loaded at run time
  from a folder you supply.
- Much of this fork's code was written with
  [Claude Code](https://claude.com/claude-code).

What it carries from earlier forks, in detail:
[docs/findings.md](docs/findings.md#what-victory-sandbar-carries-from-earlier-victory-forks).

## License

GPL-3.0-or-later, as VIctory and foxhound. See
[LICENSE](LICENSE); the one file that is not covered is named in
[docs/asset-policy.md](docs/asset-policy.md). NVIDIA's, AMD's and Microsoft's
files are downloaded at run time from their own sources, under their own
licences, and are not part of this repository or its releases.
