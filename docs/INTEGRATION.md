# Integrate a game with Gameroom

Gameroom launches independently hosted games through URLs in a full-window
iframe. Each room is one group playing one game at a time. First confirm that
the game can load and authenticate in [the actual iframe](#3-support-the-actual-iframe-environment).
Then implement the URL contract, verify the group flow, and enable its catalog entry.

The reference adapters are
[Cribbage’s launcher](https://github.com/anicolao/cribbage/blob/eb3c391dcfbd0b97d5559a56c0774038bff47472/src/game/launcher.ts)
and [Can’t Stop’s launcher](https://github.com/anicolao/cantstop/blob/43b5e61ab0a86dadba1f74b22c860fb170c056cf/src/game/launcher.ts).
They parse the request and select a game-owned intent. The exact game revisions
used by Gameroom's tests are pinned in [CI](../.github/workflows/ci.yml).

## 1. Accept the launch URL

For an `integrated` catalog entry, Gameroom constructs URLs like these:

```text
https://games.example/your-game/?launch=create&table=A1B2C3D4&name=Alex
https://games.example/your-game/?launch=join&table=A1B2C3D4&name=Sam
```

| Parameter | Meaning |
| --- | --- |
| `launch` | `create` for the original launching profile; `join` for everyone else. |
| `table` | An opaque eight-character uppercase hexadecimal game-session code. It is not the Gameroom room code or a player identity. |
| `name` | That profile's display-name preference, up to 24 characters. Different people can have the same name. |

Parse with `URLSearchParams`. Gameroom sets these three parameters, preserves
other WebURL parameters and the fragment, and removes `returnTo` for integrated
launches. A back link is not required. With no `launch` parameter, your game's
ordinary standalone entry flow can continue to work.

The creator is the person who selected **Play**, which may differ from the
person who created the Gameroom room. That creator remains the creator when
another member reopens the session.

## 2. Create, join and resume in the game

Authenticate using your game's own identity before dispatching game actions.
The URL name is a preference, never an identity or proof of authorization.
Gameroom does not pass its Firebase UID, login token, room log or credentials.
Your backend and game state remain your responsibility.

- **Create:** create the requested session for the authenticated player. If that
  player already belongs to it, resume it. Never overwrite an existing session
  owned by someone else.
- **Join:** wait if the creator has not created the session yet. Guests can
  arrive first; they must not create a substitute session or become its creator.
- **Replay/reload:** recognize existing membership before appending another join
  or create action. Repeated navigation and ambiguous retries must not duplicate
  seats, reset a match, or create another session.
- **Late arrival:** attempt to join the same session. Your game decides whether
  it supports joining after play has begun and how to report a full/closed lobby.
  Gameroom includes all present room members; it does not select a smaller group
  to fit a game's capacity.

Automatically perform setup and joining once the request, identity and canonical
session state are ready. Do not make users re-enter the code or name or press a
second Create/Join button. Starting the actual match, dealing cards, and other
rules-specific actions remain part of the game's own UI.

Closing the iframe does not end the game. Gameroom's **Recent games** reuses the
saved WebURL, session code and original creator. It never creates a replacement
session merely because a game was closed. Preserve game state and membership so
these URLs can resume play using the game's existing identity.

An anonymous game identity can be lost if browser storage is cleared or a new
profile is used. Gameroom has no identity-transfer or account-recovery protocol.
Test authentication and persistence in the embedded browser context you support.

## 3. Support the actual iframe environment

The game must use HTTPS on an origin different from Gameroom. Its redirects,
login flow and framing policy must allow embedding from
`https://gameroom.boardgamescafe.org`. Production and `/prN/` previews share that
same origin. A page that blocks that origin with CSP `frame-ancestors` or
`X-Frame-Options` cannot use this integration.

The current frame is:

```html
<iframe sandbox="allow-scripts allow-same-origin allow-forms"
        referrerpolicy="no-referrer"></iframe>
```

It has no popup, top-navigation, microphone or camera permission. Do not depend
on an opener, the parent DOM, a separate window, or referrer-based identification.
Gameroom supplies the surrounding close control. `window.close()` will not remove
an iframe. Layout and input must work at the available full-window size.

An optional game-origin request can close the shared view:

```js
window.parent.postMessage(
  { type: 'gameroom:close', version: 1 },
  'https://gameroom.boardgamescafe.org'
);
```

This closes the view **for the whole room**, not only the sender. Send it only
for an explicit user action with that meaning. Gameroom checks the current frame
window and exact origin. A redirect to a different origin will not inherit that
permission. For local testing, use the explicit local parent origin as the
message target; production should not use `'*'`.

A game can also omit this message entirely and use Gameroom's corner menu.
Legacy `returnTo` links are accepted by the reference games but are not needed
for new integrations.

## 4. Register the catalog entry

Gameroom reads the existing `Applications` collection in the shared `launcherui`
Firestore project through [the typed adapter](../src/lib/catalog.ts). Use
[ttlauncher's catalog editor](https://github.com/anicolao/ttlauncher), with an
authorized catalog-editor account, to update the intended document.

| Field | Meaning |
| --- | --- |
| Document ID | Stable catalog identity; retain an existing game's ID. |
| `Title` | Display title. |
| `WebURL` | HTTPS browser entry URL used by Gameroom. |
| `GameroomEnabled` | `integrated`, `new-tab`, or `disabled`; a missing value is disabled. |
| `Icon` | Optional HTTPS artwork URL, or a root-relative path resolved against the ttlauncher asset origin. |
| `URL` | Tabletop launch URL; Gameroom does not use it. |
| `Hidden` | Tabletop visibility only; it does not hide a Gameroom game. |

Choose `integrated` only after the create/join and iframe checks pass. That value
is the capability declaration: Gameroom never infers it from the URL, title,
document ID, cover artwork or a discovered manifest.

For a web-only game, an entry can contain:

```json
{
  "Title": "Your Game",
  "WebURL": "https://games.example/your-game/",
  "GameroomEnabled": "integrated",
  "Hidden": true,
  "Icon": "https://games.example/your-game/cover.png"
}
```

For an existing tabletop game, preserve its `URL`, `Hidden` and other fields.
Do not run a catalog-wide migration or seed production data to add one game.
A custom local cover mapping is optional presentation work; the cabinet can
use the catalog icon or a painted fallback.

`new-tab` is the retained catalog spelling for **URL-only** games. These also
open in iframes for all room members, but receive the saved address without
added create/join parameters. They do not provide automatic shared-session
setup and are excluded by the **Shared sessions** filter.

## 5. Test before enabling it

First test your handler directly in two independent profiles with the create
and join URLs above. Then test in Gameroom's frame using local emulators or a
reviewed HTTPS deployment. The [development guide](DEVELOPMENT.md) describes the
existing stack and test commands.

Local catalog records still require an HTTPS `WebURL`. The current emulator
routing in `App.svelte`'s `gameBase` explicitly overrides the endpoint for
Cribbage and Can’t Stop only. To test a new game over local HTTP, add its explicit
emulator-only routing and start its server on a separate loopback origin. Adding
a catalog row alone does not start a server or make an arbitrary HTTP URL valid.
Production always uses the recorded WebURL.

If your game is added to the automated stack, wire its checkout, server,
backend rules and isolated demo project into the test runner deliberately;
Cribbage/Can’t Stop wiring is in `scripts/environment.ts`, `serve-test.ts`,
`run-suite.ts`, and `playwright.config.ts`. Never route tests to production.

For the existing local game servers, startup checks a file named
`gameroom-launch.json` at the game entry point:

```json
{ "game": "your-game-id", "protocol": "gameroom-url", "version": 1 }
```

The `game` value must match the ID expected by that server's test setup. This
file prevents Vite's HTML fallback or a legacy checkout from silently passing
startup. It is a development/test check, not runtime capability discovery.
The URL manifest version, close-message version, and Gameroom room-log version
are separate protocols.

Verify these behaviors with the real game backend:

- One Play action gets every present profile to the same session, without extra
  tabs, code/name entry, or another setup button.
- A guest arriving before the creator waits and then joins that session.
- Duplicate display names still produce independent game identities and seats.
- Host and guest reloads resume the same session and keep their own private state.
- A late room arrival joins without restarting existing frames; a full or
  already-started game produces the game's explicit response.
- A member can close for everyone. Chat and room membership persist. Another
  member can reopen the saved session without duplicate creation or seats.
- Choosing a different game launches the new session and retains recent links.
- HTTPS framing, login and storage work on the actual supported browsers/devices.
  The existing desktop/mobile viewport tests are not physical-device acceptance.
- An HTTP-ancestor test works without assuming native `crypto.randomUUID` exists.
  Keep secure random-ID generation available in that environment, as in the
  reference games' compatibility implementation.

For Gameroom E2E, use `TestStepHelper`, independent browser identities and real
Auth/Firestore emulators. Capture the actor and affected observers. Review visual
changes locally before explicitly updating and inspecting reference images;
then run ordinary exact verification. Details are in
[verification](DEVELOPMENT.md#verification).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Game absent from the cabinet | Exact mode string, nonblank title, valid HTTPS WebURL, and catalog read/auth errors. `Hidden` is not the Gameroom switch. |
| Players land in separate sessions | Every URL must use the supplied `table`; joining must not generate a fresh code. |
| Game asks for setup again | Dispatch the parsed create/join request after authentication and replay are ready. |
| Guest becomes creator | Wait for the requested session instead of creating one on an empty read. |
| Reload/reopen duplicates a seat | Check existing game-owned membership before appending a new action. |
| Blank or blocked iframe | Framing policy, redirects, sandbox requirements, and embedded authentication/storage. |
| Close message ignored | Current source window, exact destination origin, target parent origin, message type and version. |
| Local startup rejects the game | Correct checkout, port, and `gameroom-launch.json`; an HTML response is not a capability manifest. |

The executable URL behavior is in [launch.ts](../src/lib/launch.ts); frame
validation and close-message handling are in
[game-frame.ts](../src/lib/game-frame.ts) and
[GameFrame.svelte](../src/lib/GameFrame.svelte).
