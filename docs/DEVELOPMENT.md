# Development and testing

## Setup

The versions configured in [CI](../.github/workflows/ci.yml) are Bun 1.3.10,
Node 24, Java 21, and Playwright 1.61.1. Use Bun for installation and scripts.
Java is needed for the Firestore emulator.

```sh
bun install --frozen-lockfile
```

`bun run dev:local` requires an integrated Cribbage checkout. E2E also requires
Can’t Stop. The default paths are `../cribbage-gameroom` and
`../cantstop-gameroom-review`; `CRIBBAGE_PATH` and `CANTSTOP_PATH` override them.

If you already have sibling `../cribbage` and `../cantstop` repositories, create
isolated worktrees from the revisions pinned in CI. These example paths must be
unused; preserve existing worktrees and their untracked files. From Gameroom:

```sh
git -C ../cribbage fetch origin
git -C ../cribbage worktree add --detach ../cribbage-gameroom-dev eb3c391dcfbd0b97d5559a56c0774038bff47472
git -C ../cantstop fetch origin
git -C ../cantstop worktree add --detach ../cantstop-gameroom-dev 43b5e61ab0a86dadba1f74b22c860fb170c056cf
export CRIBBAGE_PATH=../cribbage-gameroom-dev
export CANTSTOP_PATH=../cantstop-gameroom-dev
(cd "$CRIBBAGE_PATH" && bun install --frozen-lockfile)
(cd "$CANTSTOP_PATH" && bun install --frozen-lockfile)
```

The exports are relative to the Gameroom working directory and apply to commands
in that shell. If you use other directories, set both variables accordingly.
For game changes, follow the sibling's `AGENTS.md` and work on an isolated branch;
the pinned detached checkouts above are test fixtures.

## Run the local room

```sh
bun run dev:local
```

Open <http://127.0.0.1:5199/> in two independent browser profiles, create a room
and share its invitation URL. The command starts:

| Service | Default address/project |
| --- | --- |
| Gameroom | `http://127.0.0.1:5199/`, `demo-gameroom` |
| Cribbage | `http://127.0.0.1:5397/`, `demo-cribbage` |
| Shared catalog fixture | `demo-gameroom-catalogue` |
| Firestore emulator | `127.0.0.1:8197` |
| Auth emulator | `127.0.0.1:9297` |

The four seeded catalog entries belong only to the guarded local demo project.
Cribbage is the integrated local game; the other three entries are URL-only
fixtures. This command does not start a Can’t Stop server. Room/game emulator
data exports to ignored `.firebase/local/` on clean shutdown.

Override the local Cribbage port with `GAMEROOM_CRIBBAGE_PORT`. Its server must
supply the capability manifest checked by `scripts/launch-contract.ts`.
`bun run dev` alone starts Vite without backend configuration; use `dev:local`
for the demo stack or supply explicit configuration from `.env.example`.

## Verification

For a launch-flow change, run:

```sh
bun run check
bun run test:unit
bun run test:rules
bun run build
bun x playwright install chromium
bun run test:e2e
```

`check`, unit tests and build need no running Firebase backend. Rules tests start
real emulators and exercise both standalone and combined shared-project rules.
E2E starts emulators, installs game rules into isolated demo projects, seeds the
local catalog, builds the three apps, and starts their test servers. Dependencies
must already be installed in the game checkouts.

| Test service | Default address/project |
| --- | --- |
| Gameroom | `http://127.0.0.1:4199/`, `demo-gameroom-e2e` |
| Cribbage | `http://127.0.0.1:4397/`, `demo-cribbage-e2e` |
| Can’t Stop | `http://127.0.0.1:4499/`, `demo-cantstop-e2e` |
| Catalog | `demo-gameroom-catalogue-e2e` |
| Firestore / Auth | `127.0.0.1:8199` / `127.0.0.1:9299` |
| Emulator hub / logging / websocket | `4401` / `4501` / `9300` |

Test builds go into `.firebase/e2e-build` in each repository, separate from
production `dist`. Leave other development servers and their Firestore data
untouched. If another process owns a default test emulator port, set
`GAMEROOM_TEST_EMULATOR_CONFIG` to a local Firebase config with free emulator ports
and the correct room rules path. The test builds inherit the actual emulator
addresses. The three test web-server ports remain fixed in `playwright.config.ts`.

To run a focused story:

```sh
E2E_GREP='one shared game' bun run test:e2e
```

The stories use independent browser identities and real Auth/Firestore emulators.
They cover shared launch/close/reopen, real game state and private hands, reload,
chat, late arrivals, repeated launches, duplicate display names, URL-only games,
mobile browsing and catalog updates. The separate HTTP-origin regression has
no UUID shim and verifies the missing-native-UUID path.

Use `TestStepHelper` for actor and affected-observer assertions and captures.
Wait for assets, fonts, canonical replay and animation readiness. Desktop captures
are 1180×820 at scale 1; mobile is 390×844 with full-page capture. Every decoded
RGBA byte must match. Do not mask content, resize screenshots, add tolerance,
or enable retries to hide failures.

For a visual change, serve it locally and get the user's review first. Only then
explicitly generate references:

```sh
bun run test:e2e:update
```

Inspect the resulting images and run a separate ordinary `bun run test:e2e`.
The three-friend story has two guest-arrival orders; when that story's visuals
change, generate and inspect each order explicitly:

```sh
E2E_REFERENCE_SEAT_ORDER=sam-lee E2E_GREP='three friends' bun run test:e2e:update
E2E_REFERENCE_SEAT_ORDER=lee-sam E2E_GREP='three friends' bun run test:e2e:update
bun run test:e2e
```

CI uses the pinned Linux ARM64 Playwright image in
[ci.yml](../.github/workflows/ci.yml). The
[reference workflow](../.github/workflows/references.yml) can generate Linux
images for inspection; generation is not verification. Keep an ordinary CI run
against the committed references. The `tests/e2e/*-darwin.md` and `*-linux.md`
files are generated story evidence, not implementation guides; update them via
their stories rather than editing the records by hand.

For documentation-only changes, check links and consistency with the named code
and commands. Runtime and visual changes require their relevant checks above.

## Inspect rendering

`bun run dev:lab` serves the fixture-only cabinet lab at
<http://127.0.0.1:5299/dev/shelves?variant=cabinet>. Its camera and cutaway controls
are documented in the [lab guide](../src/lab/README.md). The lab does not use
Firebase and does not replace the actual embedded-game tests.

## Adding a different game

Start with [game integration](INTEGRATION.md). The local stack and E2E runner
currently wire Cribbage and Can’t Stop explicitly; there is no generic game-server
autodiscovery or URL-based capability inference. Add fixtures and endpoint
routing deliberately, using demo projects and the actual game's backend.
