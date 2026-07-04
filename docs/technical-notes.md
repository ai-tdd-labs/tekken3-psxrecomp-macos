# Technical Notes

## Local Environment

- Host: macOS on Apple Silicon
- Runtime target: `tekken3-runtime`
- Game serial used for local testing: `SLUS-00402`
- Renderer used during testing: software renderer

No game data is included in this repository.

## Main Runtime Issue

Tekken 3 reaches early boot screens, then installs or unpacks code into RAM that overlaps the executable text area. A pure static dispatch into the originally recompiled text image can therefore become stale.

The fix was to treat modified text pages like runtime-installed code:

1. Keep a copy of the original loaded PS-X EXE text image.
2. Watch stores into that memory range.
3. Mark pages dirty when their current RAM bytes diverge from the original image.
4. Before static dispatch, check whether the page is still native-safe.
5. If the page diverged, execute that RAM path through the dirty-RAM interpreter.

This is not HLE: the runtime still executes the program's own rewritten instructions. It simply avoids using native code generated from bytes that are no longer present in RAM.

## Other Fix

Tekken 3's boot executable path includes a directory component:

```text
TEKKEN3\SLUS_004.02
```

The runtime serial detection needed to normalize the basename before deriving the disc serial. Without that, region/serial detection could miss the actual `SLUS-00402` identity.

## Verification Performed

- Built `tekken3-runtime` locally.
- Confirmed the runtime reports `disc region NTSC-U (serial SLUS-00402)`.
- Confirmed the text guard arms over the loaded executable range.
- Confirmed Tekken 3 reaches menu / playable fight flow locally.
- Rebuilt and smoke-tested `kula-runtime` after the runtime changes.

## Not Included

This repository intentionally excludes:

- Tekken 3 disc data
- extracted PS-X EXE
- generated recompilation output
- BIOS files
- memory card state
