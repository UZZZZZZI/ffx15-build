# ffx15 – partial frame generation (1.5x) for FSR 3.1 games

A drop-in `amd_fidelityfx_dx12.dll` that lets AMD's FSR 3.1 frame generation run at
**fractional ratios such as 1.5x** instead of only 2x. Download `ffx15-dll.zip` from
[Releases](../../releases), put the DLL from it in a game that already ships FSR 3.1
frame generation, and choose a ratio in a small text file.

> **Status: experimental.** Tested by one person on one setup (see
> [Tested on](#tested-on)). Not affiliated with or endorsed by AMD.

## Quick start

1. Check that your game folder contains `amd_fidelityfx_dx12.dll`. If it does not,
   this will not work. Some games build FSR into the executable instead.
2. **Back up the game's original `amd_fidelityfx_dx12.dll`.**
3. Download [`ffx15-dll.zip`](https://github.com/UZZZZZZI/ffx15-build/releases/download/ffx15-dll-v1.0.0/ffx15-dll.zip)
   from the [Releases](../../releases) page and unzip it. It contains one file,
   `amd_fidelityfx_dx12.dll`. Copy that file over the game's original DLL (keep the
   same name).
4. Create a file named `ffx15.ini` next to it:

   ```ini
   [ffx15]
   pattern=10
   log=1
   ```

5. Start the game (single-player only) and turn FSR 3 frame generation **on** in the
   graphics settings. Frame generation now runs at 1.5x.

If something goes wrong, copy the original DLL back.

### Linux (Steam / Proton)

```bash
G="/path/to/game folder"
cp "$G/amd_fidelityfx_dx12.dll" "$G/amd_fidelityfx_dx12.original.dll"
python3 -m zipfile -e ~/Downloads/ffx15-dll.zip /tmp/ffx15out      # or: unzip ~/Downloads/ffx15-dll.zip -d /tmp/ffx15out
cp /tmp/ffx15out/amd_fidelityfx_dx12.dll "$G/amd_fidelityfx_dx12.dll"
printf '[ffx15]\npattern=10\nlog=1\n' > "$G/ffx15.ini"
grep -c "ffx15 swapchain patch active" "$G/amd_fidelityfx_dx12.dll"   # should print 1 or more
```

Game updates and "verify game files" restore the original DLL, so you may need to
copy it in again.

## Settings

`ffx15.ini` goes next to the DLL:

| `pattern` | Result |
|-----------|--------|
| `1`       | 2x (same as stock) |
| `110`     | about 1.67x |
| `10`      | **1.5x** (default) |
| `100`     | about 1.33x |

One character per real frame, repeated: `1` shows the generated frame, `0` skips it.
Only `0` and `1` are read. An unusable value falls back to `1` (stock behaviour).
The file is read once at game start, so restart the game after editing it.

`log=1` writes `ffx15.log` next to the DLL: a first line with the active pattern,
then once per second:

```
fps: real=80.8 generated=39.9 displayed~120.8 ratio=1.49x
```

The environment variables `FFX15_PATTERN` and `FFX15_LOG` override the ini file
(untested inside Proton launch options).

## Why

Stock FSR frame generation always shows one generated frame per real frame (2x).
The generated frame sits between two real frames, so the real frame has to be held
back about half a frame interval before it is shown. At low frame rates that extra
delay is noticeable.

With a 1.5x pattern only every other real frame gets a generated frame in front of
it. The other real frames are shown without being held back, which is meant to
reduce the added input delay (not measured, see [Limitations](#limitations)).

## How it works

The stable patch (`patches/01-swapchain.patch`) changes one code path in
`sdk/src/backends/dx12/FrameInterpolationSwapchain/FrameInterpolationSwapchainDX12.cpp`
of AMD's FidelityFX SDK, tag `v1.1.4`:

- Frame generation stays **enabled the whole time**. The generated frame is still
  computed for every real frame, so the interpolation inputs stay consecutive.
- The pattern decides, per real frame, whether the generated frame is presented or
  discarded.
- AMD's own pacing thread then spaces the presented frames as usual.

### Why not toggle frame generation on and off per frame?

That was tried first (as a small DLL wrapper) and it stutters badly. In AMD's
source, changing the enabled flag makes the swapchain wait for all pending
presents and stop and restart its worker threads. Doing that every frame stalls
the GPU. Discarding the generated frame inside the swapchain avoids it.

## Limitations

- **Single-player / offline use only.** Replacing game DLLs can get you banned in
  games with anti-cheat (for example BattlEye in GTA Online).
- **The generated frame is still computed**, then discarded on skipped frames, so
  GPU cost is the same as stock 2x. The benefit is pacing and delay, not GPU time.
- **The lower input delay is the design intent, not a measured result.** No latency
  measurements have been taken.
- **Not tested at very low frame rates** (around 20 FPS), which is the case this was
  designed for.
- On the test setup the real frame rate was sometimes low at first and went up after toggling
  frame generation off and on in the game menu. The author reports the stock DLL does not hold a
  frame rate across relaunches (for example 180 displayed on one launch, much lower on the next),
  while this DLL stays much closer to the same rate. That is an observation, not a measurement, and
  some launch-to-launch variation was still seen with the experimental builds (see
  [docs/EXPERIMENTS.md](docs/EXPERIMENTS.md)).
- The DLL is built from SDK `v1.1.4`, while the tested game shipped a DLL reporting
  version `1.0.1`. It worked there, but other games may differ.
- Only the DX12 DLL is patched. The Vulkan swapchain is not.
- The DLL is not signed by AMD. If you do not want to trust a prebuilt binary, build
  it yourself (below) and compare behaviour.

## Tested on

| | |
|---|---|
| Game | Grand Theft Auto V Enhanced (story mode) |
| OS | Artix Linux, KDE Plasma on Wayland, Steam with Proton 10.0-4b |
| GPU / CPU | Radeon RX 580, Ryzen 5 1600 |
| Result | Ratio measured at 1.50x in the log. Several hours of play without noticeable stutter or visual problems (subjective). With frame generation off the game ran at about 80 FPS. |

Reports for other games and GPUs are welcome as issues.

## Experimental builds

The repo also builds experimental variants (see [docs/EXPERIMENTS.md](docs/EXPERIMENTS.md)).
The most interesting one is `skipfi`: on frames whose generated frame is discarded it also skips
the interpolation work that only produces that frame. In one comparison on the tested setup the
same spot went from about 112 to about 173 displayed FPS. It has not been checked for visual
artifacts over long play yet, so it is not in the stable release.

## Build it yourself

The released DLL is built by the workflow in this repo, so you can reproduce it:

1. Fork this repo (public repos get free build minutes).
2. Open **Actions → Build DLL → Run workflow**, pick a variant (`stable` is the released one) and run it.
3. Download the **ffx15-dll-<variant>** artifact when it finishes (a zip with
   `amd_fidelityfx_dx12.dll`, the same layout as the release's `ffx15-dll.zip`).

The workflow checks out AMD's SDK at `v1.1.4`, applies the patches from `patches/` for the chosen
variant, and builds the DX12 API DLL with CMake. Details that matter:

- CMake is pinned to 3.30.5, because AMD lists a build error with CMake 3.31+.
- The SDK is copied to a short path (`C:\s`) before building, because AMD warns
  about Windows path length limits.
- The patches are applied with `--ignore-whitespace`, because Windows checkouts use
  CRLF line endings.

## Credits and license

Based on the [AMD FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK),
which is distributed under the MIT license. FidelityFX and FSR are trademarks of
Advanced Micro Devices, Inc. The patch in this repository is released under the MIT
license as well.
