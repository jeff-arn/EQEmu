# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

EQEmu is a clean-room, reverse-engineered server emulator for a classic MMORPG, written in
C++20. It is not a single program but a cluster of cooperating server processes backed by a
MySQL/MariaDB database (200+ tables) and extended at runtime by Perl and Lua quest scripts.
Game content (NPCs, spells, zones, loot, quests) lives in the database and scripts, not in C++.

Authoritative external docs: https://docs.eqemu.dev (especially the developer section).

## Build, Test, Run

The build uses **CMake (>= 3.20) + vcpkg** for dependencies. vcpkg is vendored at
`submodules/vcpkg` (init submodules with `git submodule update --init --recursive`), or set
`VCPKG_ROOT` to use an external copy. Dependencies are declared in `vcpkg.json`.

Linux system deps: `sudo apt-get install build-essential ninja-build ccache uuid-dev libperl-dev`

Preferred path is the CMake presets in `CMakePresets.json`:

```bash
cmake --preset linux-debug      # Ninja, Debug, tests+login+profiler on, build/ dir
cmake --preset linux-release    # Ninja, Release, build/release/ dir
cmake --build build --parallel
```

Manual configure (mirrors CI in `.github/workflows/build.yaml`):

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DEQEMU_BUILD_TESTS=ON -DEQEMU_BUILD_LOGIN=ON \
  -DEQEMU_BUILD_LUA=ON -DEQEMU_BUILD_PERL=ON -DEQEMU_BUILD_CLIENT_FILES=ON
cmake --build build --parallel
```

Key CMake options (see top-level `CMakeLists.txt`): `EQEMU_BUILD_SERVER`, `EQEMU_BUILD_LOGIN`,
`EQEMU_BUILD_TESTS`, `EQEMU_BUILD_PERL`, `EQEMU_BUILD_LUA`, `EQEMU_BUILD_CLIENT_FILES`,
`EQEMU_BUILD_PCH`. Login server and tests are **off by default** and must be enabled explicitly.

### Tests

Tests are a single CppUnit-based binary defined in `tests/` (`main.cpp` + `*_test.h` headers,
linked against `common`). They cover utility/`common` code, not gameplay. Run them with:

```bash
./build/bin/tests           # Linux; CI runs exactly this after building
```

To add a test, create a `*_test.h` next to the others, register it in `tests/CMakeLists.txt`'s
`tests_headers` list and wire it into `main.cpp`. There is no per-test runner flag; the binary
runs the full suite.

### Server binaries

A full build produces the cluster binaries (in `build/bin/`), each with its own subdirectory:
`world`, `zone`, `ucs` (universal chat), `queryserv` (query/logging), `eqlaunch` (zone process
launcher), `loginserver`, and `shared_memory` (loads shared game data into memory-mapped files).
`client_files/` builds import/export tools for client data. Running an actual server requires a
populated database and config that this repo does not provide — see the install guides at
docs.eqemu.dev rather than trying to bootstrap it from source here.

## Architecture

### Server cluster

Processes communicate over an internal TCP protocol ("servertalk"). `common/servertalk.h`
defines the `ServerOP_*` opcode space and packet structs shared across processes. `world` is the
hub: it tracks logged-in clients, hands zone allocation to `zone` processes (spawned via
`eqlaunch`), and relays to `ucs`/`queryserv`/`loginserver`. When editing cross-process messages,
both the sender and receiver and the struct in `common/servertalk.h` must stay in sync.

### Client protocol / patches

The emulator speaks several incompatible client versions (Titanium, SoF, SoD, Underfoot, RoF/RoF2,
etc.). `common/patches/` translates between internal "EmuOpcodes"/structs and each client's
wire format. Each supported client has its own opcode list and struct encoders/decoders;
`common/patches/patches.cpp` registers them. Version constants and the protocol version live in
`common/version.h`. Gameplay code works against the internal representation and lets the patch
layer handle per-client serialization — avoid hardcoding client-specific layouts in `zone/`.

### Entity model (`zone/`)

The `zone` process is by far the largest module (~160 `.cpp` files) and runs the live world.
The entity hierarchy:

- `Entity` (`zone/entity.h`) — base for everything in a zone; `EntityList` is the per-zone
  registry/iterator for all entities.
- `Mob` (`zone/mob.h`) — anything that can move/fight, derives from `Entity`.
- `NPC` (`zone/npc.h`) and `Client` (`zone/client.h`) — derive from `Mob`. `Client` is a
  connected player; `Client::Process` / `client_process.cpp` drive its main loop and
  `client_packet.cpp` handles inbound opcodes.
- `Bot` (`zone/bot.h`) — derives from `NPC` (player-controlled helper NPCs).

`Zone` (`zone/zone.cpp`) owns the zone's state; `zone/worldserver.cpp` is its link back to
`world`.

### Quest scripting (`zone/`)

Gameplay events are dispatched to scripts through `quest_parser_collection.cpp`, which fans events
out to the registered parsers:

- **Perl** — `embparser.cpp` / `embperl.cpp` embed a Perl interpreter; the `perl_*.cpp` files
  expose engine objects (`perl_client.cpp`, `perl_npc.cpp`, `perl_mob.cpp`, …) to scripts.
- **Lua** — `lua_parser.cpp` / `lua_parser_events.cpp` with parallel `lua_*.cpp` bindings.

`questmgr.cpp` (`quest::` API) is the shared command surface both languages call into. When you
add a new scriptable capability, you generally touch `questmgr` plus the matching `perl_*` and
`lua_*` binding files so both languages stay at parity.

### Database access — repository pattern (`common/repositories/`)

Database tables are accessed through generated repository classes. This directory has a critical
two-layer convention:

- `common/repositories/base/base_*_repository.h` — **auto-generated, DO NOT MODIFY.** Header
  comment names the generator `./utils/scripts/generators/repository-generator.pl`. These contain
  the struct mirroring the table columns plus generated CRUD.
- `common/repositories/<table>_repository.h` — the **editable** subclass (`XRepository : public
  BaseXRepository`). Add custom queries/helpers here, never in the base file. Regenerate base
  files with the generator rather than hand-editing when the schema changes.

Lower-level DB plumbing is in `common/database*.{h,cpp}` and `common/dbcore.*`.

### Database migrations

Schema versioning is manifest-driven, not loose `.sql` files. `common/database/database_update_manifest.h`
(plus `_bots` and `_custom` variants) lists ordered `ManifestEntry` migrations. The expected
versions are `CURRENT_BINARY_DATABASE_VERSION` / `CURRENT_BINARY_BOTS_DATABASE_VERSION` in
`common/version.h`; `common/database/database_update.cpp` applies pending entries at startup. To
add a migration, append a `ManifestEntry` and bump the corresponding version constant.

### Shared library (`common/`)

Built as the `common` static library and linked by every server. Beyond the above, notable areas:
`common/net/` (EQ stream protocol, socket handling, console server), `common/eqemu_logsys.*`
(the `LogX(...)` logging macros — use these, not raw stdout), `common/content/` (content/expansion
gating), `common/cli/` and `common/process/` (CLI command framework and process management),
`common/json/`, `common/http/`, `common/discord/`. Many engine constants live in
`common/emu_constants.h`, `common/eq_constants.h`, and `common/eq_packet_structs.h`.

## Conventions

- **Indentation is tabs** for `.cpp` and `.h` (enforced by `.editorconfig`), with a final newline.
  Match the surrounding style of the file you edit.
- **C++20**, no compiler extensions (`CMAKE_CXX_EXTENSIONS OFF`). Precompiled headers
  (`common/pch/`) are on by default.
- Never edit files under `common/repositories/base/` or any header marked
  "DO NOT MODIFY / auto generated" — change the generator or the extending subclass instead.
- Keep Perl and Lua quest bindings at feature parity when adding `quest::`/engine API.
- `CHANGELOG.md` is curated from merged PRs (entry per PR with author and date); follow the
  existing category headings (Build, Code, Hotfix, etc.) if asked to add an entry.

## Related Repositories

Content and tooling live outside this repo: ProjectEQ quests (quest scripts), EQEmu `maps`
(zone pathing/geometry), and `zone-utilities`. This repo is the engine and database schema only.
