# Status

## Matching (`uv run python tools/statustable.py --write`; keep it current)

| | Functions | Bytes | Share of functions | Share of bytes |
|---|---:|---:|---:|---:|
| Game functions in total (runtime library excluded) | **838** | 237,080 | 100.0% | 100.0% |
| Byte-matched (identical to the original) | **838** | 237,080 | 100.0% | 100.0% |
| Bytes agree, some references unchecked | **0** | 0 | 0.0% | 0.0% |
| Same shape, only registers, copies and spills differ | **0** | 0 | 0.0% | 0.0% |
| Reconstructed, not matched | **0** | 0 | 0.0% | 0.0% |
| Not reconstructed yet | **0** | 0 | 0.0% | 0.0% |

- A function's bytes are its span in the code map, up to any jump table of the function after it.
- Neither machine uses the reconstructed source: both run the original code. `reconstruct/src/sdl` plays from the source; no function has been verified against the original by running both.
- A match shows bytes, not that names, types or prototypes are right.

<!-- end of the generated table -->

*Last updated 2026-12-22.*

**Worms** (Team17, 1995), reconstructed from `game/BIN/WRMS.EXE`, a Watcom
C/C++32 program under DOS/4GW (`docs/executable.md`).

| part | what it is | where it stands |
|---|---|---|
| the source, `reconstruct/src` | every game function, as C, C++ and assembly | byte-matched; the rebuilt `WRMS.EXE` is identical to the game's |
| the SDL port, `reconstruct/src/sdl` | that source built with gcc over SDL3 | plays; parts of it untried by a person |
| the runner, `hybrid/` | the original code on the host CPU, the IO rewritten in C | reaches a match; no films |
| the reference, `tools/run.py` | the original under `dos_emulator` | reaches a match |

Matching says the source compiles to the original's bytes
(`docs/bytematching.md`, *What the matches rest on*). It does not say the SDL
port behaves as the original: gcc builds different code from the same source,
against another IO layer.

## SDL port

`reconstruct/src/sdl/` builds the reconstructed units with gcc over SDL3
(its `README.md`, which lists what is not ported), with `-O0
-fno-strict-aliasing -fwrapv`. Checked headless with `WORMS_INPUT`:

- main menu, team select, landscape preview, a match in which the turn clock
  runs and an arrow key moves the worm, in mode 13h and in mode X
  (`gfx_planar_mode` set under gdb);
- *Exit to DOS* ends the program;
- the main menu against `hybrid/wormsn` with `net_seed_or` made to return one
  seed in both: every pixel outside the animated water rows is equal.

Sound, music, films, IPX and serial play are replaced at high level (its
`README.md`). Checked headless:

- sound effects on a match's events, with music off under gdb, and music and
  effects together, from SDL's disk audio driver (not listened to);
- the four intro films and a film between rounds, by screenshot;
- two instances over IPX on loopback: lobby, one seed, a team picked by each,
  and both in the same match;
- two instances over the serial link: lobby, one seed, team select.

The user has played the single-machine game in a real window and reports it
works (before the sound and the other replacements were added).

Open: speakers, and a real window with the new parts, are untried; no whole
match, and no network turn passed between machines, has been played; serial
play has not reached a match; two real machines are untried;
where the game reads through a null pointer only the cases met are covered.

## Runner and reference

The runner is dos_emulator's C runner, vendored in `third_party/dos_emulator`
(its `README.md` names the commit), with `hybrid/run.c`. The reference uses
`dos_emulator`'s Python package at 7a1f618 or later: its `src/` there is what
the reference results here were taken with, and the reference has also been
taken into a match on 41a61ba.

Checked again on the vendored runner: `match.lua` in both builds, headless and
through SDL's dummy drivers; `exit.lua` in both, with `WORMS.CFG` unchanged;
a line typed into the Lua shell; `WORMS_BREAK` and `WORMS_SITES` with
`trapmap.py`; the code map's figures; the team select comparison. In a run
into a match the only unanswered services are four refused EXECs: the film
player's (`cd_play_film`). The other results below are from the runner it
replaced.

Input was scripted or typed into the Lua shell. "Reaches a match" means main menu, team select,
landscape preview, play.

- **The reference reaches a match.** `tools/match.sh` drives it. Its first
  click is timing-sensitive: confirm the screen with `tools/look.sh`.
- **Both runner builds reach a match headless**, with the sound card running
  (about 70 blocks a second) and the game asking the CD for its tracks.
- **Both run through SDL with the dummy video and audio drivers**, the audio
  callback clocking the card. Unacknowledged blocks: `wormsn` 0, `worms` 14.
  In a match 1.6-1.8 % of the card's output is not silence. In 30 s, 1,111,040
  CD frames were decoded, 1,110,225 of them not silent.
- **Both quit through *Exit to DOS*** (exit code 2), with `WORMS.CFG`
  unchanged.
- **Lua control, both builds.** `tools/match.lua` reaches a match headless
  and through SDL's dummy drivers; `tools/exit.lua` quits. A match has also
  been reached by typing into the shell. Checked: errors and a runaway loop
  leave the game running; bad addresses are Lua errors; an abandoned line is
  dropped; exit statuses; a second runner, a stale socket and an ordinary
  file at the socket's path. Not checked: what the game does with
  `worms.key` (a key was seen to reach its INT 09h handler), and that a write to code takes effect under `worms`.
- **`tools/unpack.py`** makes, from the GOG installer, the same 603 files as
  the `game/` the other results were taken with, byte for byte.
- **The tracing tools work**: `WORMS_BREAK`, `WORMS_DUMP`, `WORMS_WATCH`,
  `WORMS_SITES`, and `trapmap.py log` and `sites`.
- **Team select, pixels, same theme** (`SNOW`). Reference against `wormsn`:
  the bottom panel, rows 168-199, is identical; 10,016 pixels differ with the
  vendored runner (10,657 with the runner it replaced), all above row 168,
  where the scenery shows. With the replaced runner, two `wormsn` runs of the same theme
  differ by 11,562 pixels in the same rows, so the scenery varies from run to
  run. By eye the text and logo agree; they have not been compared apart from
  the scenery.

## Open

- **No function has been verified against the original by running both.** The
  SDL port and the runner have been compared on the main menu only.
- **No script has played a whole match**, in the port or the runner. In the
  runner, services that only a later screen asks for are still unanswered.
- **The runner is untested in a real window**: no real display, mouse,
  keyboard or audio device, and nobody has heard its sound. It plays no films.
- **The runner and the reference have not been compared on whole frames with
  one seed.** Theme and scenery follow the seed taken from the clock
  (`rng_seed_from_clock`), so unseeded frames differ above row 168.
- **What the game does with keys sent from Lua is untested**, and so is the
  block trace that `WORMS_TRACE` prints with a fault.
- **`wormsn`'s timer signal arrives late at times**: 47 gaps over 50 ms in one
  80 s headless run. Not investigated.
- **`tools/trapnames.json` has few of the names** `reconstruct/symbols.txt`
  has.

## Known deviations

`hybrid/README.md` lists the runner's, `reconstruct/src/sdl/README.md` what the
port does not do. `wormsn` has no breakpoints, watches or block trace:
reproduce under `worms`. Lua has no breakpoints in either.

## Next

1. Play the SDL port with sound, and a network game between two machines.
2. Document what the reconstructed code means: names, types and structures
   that a match does not check, and the assembly units.
3. Compare the port and the reference with one seed, frames and state, in a
   match.

## For the shared instrument

Candidates to move into dos_emulator's Python package:

- `tools/mscdex.py`, an MSCDEX drive from a cue sheet;
- `tools/sb16.py`, the SB16 DMA commands, and the reload of the 8237's current
  registers, which belongs in its `sb.py`;
- INT 33h reading only CX and DX under a flat machine (`tools/run.py`).

## Found in Destruction Derby's runner

Its own copy of the runner, read from its code; nothing there was changed.
The vendored runner has the fixes.

- `backend_native.c` patches the instruction that ends a `cli` section before
  it has run. Here that skipped a `popfd` and crashed.
- Its Unicorn build writes the environment's selector into the PSP before
  `backend_init` assigns it. Its native build writes it again itself.
- Its scratch-copy handling of several-plane VGA writes loses a store of the
  value already in the copy.
