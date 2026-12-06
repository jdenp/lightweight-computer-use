# lightweight-computer-use

Annoyed at accessibility trees and giant JSON UI dumps? This is for you.
Simple and efficient vision-based computer use: an MCP server that navigates
with scaled screenshots and zooms.

Screenshot-only, Windows, vision by design: no UIA, no accessibility tree, no
DOM, no element labels, no OCR.

Replaces computer-use-mcp (hardcoded downscale, no config, huge images) and
Windows-MCP (UIA tree is empty for web-rendered apps, element labels invisible
in text output, multi-monitor coordinates ambiguous).

## Coordinate space

All coordinates are native virtual-desktop pixels. Displays are indexed left to
right, 0 = leftmost. Every screenshot response states the display geometry,
original capture size, returned image size, and scale factor, so the image's
coordinate math is in the response.

Known limitation: on some machines screen/region captures of a non-primary
display come back pure black even though content is visible there. Those
windows can still be found by title or hwnd and driven, and their pixels are
captured with the `window` parameter, which uses PrintWindow instead of the
screen DC.

## Install

```
python -m pip install -e .
```

Deps: fastmcp + Pillow, nothing else.

## Config (env vars)

| var                   | default | meaning                                          |
|-----------------------|---------|--------------------------------------------------|
| `LWCU_SCREENSHOT_SCALE` | 0.5   | scale 0.1-1.0, applied only if capture width > `LWCU_MAX_WIDTH` |
| `LWCU_MAX_WIDTH`      | 1600    | capture width (px) above which scaling kicks in  |
| `LWCU_JPEG_QUALITY`   | 80      | JPEG quality (images are JPEG; PNG via `fmt` arg) |

## Tools

- `screenshot` - `display` (zero-based index or list, default all), `window`
  (title substring or hwnd; client area via PrintWindow, works on occluded
  windows and on displays whose screen DC is black), `region` [x,y,w,h]
  (virtual-desktop px), `scale`, `fmt` (jpeg/png)
- `move` [x,y] - move cursor
- `click` [x,y] - `button` left/right/middle, `clicks` 1/2, optional `window`
  (title substring or hwnd): clicks only when that window is under the point
- `type` text, `window` - unicode, layout independent, into `window` (title
  substring or hwnd)
- `scroll` dx,dy - wheel units, 120 = one notch, dy>0 up, dx>0 right
- `hotkey` [keys], `window` - e.g. `["ctrl","shift","t"]` or `"ctrl+shift+t"`, into
  `window`
- `windows` - visible top-level windows (hwnd, class, rect, title), optional `title`
  substring filter. Menus and dialogs are separate windows that a parent's
  PrintWindow capture misses: find them here, then capture by hwnd

Move/click report the actual cursor position.

Input actions are spaced by a fixed 200 ms settle delay. Typed characters go
20 ms apart and the key events of a chord 50 ms apart; double-clicks stay tight.

`type` and `hotkey` bring their window to the front first and send nothing
when it can't get there, or when it runs as administrator (Windows drops input
to it, so the keys would land in whatever was in front). `click` with `window`
refuses the same way.

## Navigation learnings

`NAVIGATION.md` in the repo root is the index: it lists the available
workflows and says (in caps) that the model must read the workflow file before
running it. Each workflow lives in its own subdirectory under `navigation/`
with the step-by-step specifics (currently: plcnext-write-start). New notes
go in only on request. The `navigation/` files are gitignored, so local
additions stay local.

`MACHINE.md` in the repo root holds the machine-specific display layout and
quirks; it is gitignored and filled in per machine.

## MCP

`~/.pi/agent/mcp.json`:

```json
{
  "mcpServers": {
    "lightweight-computer-use": {
      "command": "python",
      "args": ["-m", "lightweight_computer_use", "serve"],
      "exposure": "direct"
    }
  }
}
```

`exposure: direct` declares the six tools to the model as first-class tools
(one call per step); without it pi routes MCP calls through codemode scripts.

Run it standalone: `python -m lightweight_computer_use serve`
