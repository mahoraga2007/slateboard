# SlateBoard

A clean, modern online whiteboard with switchable **dot** and **graph paper** backgrounds and a built-in interactive **Geometry Box**.

**Live site:** https://mahoraga2007.github.io/slateboard/

## Features
- **Backgrounds:** Dot grid, graph paper (minor & major gridlines), blank canvas, 4 board surfaces (White, Warm Paper, Soft Ice, Slate Dark), and snap-to-grid toggle.
- **Drawing & Notes:** Freehand pen, translucent highlighter, swipe eraser, sticky notes, text boxes, interactive checklist cards, shapes, and smart connector arrows.
- **Images:** Upload, drag-and-drop, or paste (`Ctrl+V`) images directly onto the board.
- **Interactive Geometry Box (`G`):**
  - **Ruler (cm / mm):** Move, rotate (snaps to 15°; hold `Shift` for 1°), resize length, and magnetically snap strokes along either edge.
  - **Protractor (180°):** Dual degree scales, draggable sightline arm, arc snapping, and one-click **Stamp angle**.
  - **Set Squares (`45°` & `30°/60°`):** Drafting triangles with cm markings and magnetic pen edge snapping.
  - **Compass:** Reposition pivot needle, adjust radius, sweep exact arcs, or stamp a full 360° circle.
- **2-Person Live Room (WebRTC P2P):** Click **Live** to create a room code & shareable `?room=` link. Real-time drawing, sticky notes, shapes, checklists, images, backgrounds, and optional Geometry Box sync with live named cursor—no login or server required.
- **Exports & Persistence:** Undo/redo, duplicate, auto-save in browser `localStorage`, and high-DPI PNG export (with grid or transparent).

## Running locally
Open `index.html` in any modern browser — zero build tools or external dependencies required.
