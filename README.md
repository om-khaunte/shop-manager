# 114 Shop

Interactive shop-floor map for [Team 114](https://team114.org). It helps people find tools and materials in the robotics workshop, and lets admins keep the floor plan and storage layouts accurate as the shop changes.

## What it is

The app is a map of the shop — machines, benches, cabinets, doors, and walls — drawn top-down. You pan and zoom like a normal map, search for a unit or compartment, and jump straight to where something lives.

Storage isn’t just a box on the floor. Each unit can be broken into drawers, cubbies, shelves, bins, and boxes. Searching for a specific drawer flies the camera to that cabinet and opens a front-elevation view with the exact compartment highlighted, plus a mini-map so you know where to walk.

The current layout started from walkthrough photos and a hand sketch. It’s marked as a draft: sizes are relative, not surveyed feet or meters, and storage interiors are configured unit by unit rather than guessed.

## How it works

### Map and search

The floor plan is an SVG map with its own camera (pan, zoom, fit). Objects sit in layout coordinates; zooming the window never changes saved geometry. Search covers object names, labels, codes, and every storage compartment in the tree — not just what’s visible on the floor.

When you pick a search result, the app resolves that location through its parents (for example bin → drawer → cabinet), centers the map on the unit, and opens a locate view: full wall elevation with the target lit, breadcrumb path, and a shop mini-map.

### Storage model

Locations form a tree rooted at a map object:

- a **unit** on the floor (cabinet, rack, shelf run)
- then **drawers**, **cubbies**, **slots**, **bins**, or **boxes** inside it

Items (inventory) aren’t in the product yet, but the model is built for them: an item will point at a leaf location ID. Moving a cabinet, renaming a drawer, or changing a display code won’t break that link.

Compartment edits **archive** instead of delete. Shrinking a grid keeps the old cell IDs so growing it again restores the same compartments. That keeps future item assignments stable.

### Editing the layout

Admins can enter edit mode: add objects, drag and resize, rotate, duplicate, lock, undo/redo. Edits stay local until **Save**. If someone else saved first, you get a conflict choice — load their version or overwrite after confirming.

Saves go through Firestore with a **revision** counter. Each successful save must be exactly `previous + 1`. The client and the security rules both enforce that, so two people can’t silently clobber each other.

### Who can change what

There are two access modes:

- **Open** — anyone with the link can view and edit (still validated by rules; deletes are denied).
- **Accounts** — anyone can view and search without signing in. To edit, you sign in and request access; an admin approves you as an editor (or promotes you to admin).

The UI hides edit controls for viewers; the rules independently reject unauthorized writes.

## Stack

Next.js 15 · TypeScript · Tailwind CSS 4 · Firebase Auth & Firestore

```
src/components/   map, storage diagrams, shell UI
src/lib/model/    layout, locations, seed data, history
src/lib/geometry/ camera and footprints
src/lib/persistence/  local demo + Firestore
firebase/         security rules and emulator config
```

## Try it

```bash
npm install
npm run dev
```

`/` is the live app (needs Firebase env vars from `.env.example`). `/demo` is a local sandbox that stores data in the browser so you can poke around without a backend.
