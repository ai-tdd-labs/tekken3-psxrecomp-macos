# Tekken 3 on macOS via PSXRecomp

Proof-of-life notes for getting Tekken 3 running locally on macOS / Apple Silicon with PSXRecomp-style static recompilation work.

This repository does **not** contain any PlayStation BIOS, game disc image, extracted executable, generated game code, ROM, ISO, BIN, CUE, or other copyrighted game data.

![Tekken 3 running on macOS](assets/tekken3-macos-menu.png)

![Tekken 3 playable fight on macOS](assets/tekken3-macos-fight.jpeg)

## Status

- Boots locally on macOS.
- Reaches menus and character selection.
- Fights are playable in local testing.
- Verified after the fix that Kula World still boots in the same local workspace.

This is still early WIP research, not a polished source port or end-user release.

## What Was Fixed

The interesting failure was not simply "compile the PS-X EXE".

Tekken 3 unpacks / rewrites runtime code into RAM over part of its own loaded text region. The static recompiler can emit native code for the original executable image, but once the game has changed those RAM bytes, jumping into the original stale native code is wrong.

The local runtime fix was:

- add a Tekken 3 target/config for `SLUS-00402`
- extract and recompile the PS-X EXE from a user-provided disc image
- fix nested PSX boot path / serial detection, e.g. `TEKKEN3\SLUS_004.02`
- register the original loaded text image in the runtime
- detect text pages whose RAM bytes diverge from the original image
- route those diverged RAM-written paths through the dirty-RAM interpreter
- prevent static native dispatch from running stale code for modified text pages
- smoke-test the existing Kula World target after the change

## Legal / Usage

This repo is documentation and proof-of-life material only.

To reproduce this work you need your own legally obtained PlayStation BIOS and Tekken 3 disc data. Do not upload or commit:

- BIOS files
- `.bin`, `.cue`, `.iso`, `.img`, `.chd`
- extracted `SLUS_004.02`
- generated C output created from copyrighted game code
- memory card files containing copyrighted or personal data

## Related

- Upstream project: https://github.com/mstan/psxrecomp
- Local proof screenshots:
  - `assets/tekken3-macos-menu.png`
  - `assets/tekken3-macos-fight.jpeg`
