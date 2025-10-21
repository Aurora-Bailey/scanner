# Scanner

A neon-themed SvelteKit workspace that combines a command palette, barcode/QR tooling, and a few demo pages. The app is optimised for operators who use a Bluetooth barcode scanner and multiple cameras to capture context around every scan.

## Table of contents
- [Getting started](#getting-started)
- [Features](#features)
  - [Quick command palette](#quick-command-palette)
  - [Scanner-aware overlays](#scanner-aware-overlays)
  - [Import station](#import-station)
  - [QR label studio](#qr-label-studio)
  - [Reference pages](#reference-pages)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Project structure](#project-structure)
- [Customization guide](#customization-guide)
- [Troubleshooting](#troubleshooting)

## Getting started
1. Install dependencies (Node 20+ is recommended):
   ```bash
   npm install
   ```
2. Start the Vite dev server and open the app in your browser:
   ```bash
   npm run dev -- --open
   ```
3. Run the type checker whenever you modify TypeScript files:
   ```bash
   npm run check
   ```
4. Build a production bundle:
   ```bash
   npm run build
   ```
   Preview the build locally with `npm run preview`.

> The QR label studio and the import station rely on camera access (`navigator.mediaDevices`). Use a browser that supports these APIs (recent versions of Chrome, Edge, or Firefox) and grant camera permissions when prompted.

## Features

### Quick command palette
The global `<Header>` component renders a bottom-sheet command palette that can be opened from any page. It contains a curated list of "actions" defined in [`src/routes/Header.svelte`](src/routes/Header.svelte). Actions can be plain navigation links or suggested terminal commands.

- Press <kbd>Esc</kbd> or click the floating action button to toggle the palette.
- Start typing to filter the visible actions by their name.
- Toggle the hamburger icon to show only favourites. With the menu open you can press a number key (<kbd>0</kbd>-<kbd>9</kbd>) to execute the corresponding favourite.
- Use <kbd>↑</kbd>/<kbd>↓</kbd> to move through the filtered actions and <kbd>Enter</kbd> to navigate.

### Scanner-aware overlays
The app keeps track of the latest scan and how many scans have been processed via the writable stores defined in [`src/lib/stores/scanner.ts`](src/lib/stores/scanner.ts). Operators can:

- Start a capture by typing <kbd>#</kbd> on their Bluetooth scanner. Everything typed afterwards is buffered until <kbd>Enter</kbd> is pressed.
- Once <kbd>Enter</kbd> is received the buffer is committed to the shared `scanner` store and the `scancount` increments. The most recent values are always shown in the command palette footer and on the home page.

This lightweight mechanism makes it easy to plug the current scan into any route that subscribes to the store.

### Import station
The `/import` route provides a multi-camera dashboard for validating incoming scans.

- Every detected camera is listed with a toggle button. Activate a feed to start streaming video and click the video to rotate the captured frame.
- When a new scan arrives the page captures a still image from every active feed and stores it alongside the scan. Entries are confirmed asynchronously to mimic a background validation pipeline.
- Successful scans disappear automatically after a short delay. Failed scans keep their snapshots and also append a QR code for the scanned value.

### QR label studio
The `/qr` route generates printable barcode + QR code labels.

- Configure the starting index, the number of labels to generate, and whether identifiers should be unique.
- Each identifier is rendered as a CODE39 barcode, a QR code that points to `https://hwab.com/i/{identifier}`, the human-readable code, and a vertical annotation.
- Use the built-in controls to print straight from the browser or export a stacked PDF via `jsPDF`.

### Reference pages
The project ships with a handful of additional routes derived from the SvelteKit starter template, including `/about` and `/sverdle`. They are useful when testing navigation and form handling but are not directly tied to the scanning workflow.

## Keyboard shortcuts
These shortcuts are available globally unless otherwise noted:

| Shortcut | Action |
| --- | --- |
| <kbd>Esc</kbd> | Toggle the command palette |
| <kbd>#</kbd> | Begin capturing input from a Bluetooth scanner |
| <kbd>Enter</kbd> | Commit the buffered scan when capturing, or trigger the selected action when the palette is open |
| <kbd>↑</kbd>/<kbd>↓</kbd> | Navigate the command list when the palette is open |
| <kbd>0</kbd>-<kbd>9</kbd> | Execute the indexed favourite while the hamburger mode is active |

## Project structure

```
static/                 # Static assets served as-is
src/app.css             # Global neon/tailwind styling
src/lib/stores/         # Shared Svelte stores for scanner state
src/routes/+layout.svelte   # Global layout with header/footer
src/routes/+page.svelte     # Home page that echoes the current scan
src/routes/import/      # Multi-camera import station
src/routes/qr/          # QR + barcode label generator
src/routes/sverdle/     # Demo game from the SvelteKit starter
```

## Customization guide
- **Actions:** Update the `actions` array inside [`src/routes/Header.svelte`](src/routes/Header.svelte) to add, remove, or re-order quick actions. Each entry can be marked as a favourite (`fav: true`) to include it in hamburger mode.
- **Scanner consumers:** Import `scanner` and `scancount` from [`src/lib/stores/scanner.ts`](src/lib/stores/scanner.ts) to read the latest scan or register reactive side effects.
- **Camera defaults:** Adjust the preferred resolution passed to `startCamera` in [`src/routes/import/+page.svelte`](src/routes/import/+page.svelte) if your cameras need different dimensions.
- **Label styling:** Modify the canvas drawing logic inside [`src/routes/qr/+page.svelte`](src/routes/qr/+page.svelte) to change fonts, colours, or layout of the generated labels.

## Troubleshooting
- **No cameras detected:** Ensure your browser has permission to use each camera. Reloading the `/import` page after granting access will re-enumerate devices.
- **Scanner input is ignored:** Verify that your scanner can send the leading `#` character before the payload. You can also simulate a scan by focusing the window, typing `#SAMPLE123` and pressing <kbd>Enter</kbd> on your keyboard.
- **PDF export fails:** Some browsers block pop-ups for automatic downloads. Allow downloads from the site or use the built-in print button instead.

