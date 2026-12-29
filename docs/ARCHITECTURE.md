# Current architecture

Gameroom is a Svelte application with a Three.js/Threlte game cabinet, anonymous
Firebase Auth and Firestore. It coordinates a group across independently
hosted games through the [URL integration contract](INTEGRATION.md).

## Room and game lifecycle

One room is one group with at most one current game. All present members are
included in a launch. Each opens its own game iframe above the mounted room.
The iframe key changes on launch/reopen, but not for chat or later arrivals,
so those events do not restart existing game windows.

Any present member can close the shared view. It becomes a recent-game entry;
Gameroom does not distinguish a completed match from a session to resume later.
Reopening preserves its launch URL, external session code and original creator.
A new game keeps the same gathering and conversation.

Gameroom records intended participation. The external game remains responsible
for authentication, seats, game rules, capacity, persistence and outcomes.
Names are preferences. Gameroom and each game keep separate identities/logs.

## Canonical state

[engine.ts](../src/lib/engine.ts) rebuilds state with a pure reducer from ordered,
immutable `rooms/{room}/events/{sequence}` records:

```ts
{ version: 4, id, sequence, actor, intent }
```

Protocol 4 records room creation, membership and chat, plus:

| Intent | Recorded decision |
| --- | --- |
| `game/launched` | New external code and selected catalog ID, title, URL and explicit mode. |
| `game/closed` | Close the shared view identified by its original launch sequence. |
| `game/reopened` | Reopen that saved launch for the room. |

The selected catalog destination is saved at launch. Later catalog edits do not
redirect a recent session. Computed room snapshots, catalog snapshots and external
game outcomes are not canonical events.

[repository.ts](../src/lib/repository.ts) writes the event, command acknowledgement
and metadata index atomically, checking the expected revision. Persisted command
IDs survive ambiguous retries; acknowledged retries do not append a second event.
Only confirmed canonical records are published to the UI. Metadata indexes owner,
members, present members, revision and the nullable current launch sequence; it
is not a second source of room state.

Versions 1–3 remain replayable with their original meanings, including old table
and BGA launch decisions. They are compatibility code, not current UI concepts
or supported new launch APIs. Historical launches supply recent links. A room
can upgrade to protocol 4 and cannot downgrade. Preserve existing history and
change the protocol version before changing replay semantics.

## Catalog and game frame

[catalog-source.ts](../src/lib/catalog-source.ts) signs in anonymously and reads
LauncherUI's `Applications` collection. The typed
[catalog adapter](../src/lib/catalog.ts) accepts explicit `integrated`/`new-tab`
entries with a title and HTTPS WebURL. `Hidden` and `URL` are tabletop fields;
they do not control Gameroom launching. Artwork mappings affect presentation only.

[App.svelte](../src/App.svelte) observes the canonical current game and builds
one URL per present profile. [GameFrame](../src/lib/GameFrame.svelte) mounts a
full-window sandboxed iframe with the rendered corner menu. Close messages are
checked against the current frame window and exact origin. Old activation close
requests are ignored. There are no local hide/return receipts or tab fallbacks.

Game apps must have a different origin from Gameroom. The sandbox allows
scripts, the game's own origin and forms. It grants no popup, top-navigation,
voice/video or general privileged bridge. See the
[integration guide](INTEGRATION.md#3-support-the-actual-iframe-environment).

## Rendering and source map

| Area | Source |
| --- | --- |
| Room commands and replay | `src/lib/engine.ts`, `src/lib/repository.ts`, `firestore.rules` |
| Catalog filtering and adaptation | `src/lib/catalog-source.ts`, `src/lib/catalog.ts` |
| Launch URLs and IDs | `src/lib/launch.ts`, `src/lib/random-id.ts` |
| Shared game view | `src/App.svelte`, `src/lib/GameFrame.svelte`, `src/lib/game-frame.ts` |
| Cabinet meshes, materials and conveyor | `src/lib/cabinet/` |
| Fixture-only rendering controls | `src/lab/` |
| Emulators and game checkouts | `scripts/local.ts`, `scripts/environment.ts`, `scripts/run-suite.ts` |
| Trusted publication | `.github/workflows/pr-preview.yml`, `.github/workflows/publish.yml` |

The three infinite conveyor shelves repeat their game sequences until each has
at least eight carriers. At most 24 box meshes are active; up to 32 game materials
are cached. HTML choices provide accessible selection alongside mesh input.
Wheel, horizontal drag and keyboard controls browse the cabinet; vertical touch
scrolling stays available. The [lab](../src/lab/README.md) uses the same renderer
with fixtures and camera controls.

The [README](../README.md#current-experience) lists current features and limits.
