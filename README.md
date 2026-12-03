# Crosshair overlay

A small desktop crosshair overlay for Mykola Kostiuk's portfolio (master's student at DTEU, Faculty of Information Systems and Technologies). It draws a simple crosshair in a transparent, always-on-top, click-through window so the mouse still goes to whatever is underneath (a game in windowed or borderless mode, the desktop, a browser).

This is the first increment: a working visual overlay with a local JSON config and a global toggle hotkey. There are no accounts, no cloud, and no extra packages beyond Python and tkinter.

## What this is not

This is a **visual overlay only**. It is **not** a cheat, trainer, or aim assist.

- It does **not** inject into any game or attach to another process.
- It does **not** read game memory, hook input, or automate shots.
- It does **not** provide an aimbot, ESP, or any game-specific assistance.
- Exclusive fullscreen can cover the overlay; use windowed or borderless windowed mode if you want it visible on top.

## How it fits together

```mermaid
flowchart LR
    CLI["python -m crosshair"] --> Config["config.json"]
    Example["config.example.json"] -.->|"first run copy"| Config
    CLI --> Overlay["Transparent click-through window"]
    Overlay --> Draw["Cross / dot / circle"]
    CLI -->|"--preview"| PNG["preview.png"]
    Config --> Draw
    Hotkey["F8 / Ctrl+Shift+Q"] --> Overlay
```

- The live file is `config.json` (gitignored). The first time you run the app, it is copied from `config.example.json`.
- Pass `--config <file>` to use another JSON file (tests do this).
- `--preview` writes a PNG of the current style and exits. It does not open a window.

![Default cross style](preview.png)

## Setup

You need Python 3.11+ with tkinter (the official Windows installer includes it; 3.11 is already used on this machine).

```text
cd C:\Users\kosty\Documents\portfolio\crosshair-overlay
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

`requirements.txt` is empty on purpose: this increment uses only the standard library and tkinter. The venv step is optional.

On first run the app copies `config.example.json` to `config.json`. Edit `config.json` to change the look or the hotkeys.

## How to run

From this directory:

```text
python -m crosshair
python -m crosshair --preview
python -m crosshair --preview --output preview.png
python -m crosshair --config path\to\config.json
```

- `python -m crosshair` starts the overlay in the center of the chosen monitor.
- Leave the console open. Press **F8** to show or hide the overlay. Press **Ctrl+Shift+Q** (or Ctrl+C in the console) to exit.
- `python -m crosshair --preview` writes `preview.png` and exits without showing a window.

## Config keys

All keys are optional. Invalid values fall back to the default or are clamped to a safe range. The user file is not overwritten when a value is bad.

| Key | Default | Meaning |
| --- | --- | --- |
| `style` | `"cross"` | Shape: `cross`, `dot`, or `circle`. |
| `color` | `"#00FF88"` | CSS hex color (`#RGB` or `#RRGGBB`). |
| `size` | `16` | Arm length or radius, in pixels (2–128). |
| `thickness` | `2` | Line or stroke width, in pixels (1–32). |
| `gap` | `4` | Empty pixels from the center to each arm (`cross` only). |
| `opacity` | `0.95` | Window opacity (0.1–1.0). |
| `offset_x` | `0` | Horizontal shift from the monitor center, in pixels. |
| `offset_y` | `0` | Vertical shift from the monitor center, in pixels. |
| `monitor` | `0` | Display index. `0` is the primary monitor. |
| `toggle_hotkey` | `"F8"` | Global show/hide hotkey. |
| `quit_hotkey` | `"Ctrl+Shift+Q"` | Global quit hotkey. |

Hotkey strings use `+` between modifiers and the key, for example `F8`, `Ctrl+Shift+C`, or `Alt+F9`. Letters, digits, and F1–F24 are supported.

## Hotkeys

| Action | Default |
| --- | --- |
| Show / hide the overlay | `F8` |
| Quit the overlay | `Ctrl+Shift+Q` |
| Quit from the console | `Ctrl+C` |

Change the first two in `config.json`. If Windows refuses a hotkey (it is already registered by another app), the program prints a short warning and keeps running. You can still quit with Ctrl+C.

## Tests

Tests load config and describe or rasterize the crosshair in memory. They do not open a visible window and they do not leave a GUI process running.

```text
python -m unittest discover -s tests -v
```

## Project layout

```text
crosshair-overlay/
  crosshair/             Package (config, geometry, overlay, CLI)
  tests/                 Unit tests (no live window)
  config.example.json    Committed defaults
  config.json            Live settings, gitignored, copied on first run
  preview.png            Optional PNG from --preview
  requirements.txt       No third-party packages
  README.md              This file
```

## Security

- This tool does not read or write game folders, profiles, or process memory.
- Keep personal tweaks in the gitignored `config.json`. Only generic defaults belong in `config.example.json`.


## Fix (3 December 2026)

The first run drew a small dark square in the screen centre and hid the crosshair. The click-through helper set `WS_EX_LAYERED` on the inner Tk window (`winfo_id()`) without a colour key, which covered the real top-level window. Transparency and opacity are now applied only to the top-level HWND with `SetLayeredWindowAttributes` (colour key + alpha). Tk's `-transparentcolor` and `-alpha` are no longer combined.

## TODO (not in this increment)

- **Multiple presets** — switch between saved looks (color, size, style) with a hotkey or a small menu.
- **Per-game profiles** — remember a style and offset per game window title (still visual only, no injection).
