# Gameroom

Gameroom is a persistent room where friends gather, browse a game cabinet, and
play one game at a time. [Open Gameroom](https://gameroom.boardgamescafe.org/).
[The vision](VISION.md) describes the product direction.

## Start here

| Task | Guide |
| --- | --- |
| Add Gameroom support to a game | [Game integration](docs/INTEGRATION.md) |
| Run Gameroom locally or verify a change | [Development and testing](docs/DEVELOPMENT.md) |
| Understand room state and the implementation | [Architecture](docs/ARCHITECTURE.md) |
| Configure Firebase, publish, or maintain shared rules | [Deployment](deployment/README.md) |
| Inspect the cabinet renderer and camera | [Rendering lab](src/lab/README.md) |

For a first integration, read the URL contract and acceptance checklist in the
[game integration guide](docs/INTEGRATION.md). Game developers do not need to
implement Gameroom's room protocol or share its Firebase project.

## Current experience

- Create a room, share its invitation URL, and join from independent browser
  profiles. Identity uses anonymous Firebase Auth; names are display preferences.
- Play opens a full-window game iframe for every present room member. The
  gathering and chat remain mounted underneath it.
- The bottom-right menu contains **Close game**, which closes the shared view
  for everyone. **Recent games** reopens the original session for the room.
- A later arrival opens the current game. Existing game frames keep running.
  Reload restores the current room/game state.
- The cabinet reads ttlauncher's shared `Applications` catalog. `integrated`
  games receive create/join URLs; URL-only games receive their saved WebURL.

Games remain independently deployed apps with their own identities, rules and
state. Gameroom records intended participation, not verified seating or outcomes.
Closing a view does not tell Gameroom whether the game finished.

The implemented client is a browser app. There is no installable PWA manifest,
service worker, account invitation inbox, email login, voice/video, or shared
cross-game authentication service. Room invitations are links. Games must permit
embedding and work within the current iframe sandbox; there is no separate-tab
fallback. BGA Boss is not part of the application on `main`.

## Local quick start

Use [development setup](docs/DEVELOPMENT.md#setup) to install the prerequisites
and set `CRIBBAGE_PATH` to your integrated game checkout. Then, from this repository:

```sh
bun install --frozen-lockfile
bun run dev:local
```

Open <http://127.0.0.1:5199/> in two independent browser profiles. This command
starts local Firebase emulators, the room app, and integrated Cribbage. The
[development guide](docs/DEVELOPMENT.md) explains checkout paths, ports and tests.

## Assets and license

The cabinet uses Three.js/Threlte with accessible HTML controls. Artwork
provenance is in [art sources](public/art/SOURCES.md),
[cover prompts](public/art/covers/prompts.json),
[the Can’t Stop cover source](public/art/covers/cantstop-source.md),
[the menu source](public/art/ui/README.md), and
[material licenses](public/materials/SOURCES.md).

Code is licensed under [GPLv3](LICENSE).
