# Worms, reconstructed

The DOS version of Worms (Team17, 1995), reverse engineered from
`BIN/WRMS.EXE`. **The game is reconstructed and byte-matched**: every one of
its 838 functions is source that compiles to the original's bytes with Watcom
C/C++32 10.0a, and the executable rebuilt from it is identical to the game's.

- [reconstruct/](reconstruct/README.md): the source, C with one file of C++ and
  two of assembly.
- [reconstruct/src/sdl/](reconstruct/src/sdl/README.md): that source built with
  gcc into a game over SDL3.
- [hybrid/](hybrid/README.md): a native runner that executes the original code
  on the host CPU, with only DOS, DPMI and the hardware replaced with C.

[STATUS.md](STATUS.md) says what has been checked and [CLAUDE.md](CLAUDE.md)
how the work is done.

`third_party/` holds vendored sources: dos_emulator's C runner, and Lua, which
it is built with.

## Getting started

The game is not in this repository: you need your own copy. These steps are
for Linux on x86.

**1. Install what is needed.** On Fedora (these are the packages that provide
what the build uses here; the line has not been tried on a clean system):

```sh
sudo dnf install gcc make innoextract python3 \
    glibc-devel.i686 libgcc.i686 SDL3-devel.i686 unicorn-devel.i686 \
    libvorbis.i686 libogg.i686 libvorbis-devel libatomic.i686
```

The port of the source also plays the films, given FFmpeg's 32-bit libraries:
RPM Fusion's `ffmpeg-devel.i686`.

**2. Fetch the installer from GOG.** Buy or own *Worms United* on
[GOG](https://www.gog.com). Sign in on the website, open your library, choose
Worms United, and download the **offline backup installer** for Windows (not
through GOG Galaxy). It is named like `setup_worms_united_1.0_(28045).exe`.
You do not need to run it, or Wine.

**3. Put it in the repository's root** (git ignores it there) **and unpack
it:**

```sh
python3 tools/unpack.py
```

Or leave it where it is and name it:
`python3 tools/unpack.py ~/Downloads/'setup_worms_united_1.0_(28045).exe'`.
This makes `game/`, the DOS game's drive C:, with the disc's files in
`game/cd/`, drive D:. It checks that `BIN/WRMS.EXE` is the build this project
is for (SHA-256 `ecac1ea4...eb58a54`) and never writes over an existing
`game/`. The installer is not needed afterwards.

**4. Build and play**, either the reconstructed source:

```sh
cd reconstruct/src/sdl
make
WORMS_DIR=../../../game ./worms
```

or the original code in the runner:

```sh
make -C hybrid
hybrid/wormsn
```

Click in the window to give the game the mouse; Ctrl+Alt takes it back.
[reconstruct/src/sdl/README.md](reconstruct/src/sdl/README.md) has the network
and serial play, [hybrid/README.md](hybrid/README.md) the scripting.
`make wormsn` builds just the game, without needing Unicorn.

## Checking the match

Needs the reference emulator's setup below, Watcom 10.0a in `~/git/compilers`
and a built `~/git/win32_layer`:

```sh
uv run python tools/bytematch.py     # each function against the original
uv run python tools/build_exe.py     # WRMS.EXE rebuilt and compared whole
```

A match is checked against your copy of the game. It shows the bytes, not that
the names and types in the source are right.

## The reference emulator

Only needed to work on the reconstruction. It uses
[dos_emulator](https://github.com/borancar/dos_emulator), checked out two
levels up from this repository's root (`../../dos_emulator`), with
[uv](https://docs.astral.sh/uv/):

```sh
git clone git@github.com:borancar/dos_emulator.git ../../dos_emulator
uv sync
uv run python tools/run.py    # the unmodified game under the emulator
```

## Licence

Our work here, the tools and the reconstructed code alike, is free software:
you can redistribute it and/or modify it under the terms of the GNU General
Public License, **version 2 or (at your option) any later version**
(SPDX: `GPL-2.0-or-later`). See [LICENSE](LICENSE). It comes with no warranty.

What that does not cover:

- **Worms itself** is Team17's. None of the game is in this repository, and
  this licence grants no rights to it.
- **`third_party/`** keeps its own terms: Lua is MIT, and dos_emulator's runner
  is `GPL-2.0-or-later`.

