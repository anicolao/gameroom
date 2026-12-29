# Deployment and operations

Production is <https://gameroom.boardgamescafe.org/>. Same-repository PR N previews
use `https://gameroom.boardgamescafe.org/prN/`. Both use the shared `launcherui`
Firebase project for room history and the existing `Applications` catalog.

## Firebase client configuration

[.env.example](../.env.example) lists the browser configuration. Supply both
`VITE_FIREBASE_*` (rooms) and `VITE_CATALOGUE_FIREBASE_*` (catalog) values. The
hosted application uses LauncherUI's public Firebase web configuration for both.
Enable anonymous Firebase Auth. Gameroom's catalog client only reads records.

`PUBLIC_BASE_PATH` is `/` for production and `/prN/` for a preview. The
`VITE_*_USE_FIREBASE_EMULATORS` switches are false in hosted builds. Local demo
configuration and projects are described in [development](../docs/DEVELOPMENT.md).

Firebase web configuration is public client configuration, not an Admin key.
Service-account credentials and refresh tokens never belong in a browser build.
Cloudflare credentials belong in ignored `.env`, outside Vite's `VITE_*` namespace.

## Shared Firestore rules

The shared project contains Gameroom rooms, catalog editor permissions, and
protected user records. Deploy its combined rules only through:

```sh
node scripts/deploy-shared-rules.cjs
```

The script uses the signed-in Firebase CLI account and compares production with
`launcherui-before.rules` and `launcherui.rules`. It exits successfully if the
after source is already deployed, deploys only from the exact reviewed before
source, and stops if either comparison fails. These files are reviewed sources,
not automatically refreshed exports of current production.

For a rules change:

1. Read the actual current production rules and review all source files.
2. Preserve Applications/editor/user permissions while changing the room block.
   Capture the reviewed before source and the intended combined after source.
3. Run the standalone and shared-project rules tests, plus the relevant launch
   checks from [verification](../docs/DEVELOPMENT.md#verification).
4. Deploy with the guard above and verify the released source by readback.

Never deploy standalone `firestore.rules` or ttlauncher's standalone catalog
rules over `launcherui`. Standalone room rules are for independent projects and
emulators. Protocol-4 validation protects the current-game index, immutable
events, attribution, membership and command acknowledgements. Versions 1–3
remain supported for historical replay; upgraded rooms cannot downgrade.

Manage individual catalog entries through the editor and the
[integration guide](../docs/INTEGRATION.md#4-register-the-catalog-entry).
Catalog configuration changes are separate from room-rule deployment.

## Publishing production and previews

[PR preview](../.github/workflows/pr-preview.yml) builds same-repository PRs with
a read-only repository token and public Firebase client configuration, then
uploads the static `preview-site` artifact. It does not deploy Pages or receive
a deploy key. It runs type and unit checks; full verification runs separately in
[CI](../.github/workflows/ci.yml).

[Publish Pages](../.github/workflows/publish.yml) runs from trusted `main` code.
It validates the completed preview build's repository, workflow, PR head SHA and
artifact identity, extracts website files safely, and publishes only that PR's
numbered directory. It never executes PR code with deployment credentials.
Automatic publication skips stale or closed PRs. Fork previews must not be
published on the trusted application origin.

A push to `main` publishes the production root. The workflow's manual dispatch
can take a `preview_run_id` to publish a validated archived preview build,
including one for a merged PR. With no preview input, it publishes `main`.

Publication preserves other numbered previews and the production root as
appropriate. Artifact upload completes before the separate Pages deployment
job. The `github-pages` environment permits only `main`, and publication uses
one concurrency group. `deployment.json` records the source commit and Actions
run; inspect it when checking which build is served. Older `/pr-N/` addresses
redirect to `/prN/`.

The custom domain uses a DNS-only Cloudflare CNAME to `anicolao.github.io`.
GitHub Pages handles TLS and HTTPS enforcement. The repository's Pages setting
is authoritative; `public/CNAME` records the intended hostname.

## Preview data and browser identity

Previews create real room events/messages in the shared production project.
Use local demo projects for automated fixtures; never seed or bulk-modify the
production catalog for testing.

Production and numbered previews intentionally share a browser origin, storage
and Firebase anonymous identity. A path is not a security boundary against
same-origin code. Publish only trusted, validated previews. Independent browser
profiles provide independent identities for group testing.
