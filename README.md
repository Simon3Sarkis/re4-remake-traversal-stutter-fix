# RESIDENT EVIL 4 (Remake) - Traversal Stutter Fix

**Based on [Ishimura Patch](https://github.com/lukeman3000/ishimura-patch) by lukeman3000.**
This is a separate fork (its engine is called Glidepath), not Ishimura Patch and not an
official version of it. See [LICENSE](LICENSE) - Ishimura Patch's license, included
unchanged as it requires.

Unofficial fan-made fix. Not affiliated with or endorsed by Capcom.

Reduces the stutter in RESIDENT EVIL 4 (2023 remake, PC, DirectX 12, RE Engine): the
hitches when the game streams in a new area and asks Windows and the driver for
hundreds of new GPU memory blocks in one frame, and, from the second session on, the
shader compiles when new things appear on screen. Tested alongside the RE4RS
upscaling / frame generation mod (`d3d12.dll`).

## Results (RTX 4090, Ryzen 9 9950X3D, with RE4RS)

Same area, loading a save and playing on:

| | Hitches (frames over 20 ms) while playing | Worst frame while playing |
|---|---|---|
| Without the fix | 33 in 30 seconds | 1,495 ms |
| With the fix, second session | **0** in two minutes | 17 ms |

The hitches left happen while the save loads (behind the loading screen), plus a
couple of ~20 ms frames as the area you spawn in sets up. After that, frames over
12 ms (against a 6-7 ms average) are rare: one or two a minute in 0.3.1, mostly the
game's own work.

Tested on one PC so far. Reports from other hardware are welcome - attach `glidepath.log`.

## Install

1. Download the latest release.
2. Copy `winmm.dll` and `glidepath.ini` into the game folder (the one with `re4.exe`).
3. Play twice: the first session records the game's shaders, the second is the smooth
   one. `glidepath.log` in the same folder shows what was applied.

**Uninstall:** delete `winmm.dll`, `glidepath.ini` and `glidepath_pipelines.bin` from
the game folder.

**With RE4RS** (it installs as `d3d12.dll`): nothing extra to do. The included
`glidepath.ini` lets RE4RS load Direct3D first (`[Advanced] LoadD3D12Early = 0`) - keep
it that way: with `1` the game doesn't start next to RE4RS.

Don't use another stutter tool that also hooks Direct3D 12 pipelines (SCSKiller, for
example) at the same time - not tested.

## Two downloads (0.4.1)

Each release has two downloads. Pick **one**; each is complete on its own (`winmm.dll`,
`glidepath.ini`, this README, the license).

- **Standard (recommended):** memory pooling, shader recording and preloading. Shaders
  are recorded in your first session and preloaded from the second, with no pop-in.
  Tested with and without RE4RS's Agility SDK files.
- **Stand-in shaders (experimental):** the same, plus stand-in pipelines: when the game
  needs a graphics pipeline that hasn't been built on your PC yet, it gets a stand-in at
  once and the real one compiles in the background (what it draws appears a few frames
  late the first time, instead of the frame stalling). In RESIDENT EVIL 4 this covers
  very little - the game builds almost all of its shaders through its own pipeline cache,
  which stand-ins don't touch (about 1 of 30,000 in testing) - so the Standard download
  loses almost nothing. Use it only if you want to try it; if anything goes wrong, switch
  to Standard.

**Stand-ins and RE4RS:** in 0.4.0, stand-ins could crash the game with RE4RS (RE4RS
attaches its own objects to pipelines). 0.4.1 hands those objects to the real pipeline,
and turns stand-ins off by itself when RE4RS runs without its optional D3D12 Agility SDK
files (`RE4RS\bin\D3D12`) - the log then says "stand-in pipelines OFF".
## How it works

- **GPU memory suballocation** (from Ishimura Patch): the game's small GPU memory
  requests are carved out of a few large blocks made ahead of time, instead of each
  one being a slow round trip to Windows and the driver. Both GPU pools together may
  take up to 30% of the graphics memory Windows gives the game (`MaxPoolMB = 0`,
  automatic; about 2 GB on an 8 GB card), none is added once the card is at 80% of its
  budget, and blocks that stay empty for 10 seconds go back to Windows (0.4.4).
- **Zero-filled memory** (new in 0.3.0): RE Engine asks for most of its memory
  "cleared to zero", which reused memory can't promise. Those requests get blocks of
  their own, cleared once when made; each piece is handed out only once, and blocks
  that are used up and empty are swapped for fresh ones on a background thread.
  Since 0.3.1 this also covers zero-filled textures the GPU writes itself (fresh
  pages hold no earlier resource's leftovers) and zero-filled upload buffers.
- **Shader preloading**: every shader pipeline the game builds is recorded in
  `glidepath_pipelines.bin` (beside the DLL, around 90 MB). At the next launch, once
  the game has made its own first pipelines, the recorded ones are built on 4
  background threads, and when the game asks for one that already exists it gets it
  back at once. The file holds the game's own compiled shaders, so it is made on your
  PC by playing and never shared. Holding the pipelines costs about 1-1.5 GB of RAM.
- The game's copy queue runs at high priority, so new areas' uploads finish sooner.
- Logs every hitch to `glidepath.log`, with what caused it, and saves a report if the
  GPU crashes.

Nothing in the game's files or code is modified. The fix hooks only Direct3D 12.

## Settings

Everything is in `glidepath.ini`. **F9** switches the memory fix on and off while
playing (rising chime = on), **F8** marks a stutter in the log.
`[Shaders] Async = 1` turns the stand-ins on (the experimental download has it on); `[Shaders] Preload = 0` turns the shader preloading off (recording carries on);
`[Fix] SuballocateZeroed = 0` turns the zero-filled memory pools off,
`[Fix] ZeroedGpuWrittenTextures = 0` only the GPU-written textures part.

## Building

`build.bat` (Visual Studio or Build Tools 2022, "Desktop development with C++").
Output: `dist\winmm.dll` (and the same file as `dist\version.dll`).

## Changes from Ishimura Patch

Marked `GLIDEPATH` in the source.

- Loads as `winmm.dll` or `version.dll` (`proxy.cpp`; export list generated by
  `tools/gen_proxy.py` from Windows' own DLLs) and passes their functions through.
- A zero-filled memory pool (`[Fix] SuballocateZeroed`), an automatic pool cap, and
  hooking Windows' own `d3d12.dll` only once the game or a mod loads it
  (`[Advanced] LoadD3D12Early = 0`).
- `pso.cpp`: records the game's pipelines, preloads them at the next launch and hands
  back pipelines that already exist.
- Unreal Engine parts (`ue5.cpp`, `uecon.cpp`, `sampler.cpp`, `[UE]`) come from the
  Unreal Engine versions of this fix and are switched off in the RE4 profile.
- Dead Space / Frostbite-only parts left out: engine settings in memory
  (`frostbite.h`), the texture pool cap, the data read throttle, the development
  probe. Reflex is left to the game.
- This game's profile: `profiles/RE4.ini`.
- 0.4.0: stand-in pipelines (`[Shaders] Async`, `pso.cpp`); frame timing that falls back to
  the kernel's present calls when something else takes over DXGI's Present; a controller
  recorder for automated test runs (`input.cpp`, off unless `[Input] Mode` is set); the last
  launch's log kept as `glidepath.last-launch.log`.
- 0.4.1: two downloads, Standard (no stand-ins) recommended; stand-ins pass the private
  data mods attach to pipelines on to the real pipeline (RE4RS crashed with them on the
  stand-in), and turn themselves off when a `d3d12.dll` mod runs on Windows' own
  D3D12Core (`[Shaders] AsyncWithD3D12Mod = 1` forces them on); the recorded pipelines
  file is no longer moved aside by other programs that load the DLL (the game's crash
  reporter did, leaving a broken file after a crash).
- 0.4.2: the fix binds to the game's own device on the primary GPU (Unreal Engine makes a
  test device on every adapter first - an integrated GPU, or extra entries Windows lists for
  the same GPU, were picked up instead); a deadlock that left stand-ins compiling forever is
  fixed; only objects attached with `SetPrivateDataInterface` wait for the real pipeline.
- 0.4.3: stand-ins turn themselves off whenever a `d3d12.dll` mod such as RE4RS is loaded,
  with or without its Agility SDK files (RE4RS attached an object to a stand-in and the game
  crashed in D3D12Core); in RE4 they covered about 1 pipeline in 30,000 anyway.
- 0.4.4: less VRAM held by the memory fix - players with 8-12 GB cards reported VRAM filling up
  and stutter. Both GPU pools now share one cap of 30% of the budget (was up to 40% + 20%);
  no block is added above 80% of the budget (was 90%); blocks empty for 10 s go back to
  Windows, one spare kept (were kept until 95%); the zero-filled pool stops growing while
  over half of it is freed-but-not-reusable space. The STATS lines say how much VRAM the
  pools hold.

## Credits

- Ishimura Patch by lukeman3000 - the D3D12 suballocation, logging and crash report
  this is built on: https://github.com/lukeman3000/ishimura-patch
- MinHook by Tsuda Kageyu (`third_party/minhook`, its own license).
- RE4RS by huutaiii - tested alongside it; not included, no code used.
