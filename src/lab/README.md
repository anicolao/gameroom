# Cabinet rendering lab

```sh
bun run dev:lab
```

Open <http://127.0.0.1:5299/dev/shelves?variant=cabinet> for the product cabinet
with camera and geometry controls. Vite hot reload supports rendering iteration.

The lab uses eight local fixtures and the same renderer as the production
cabinet. It does not mount the room application, authenticate, read the live
catalog, or write Firestore. Embedded-game integration is tested in the actual
room application; see [development](../../docs/DEVELOPMENT.md).

## Controls

- Wheel/trackpad and horizontal drag move the conveyor.
- Run/pause and Space toggle continuous transport. The slider scrubs a position.
- Arrow controls move by a box; sidebar controls move by four.
- A box or its accessible HTML choice selects that game.
- Orbit camera enables drag/zoom inspection; turn it off to restore conveyor input.
- Cutaway reveals the return path and seam.
- Spacing, box scale, lighting, speed and camera controls update the scene live.
- Copy setup link preserves settings in the URL.
- Hide controls gives a scene-only view; Escape restores the controls.

## Available views

| `variant` query value | Rendered view |
| --- | --- |
| `cabinet` | The enclosed walnut cabinet used by the room, with diagnostic cutaway. |
| `magic` | Exposed track with a rear tunnel; the tunnel cover can be removed for inspection. |
| `wall` | Wall-mounted view for inspecting the concealed rear path. |

`/dev/animations` is an alias. Select the cabinet explicitly when inspecting the
room's geometry. The other implemented views are renderer tools, not alternate
room launch modes.

`src/lib/cabinet/conveyor.ts` samples the loop and transport motion. `CabinetScene`
and `GameBox` own the shared scene and box geometry/materials. The wall/tunnel
occludes the seam instead of fading the boxes. Material provenance is in
[material sources](../../public/materials/SOURCES.md).

For visual product changes, serve the room for review before updating exact E2E
references. The lab is a fast inspection tool; it does not replace those tests.
