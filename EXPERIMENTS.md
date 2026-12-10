# ffx15 experimental build

Separate from the stable build: `build-experimental.yml` applies `ffx15_swapchain.patch`
and then `ffx15_experiments.patch`, and uploads the artifact `ffx15-dll-experimental`.
With no experiment keys set it behaves like the stable build.

## ffx15.ini keys (all optional)

    [ffx15]
    pattern=10
    log=1
    diag=1            ; adds a per-second "waits" line to ffx15.log
    queue=game        ; game | async   (default: whatever the game asks for)
    spin=hybrid       ; hybrid | spin  (presenter thread: sleep+spin vs pure spin)
    fencewait=event   ; event | spin   (interpolation thread: sleep vs spin on GPU fences)
    margin_ms=0.5     ; pacing safety margin, default 0.1
    variance=0.3      ; pacing variance factor, default 0.1

Environment variables with the same names in capitals (`FFX15_QUEUE`, ...) override the ini.
The file is read once at game start.

## Log lines to read

    config t=...: interpolation queue -> async compute (game asked allowAsyncWorkloads=1 ...)
    config t=...: reconfigure enabled 1->0 ... [waitForPresents]
    swapchain init t=...: 1920x1080 buffers=3
    fps: real=.. generated=.. displayed~..
    waits ms/frame: compFence=.. interpEvent=.. bufferFence=.. inPresent=..

`waits` = average milliseconds the game thread spent blocked inside Present, split by which
wait it was. The biggest number is what is holding the game back in that state.

## skipfi (third patch: ffx15_skipfi.patch, workflow build-skipfi.yml)

    skipfi=1          ; skip the interpolation passes on frames whose generated frame is discarded

With `pattern=10`, every second generated frame is thrown away. Without `skipfi` it is still
computed. With `skipfi=1` the passes that only produce that frame are skipped (frame
interpolation preparation, the interpolation itself and inpainting). Still run on every frame:
optical flow, the setup pass (keeps the frames-since-reset counter), the copy of the current frame
into the history buffer, and the frame ID bookkeeping. Expected result: the shown frames look the
same as before, and real FPS goes up by the cost of the skipped passes. Compare `fps: real=...`
with and without it, same spot, fresh launch with FG on.
