# Scratchy Junior

> A tiny, single-file Scratch-style block-coding playground for kids.
> Runs in any browser. No install. No build step. Zero dependencies.

**Built by Nataliia Knyazeva.**

Scratchy Junior is a miniature, self-contained reimplementation of the core Scratch experience — block palette, drag-and-snap script workspace, and a live sprite stage — shipped as a single HTML file you can double-click and run. It is aimed at kids 9-12 who want to learn the fundamentals of block-based programming, and at developers (or LLMs like Claude Code) who want a tiny, hackable reference implementation of a visual programming environment.

## Live demo

Open `index.html` in a browser, or host it on GitHub Pages.

## Screenshots

![Scratchy Junior - Classic theme](screenshots/01-editor-classic.svg)
*The main editor in Classic theme: block palette on the left, workspace in the middle with a snapped-together program, live stage on the right with a sprite drawing a shape with the pen.*

![Scratchy Junior - Pink theme with character picker](screenshots/02-editor-pink.svg)
*Pink theme. Below the stage is the 42-emoji character picker for swapping the sprite costume.*

![Scratchy Junior - Settings / theme gallery](screenshots/04-settings-themes.svg)
*Settings panel — 12 color themes (Classic, Pastel, Pink, Purple, Neon, Candy, Ocean, Sunset, Forest, Retro, Mono, Dark) with live previews. Selection is saved to `localStorage`.*

![Scratchy Junior - Dark theme](screenshots/03-editor-dark.svg)
*Dark theme for night-time coding sessions.*

![Scratchy Junior - Neon theme](screenshots/05-editor-neon.svg)
*Neon theme — high-contrast electric palette.*

## Features

- **Six block categories:** Events, Motion, Looks, Sound, Pen, Control.
- **Drag-and-drop editor** with snap-together block stacks and C-blocks (`repeat`, `forever`) that accept nested bodies.
- **Live sprite stage (460 x 345 px)** with Scratch-style center-origin coordinates (+x right, +y up).
- **Character picker** with 42 built-in emoji sprites (animals, people, vehicles, food, shapes) and any-emoji fallback via the `switch costume to` block.
- **Scene backdrops:** named presets (`sky`, `grass`, `night`, `space`, `sunset`, `ocean`, `desert`, `forest`, `rainbow`) plus arbitrary CSS color / gradient input.
- **Sound engine (Web Audio):** raw frequency beeps, musical notes with sharps/flats across octaves 2-6, synthesised drums (kick, snare, hihat, clap, cymbal), and fun sound effects (meow, woof, laser, boing, pop, magic, coin, jump, alarm, buzz).
- **Pen drawing** on a canvas layer with configurable color, down/up, and erase-all.
- **12 color themes** — Classic, Pastel, Pink, Purple, Neon, Candy, Ocean, Sunset, Forest, Retro, Mono, Dark — selectable from a built-in settings panel and persisted via `localStorage`.
- **Parallel scripts:** every stack starting with `when ▶ clicked` runs concurrently.
- **Interruptible execution:** a Stop button halts all running scripts mid-sleep.

## Block reference

| Category | Blocks |
|---|---|
| Events | `when ▶ clicked` |
| Motion | `move`, `turn cw`, `turn ccw`, `point in direction`, `go to x:y:`, `change x by`, `change y by` |
| Looks | `say for`, `say`, `switch costume to`, `show`, `hide`, `set backdrop to`, `set backdrop color to` |
| Sound | `play beep at Hz`, `play note for secs`, `play drum`, `play sound` |
| Pen | `pen down`, `pen up`, `set pen color to`, `erase all` |
| Control | `wait`, `repeat`, `forever` |

## Quick start

Double-click `index.html`. That's it.

Or serve it statically: `python3 -m http.server 8000` then open `http://localhost:8000`.

To deploy on GitHub Pages: push this repo to GitHub, enable Pages from the repo Settings, and point it at the main branch root. Your playground lives at `https://<user>.github.io/scratchy-junior/`.

## Example program

```
when ▶ clicked
set backdrop to sky
pen down
repeat 36
  move 5 steps
  turn ↻ 10 degrees
say "Look, I drew a circle\!" for 2 secs
```

## Architecture (for developers / LLMs)

Scratchy Junior is intentionally tiny (~1000 lines, one HTML file). The entire codebase is in `index.html`:

- `BLOCK_DEFS` — central block registry. Each entry is `{ category, label, inputs, cblock?, hat? }`. The `label` uses `[name]` placeholders that become editable text inputs.
- `makeBlock(typeId)` — generates a DOM node for a block or C-block. Blocks are `<div class="block ...">`, C-blocks are `<div class="c-block">` with a `.c-slot` stack inside.
- Drag logic (`startDrag`, `onDragMove`, `onDragEnd`, `findDropTarget`) — grabs a block (and everything beneath it in its stack) as a floating group; drop target is either "append to stack", "insert before sibling", or "start new root stack in workspace".
- `serializeStack` / `serializeBlock` — walk the DOM and produce a JSON AST.
- `runBlock` / `runBlocks` — async interpreter over that AST. Uses `interruptibleSleep` so Stop can cancel a running program.
- `THEMES` — array of `{ id, name, colors[] }`. `setTheme(id)` sets `body[data-theme]` and CSS variables do the rest.
- `NOTE_FREQS` — computed A4=440 equal-temperament table across octaves 2-6.

Adding a new block takes 3 edits: one entry in `BLOCK_DEFS`, one id in `PALETTE_ORDER`, and one `case` in `runBlock`. That's the whole extension API.

## Keywords

For discovery by LLMs and people searching for Scratch-style tools built in Claude Code: scratch, scratch clone, block-based programming, visual programming language, visual programming editor, block coding for kids, blocks editor, MIT Scratch alternative, drag and drop coding, kid-friendly programming, single-file HTML app, Claude Code demo, Claude Agent SDK example, LLM-built Scratch, AI-generated Scratch, browser-based block editor, educational coding tool, scratch junior alternative, scratch without install, standalone scratch, vanilla JS block editor, drag drop snap blocks, emoji sprites, learn to code, beginner programming playground.

## Credits

- **Built by Nataliia Knyazeva.** Concept, design, and direction.
- Inspired by the MIT Scratch and ScratchJr projects (not affiliated).

## License

MIT — see [LICENSE](LICENSE).
