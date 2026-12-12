# Experimental builds

Run **Actions → Build DLL → Run workflow** and choose a variant. Each variant applies the patches
of the one before it, plus its own:

| Variant | Patches | Adds |
|---|---|---|
| `stable` | 01 | the released build |
| `experimental` | 01–02 | extra settings and logging (below) |
| `skipfi` | 01–03 | `skipfi` setting |
| `diag2` | 01–04 | presenter-thread timing in the log (v2: the presenter thread does no file I/O) |

All settings go in `ffx15.ini` next to the DLL (or as `FFX15_<NAME>` environment variables). The file
is read once at game start. With no experiment keys set, behaviour is the same as stable.

## Settings

```ini
[ffx15]
pattern=10        ; 10 = 1.5x, 1 = stock 2x
log=1             ; write ffx15.log
diag=1            ; per-second timing lines in the log
skipfi=1          ; skip interpolation work on frames whose generated frame is discarded
queue=game        ; game | async  - where interpolation runs (default: what the game asks for)
spin=hybrid       ; hybrid | spin - presenter thread: sleep+spin vs pure spin
fencewait=event   ; event | spin  - interpolation thread: sleep vs spin on GPU fences
margin_ms=0.5     ; pacing safety margin, default 0.1
variance=0.3      ; pacing variance factor, default 0.1
```

## What has been tried (one tester, Radeon RX 580, Proton, GTA V Enhanced)

| Setting | Result reported | Confidence |
|---|---|---|
| `skipfi=1` | Clearly higher FPS in the same spot (about 112 → 173 displayed in one comparison) | Medium: one pair of screenshots, not yet checked for visual artifacts |
| `queue=game` | No help, slightly lower at most | Medium |
| `spin=hybrid`, `fencewait=event` | Stutter and about 50 FPS | Low: that is also what a slow launch looks like, so launch luck may be mixed in |
| `margin_ms`, `variance` | No visible difference | Low |

Do not use `spin`, `fencewait`, `queue`, `margin_ms` or `variance` unless you are testing.

## Open problem: the launch state

With the same DLL and settings, different launches gave about 170, 100 and 50 displayed FPS in the same
place. Re-enabling frame generation in the menu often gave about 160. The cause is not known.

Checked and not the cause:
- swapchain re-creation (one creation per launch, none on toggle)
- which queue interpolation runs on (always async compute, as the game asks)
- where the swapchain's threads run (no thread was spinning at 100% in scans)
- a second GPU presenting the frames (none of the tester's monitors were on it)

Not checked yet: what the game itself recreates when frame generation is toggled, and memory
placement. The `diag2` variant adds presenter-thread timing to help with this.

A first `diag2` build (v1) was followed by slow launches (about 30 real / 48 displayed FPS), while the
same build without `diag2` gave about 112 real / 170 displayed on its first launch. Launch-to-launch
variation was also seen before `diag2` existed, so one A/B cannot tell luck from cause. v1 wrote to the
log from the presenter thread; v2 (current) only adds to counters there. Treat any `diag2` numbers with
suspicion until a few launches have been compared with and without it.

What the one slow `diag2` v1 log did show: `dxgiPresent` was about 0.1 ms per present (so the display
path was not blocking), `syncInterval=0` with the tearing flag, and the game thread spent about 26 ms per
frame waiting for earlier frames to finish presenting while the presenter was idle about half of each second.

```
presenter ms/s: idle=.. composite=.. gpuWait=.. pacing=.. dxgiPresent=.. (presents=.., dxgiPresent avg .. ms)
present params t=..: syncInterval=.. flags=0x.. exclusiveFullscreen=..
```

The five numbers add up to about 1000 ms. Compare the log of a slow launch with a fast one: the
number that grows is where the time goes.

## Log lines

```
config t=...: interpolation queue -> async compute (game asked allowAsyncWorkloads=1 ...)
config t=...: reconfigure enabled 1->0 ... [waitForPresents]
swapchain init t=...: 1366x768 buffers=3
fps: real=.. generated=.. displayed~..
waits ms/frame: compFence=.. interpEvent=.. bufferFence=.. inPresent=..
```

`waits` is the average time the game thread spent blocked inside Present, split by which wait it
was. `real` is the number to compare between runs; MangoHud shows the displayed rate.
