# Changes

## 2026-12-03

Fixed the live overlay rendering as a dark opaque square (~43×43 px) with no visible crosshair.

**Cause.** `_apply_click_through` added `WS_EX_LAYERED | WS_EX_TRANSPARENT` to both the inner Tk HWND (`winfo_id()`) and its parent. The parent already had a working colour key from Tk's `-transparentcolor`. The inner child became a layered window *without* `SetLayeredWindowAttributes`, so Windows composited it as a solid near-black box over the crosshair. Mixing Tk `-alpha` with `-transparentcolor` was also fragile (it can replace layered flags).

**Fix.** Identify the top-level HWND with `GetAncestor(..., GA_ROOT)`. Apply `WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_TOOLWINDOW` and `SetLayeredWindowAttributes` with `LWA_COLORKEY | LWA_ALPHA` only there. Do not layer the inner child. Do not use Tk's `-transparentcolor` / `-alpha`. The chroma-key colour is a vivid colour such as `#FF00FF`, never black.

No GitHub publish in this change.
