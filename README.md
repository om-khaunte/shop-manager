# 114 Shop

Interactive shop-floor map for [Team 114](https://team114.org) — find tools and materials, configure storage, and keep the workshop layout up to date.

Built with **Next.js 15**, **TypeScript**, **Tailwind CSS 4**, and **Firebase** (Auth + Firestore).

## Features

- **Floor plan map** — pan, zoom, and search the shop; locate a unit and see exactly which drawer, cubby, or bin you need
- **Layout editor** — admins can add, move, resize, and rotate objects, with undo/redo and explicit save
- **Storage configuration** — set up drawers, cubbies, shelves, and bins with stable IDs that survive layout changes
- **Themes** — light, dark, and system preference
- **Access modes** — open editing for the whole team, or optional Google / email sign-in with admin-approved editors

## Quick start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Route | Purpose |
| --- | --- |
| `/` | Live app (requires Firebase env vars) |
| `/demo` | Local demo — admin mode, data in `localStorage` (`114shop:demo:v1`) |

Without Firebase configuration, `/` shows a setup message and a link to `/demo`. It does not silently fall back to local data.

## Map controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Pan | Drag empty space (or anything in view mode); Alt+drag or middle-drag in edit mode | One-finger drag (in edit mode: use **Pan** in the edit bar) |
| Zoom | Wheel / trackpad pinch (anchored at cursor), `+` `-` | Pinch |
| Fit map | `0` or **Fit map** | Fit control (bottom right) |
| Select | Click; Tab to focus objects, Enter to select | Tap |
| Center selection | `F` or **Center on map** | **Center on map** |
| Theme | Sun/moon in the top bar; System / Light / Dark in the account menu | Same |
| Floor grid | `G`, grid button, or **Grid** in the layer panel | Grid button |
| Find | `/` focuses **Find on map** | Search box |
| Cancel | `Esc` — cancel drag, then close locate view, then deselect | — |

### Edit layout (admins)

**Edit layout** opens a second toolbar: drag to move, handles to resize, `R` / `Shift+R` rotate 90°, arrow keys nudge (Shift = 5×), `L` lock, `⌘D` duplicate, `Delete` remove, `⌘Z` / `⇧⌘Z` undo/redo, `⌘S` save. Snap is on by default; hold Alt to bypass. View mode never moves objects.

Changes stay local until **Save**. **Discard** restores the last saved layout. Leaving with unsaved edits triggers the browser warning.

## Firebase setup

Default mode is **open access** (`NEXT_PUBLIC_AUTH_MODE=open`): no sign-in; anyone with the link can view and edit. An “Open access” badge appears in the top bar. Deployed rules (`firestore.open.rules`) still restrict writes to `shop-114`, validate layouts and locations, require each save to advance `revision` by one, and deny deletes.

1. Create a Firebase project and enable **Cloud Firestore** (production mode).
2. Register a web app and copy its config into `.env.local` (see `.env.example`).
3. Deploy rules: `npm run deploy:rules`.
4. Open the app and choose **Create draft layout** once. Later saves go to Firestore.

### Optional sign-in (Google or email + password)

When enabled, anyone can view, search, and locate without an account. Signing in is only required to edit: users request access; admins approve them as **editors** (or promote to **admin**). Until you switch modes, the live site stays in open access.

1. Firebase console → **Authentication → Sign-in method**: enable **Google** and **Email/Password**.
2. **Authentication → Settings → Authorized domains**: add your deployment domain(s).
3. Publish `firestore.rules` (console or `npm run deploy:rules`) **before** switching modes.
4. Set `NEXT_PUBLIC_AUTH_MODE=accounts` locally and on the host, then redeploy.
5. Bootstrap the first admin (there is no self-serve “make me admin”):
   1. Open the site, sign in, and send an access request.
   2. In Firestore, create `shops/shop-114/members/{yourUid}` with `role` = `admin` (string). Optional: `displayName`, `email`.
   3. The UI updates live — you should see **Edit layout** and **Edit access…**.
6. If Google sign-in returns you to the map still signed out (common on Safari and mobile), set `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` to your site domain (e.g. `shop.team114.org`, no scheme) and redeploy. Add `https://<domain>/__/auth/handler` as an authorized redirect URI on the Google OAuth web client. Email/password sign-in does not need this.
7. Additional users request access; approve them under **Edit access…**. Nobody can change their own role.

The UI hides editing for viewers; `firestore.rules` independently rejects layout and storage writes unless the signed-in user has role `admin` or `editor` (covered by `npm run test:rules`).

### Deploying on Vercel

Import the repo, set the same `NEXT_PUBLIC_*` variables (including `NEXT_PUBLIC_AUTH_MODE`) for Production and Preview, and deploy. With sign-in enabled, add Vercel domains under Firebase Auth authorized domains. `/demo` remains available on every deployment.

### Emulators

Requires Java 11+.

```bash
npm run test:rules        # Firestore emulator + rules tests
npm run emulators         # auth :9099, firestore :8080, storage :9199, UI :4000
npm run dev:emulators     # app against emulators (project demo-114-shop)
npm run seed:emulator -- <uid> admin
```

## Tests

```bash
npm test            # geometry, history, serialization, locations, compartments, conflicts
npm run test:rules  # viewer / editor / admin authorization against the emulator
```

## Project structure

```
src/lib/geometry/       camera, footprints, resize
src/lib/model/          types, layout ops, locations, seed, history
src/lib/editor/         draft history, save / conflict state
src/lib/persistence/    repository interface, local demo, Firestore
src/components/map/     SVG map, gestures, labels, camera
src/components/storage/ elevation diagrams, storage config
src/components/shell/   chrome, inspector, search, dialogs
firestore.rules · storage.rules · tests/rules/
```

Rendering, geometry, and persistence stay separate: geometry is pure, the renderer reads a `Layout`, and repositories only see serialized documents.

## Data model

```
shops/{shopId}                  name, activeLayoutId
shops/{shopId}/members/{uid}    role: "admin" | "editor" | …
shops/{shopId}/layouts/{id}     name, schemaVersion, revision, size, objects, …
shops/{shopId}/locations/{id}   parentId, mapObjectId, kind, label, code, compartments, …
shops/{shopId}/items/{id}       (planned) inventory items tied to leaf locations
```

- **Map objects** store center `x, y`, `w, h`, and `rotation` (0/90/180/270) in layout units. Camera and window size never affect saved geometry.
- **Walls and doors** are ordinary objects (`wall`, `door`); the room outline is data.
- **Locations** form a tree (`unit → drawer → bin`, etc.). Items will reference leaf location IDs so moves and renames do not break assignments.
- **Compartment edits archive instead of delete**, preserving IDs when grids shrink and grow. Firestore rules deny location deletes.
- **Locate** resolves a location, flies the camera, opens the elevation diagram, and highlights the path to the leaf.

### Saving and conflicts

Saves use a Firestore transaction: read `revision`, refuse if it does not match the editor’s base, then write `revision + 1` and changed docs. Rules independently require `revision == previous + 1`. Concurrent saves produce a conflict banner — load the remote version or confirm overwrite.

### Layout document size

The floor plan lives in one layout document for atomic revisions. Firestore’s 1 MiB document limit is well above the current shop (~45 objects ≈ 15 KB; rules cap at 1,500 objects). If the map grows substantially, objects can move to a subcollection while keeping `revision` on the parent layout document.

## Draft map notes

The seed layout (`src/lib/model/seed.ts`) is based on walkthrough photos and a hand sketch. It is labeled **Draft — not measured**; objects start as `draft`.

- **Orientation** — classroom glass partition at the top (display convention, not north).
- **Units** — 1200 × 1800 arbitrary units; sizes are relative, not feet or meters.
- **Grouped footprints** stand in for clusters that are not fully confirmed (tool storage, saw stations, drill presses, etc.).
- **Storage interiors** (drawer counts, cubby grids) are not inferred — configure them on each unit.
- **No clearance or code claims** — aisles may look open; nothing validates walkways or compliance.
