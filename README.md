# Terrace Sluice

Terrace Sluice is a working title. It is a right-scrolling 2D platformer, written in Simple on the Simple game SDK.

**Early development.** There is one short level and no release. Nobody has
played it in a real window yet.

## What works

- Run and jump from the lower canal to the exit, over the upper terrace or under it.
- Open the water valve, collect two coins and pass a checkpoint.
- Late and early jumps are accepted for a few ticks; an assist preset widens that.
- Pause, results, restart and quit.

All of this is tested in the interpreter with scripted controller frames through the function that
`src/main.spl` calls: start, finish, restart, finish again, quit.

## Run

You need the Simple compiler and the SDK library (`src/lib` of
[ormastes/simple](https://github.com/ormastes/simple)). CI pins the pair it
uses at the top of `.github/workflows/ci.yml`. No other part of that repository is used.

```sh
ln -s /path/to/simple/src/lib src/lib     # on Windows: a directory junction
simple compile src/main.spl --format=native -o build/terrace-sluice
SIMPLE_GAME_HEADLESS=1 SIMPLE_GAME_MAX_FRAMES=120 ./build/terrace-sluice
```

Start it in the repository root: it reads `data/game.sdn` from the current
folder. The headless run prints
`title=coin_garden_terrace frames=120 finishes=0 restarts=0 quit=false`.

Without `SIMPLE_GAME_HEADLESS` and `SIMPLE_GAME_MAX_FRAMES` the game opens a
window. `SIMPLE_GAME_PROFILE=software_window` avoids Vulkan. Keys: A/D or the arrow keys to
move, Space to jump and confirm, E for the valve, Escape to pause.

## Tests

With a full `simple` command:

```sh
simple test test/03_system/terrace_sluice_spec.spl --mode=interpreter
simple test test/03_system/title_session_spec.spl --mode=interpreter
```

The released compiler has no `test` command, and the spec library does not
build natively. CI therefore turns the specs into plain modules with
`scripts/native_specs.shs` and runs them as native code. It also checks that one
wrong expectation fails.

The specs pass in the interpreter on Windows and as native code on Linux in CI.
One native build takes 40 to 50 minutes and up to 17 GB of memory and swap.

The native build in CI leaves the Vulkan shader tables empty: the released
compiler needs more than 45 GB for one of them. The game uses the software
renderer unless it is asked for Vulkan, so **Vulkan has not been built or run
natively**. A native build with the development compiler on Windows stopped at
an error inside the SDK library.

## Limits

- Never run in a real window. The window tests use a scripted stand-in.
- The menus are not drawn. The focused button is shown only in the window's
  header text.
- No physical controller is read. The tests build the frames a controller would give.
- The lift in the level stands still. Its movement is only a number in the state.
- The valve opens from anywhere in the level, and the exit does not ask for the
  valve or the coins.
- The assist preset cannot be chosen in the game.
- No tutorial, settings screen, saved progress, credits, original art or sound.
  Sound cues exist only as captions.
- The game finds its data only when started in the repository root. There is no
  installer.

## Source

The controller, level and specs come from ormastes/simple at commit
`6308d4dd1fc`; `data/provenance.sdn` lists each file. The examples there stay
until this repository takes over. The level and the replay of the older starter
course, "Coin Garden", stay in the SDK. The game's identifier is still `coin_garden_terrace`.

`src/game/title_session.spl` is a copy of SDK code that both
[Terrace Sluice](https://github.com/ormastes/simple-game-terrace-sluice) and
[Gale Gantry](https://github.com/ormastes/simple-game-gale-gantry) use. In the SDK
it is under `src/app`, which is not part of the library. Once the SDK exports it
from `std.game`, delete the copy and import that. Until then, make fixes in the
SDK first and copy them here.

The code is under the [Apache License 2.0](LICENSE). The level data was
published as MIT-0; see `data/provenance.sdn`.
