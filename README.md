<p align="center">
  <img src="docs/banner.png" alt="Quil: a quieter space to write. A native desktop text editor, written in Tulpa." width="100%">
</p>

<p align="center">
  <a href="https://github.com/HermiTech-L3C/Quil-TulpaText/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/HermiTech-L3C/Quil-TulpaText/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="tulpa.json"><img alt="Version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-5b7cfa"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue"></a>
  <a href="https://github.com/LoQiseaking69/Tulpa"><img alt="Written in Tulpa" src="https://img.shields.io/badge/written%20in-Tulpa%20%E2%89%A53.7-7a5cff"></a>
  <a href="https://github.com/HermiTech-L3C/tulpa-ui"><img alt="Built on tulpa-ui 0.2" src="https://img.shields.io/badge/built%20on-tulpa--ui%200.2-3a8dde"></a>
  <br>
  <img alt="Platforms: Linux, macOS, Windows" src="https://img.shields.io/badge/platforms-Linux%20%7C%20macOS%20%7C%20Windows-444">
  <img alt="Ships with SephOS" src="https://img.shields.io/badge/ships%20with-SephOS-6f42c1">
  <img alt="Tests: 22 passing" src="https://img.shields.io/badge/tests-22%20passing-2ea44f">
  <img alt="Capabilities: fs, proc" src="https://img.shields.io/badge/capabilities-fs%20%C2%B7%20proc-555">
  <a href="https://github.com/HermiTech-L3C"><img alt="HermiTech" src="https://img.shields.io/badge/by-HermiTech-0b1d3a"></a>
</p>

# Quil

**A text editor for writing, written entirely in [Tulpa](https://github.com/LoQiseaking69/Tulpa) on
[tulpa-ui](https://github.com/HermiTech-L3C/tulpa-ui).**

Quil puts your words in a calm, centred page that wraps softly at its edge, and keeps everything
you type, even what you never saved, until you save it. It runs anywhere tulpa-ui-desktop does
(Linux X11/Wayland, macOS, Windows) and ships on the SephOS desktop.

```sh
tulpa main.rav [FILE[:LINE]]...        # no files: your last session comes back
```

![Quil in the Night theme, with the Markdown look](docs/screenshots/night-theme.png)

| Focus mode | Paper theme |
|---|---|
| ![Focus mode: everything but the current paragraph fades](docs/screenshots/focus-mode.png) | ![The Paper theme](docs/screenshots/paper-theme.png) |

## What makes it nice to write in

- **A real page.** Proportional text wrapped at word boundaries in a centred column; narrow,
  normal, wide or full width (Ctrl+Shift+W). Arrow keys, Home and End move by what you see.
- **Never lose a word.** Every open document, every unsaved change and every untitled draft is
  kept in your session (`~/.local/state/quil`) and comes back the next time Quil starts. Closing
  the window doesn't ask; your files on disk only change when you save.
- **Focus mode** (F11): the bars disappear and everything but the paragraph you're writing fades.
- **Typewriter scrolling** (Ctrl+Shift+T): the line you're typing stays at eye level.
- **Smart typography** (Ctrl+Shift+Q): “curly quotes”, ‘apostrophes’, -- becomes —, ... becomes ….
- **Five themes** (Ctrl+T): Night, Paper, Sepia, Dusk and high-contrast Ink.
- **A light Markdown look** for `.md` files (Ctrl+Shift+K for any file): headings, **bold**,
  *emphasis*, `code`, quotes, links, lists and rules are styled while staying plain text.
- **Outline** (Ctrl+B) of your headings, and Ctrl+J to jump to one.
- **Lists that continue** on Enter (`- `, `* `, `1. `, `- [ ] `); Enter on an empty item ends
  the list.
- **Word goal** with a progress bar, and live words, characters and reading time.
- **Find and replace** (Ctrl+F / Ctrl+H), match case, replace all as one undo step.
- **Line tools** from the command palette: sort (F9), sort ignoring case, reverse, remove
  duplicates, join (Ctrl+Shift+J), trim, UPPER, lower and Title Case; insert the date (F5).
- **Tabs**, undo/redo, the system clipboard, mouse selection (double-click a word, triple-click
  a paragraph, drag), Ctrl+wheel zoom, recent files (Ctrl+R) and a path browser for Open and
  Save as.

Everything is in the **command palette** (Ctrl+Shift+P or F1) with its shortcut.

## Shortcuts

| | |
|---|---|
| Ctrl+Shift+P / F1 | Command palette |
| Ctrl+N, Ctrl+O, Ctrl+R | New, open, open recent |
| Ctrl+S, Ctrl+Shift+S, Ctrl+Alt+S | Save, save as, save all |
| Ctrl+W, Ctrl+Tab, Ctrl+1…9 | Close, next document, pick a document |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Ctrl+F, Ctrl+H, F3 | Find, replace, find next |
| Ctrl+G, Ctrl+J, Ctrl+B | Go to line, jump to heading, outline |
| F11, Ctrl+Shift+T, Ctrl+Shift+Q | Focus mode, typewriter scrolling, smart typography |
| Ctrl+T, Ctrl+Shift+W, Ctrl+Shift+M | Theme, page width, typewriter (monospace) font |
| Ctrl+= / Ctrl+- / Ctrl+0 | Text size |
| Alt+Up / Alt+Down | Move a paragraph |
| F5, F9 | Insert date, sort lines |
| Ctrl+Q | Quit |

## Install

Quil needs Tulpa 3.7 or newer and the tulpa-ui and tulpa-ui-desktop packages (0.2 or newer):

```sh
tulpa pkg add tulpa-ui tulpa-ui-desktop     # from the registry, or copy them into tulpa_modules/
tulpa main.rav
```

From source, next to a tulpa-ui checkout:

```sh
mkdir -p tulpa_modules
cp -r ../tulpa-ui/ui tulpa_modules/tulpa-ui
cp -r ../tulpa-ui/desktop tulpa_modules/tulpa-ui-desktop
(cd ../tulpa-ui/desktop/host && cargo build --release)
TULPA_UI_HOST=../tulpa-ui/desktop/host/target/release/tulpa-ui-host tulpa main.rav
```

`dist/` has a launcher (`quil`, which runs `/usr/lib/quil/main.rav`) and a `quil.desktop` entry for
installing it as a system application. On Linux the window helper needs `libxkbcommon-x11-0`.

## Inside

| File | |
|---|---|
| `main.rav` | Opens the window |
| `src/app.rav` | Builds Quil and its tulpa-ui `App` from the command line (also for tests and tools) |
| `src/quil.rav` | Documents, wrapped layout, keys, mouse, overlays, modes, session, commands |
| `src/view.rav` | The window: tulpa-ui components and the page and outline Canvases |
| `src/wrap.rav` | Proportional soft wrapping, the Markdown look, word counts, outline |
| `src/themes.rav` | The five themes |
| `src/buffer.rav`, `src/field.rav` | Text buffer with undo, and one-line inputs (shared with Tulpa Edit) |
| `tools/snapshot.rav` | Renders Quil off-screen to a PNG, optionally after scripted keys |

Wrapping measures each character once through the backend and does the rest in Tulpa, so
typing, caret movement and clicks never wait on the window helper.

## Tests

```sh
tulpa test tests/*_test.rav      # wrapping, Markdown, buffer, and Quil driven through tulpa-ui's Recorder
```

## Capabilities

`fs` (your files and the session) and `proc` (home folder, working directory and the date for
F5). The window helper comes from tulpa-ui-desktop (`proc`, `native`).

## License

Apache-2.0.
