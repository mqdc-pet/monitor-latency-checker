# Monitor Latency Checker

A single-file HTML tool for measuring display/monitor latency by filming multiple monitors side-by-side with a high-speed camera and comparing the on-screen timers frame by frame.

## Usage

Open `monitor-latency-checker.html` in any modern browser. To measure latency between two or more displays, open the same file on each monitor, point a camera (ideally 120 fps+ or with a fast shutter) at all screens, and read the millisecond difference between timers from the captured footage.

All settings persist in `localStorage`.

## Features

- **Multiple synchronized timers** (1–12) rendered in a row, grid, or centered layout
- **Three display modes**:
  - Elapsed ms — running counter from page load / reset
  - Wall clock — `HH:MM:SS.mmm` (useful when comparing across machines via NTP-synced clocks)
  - Frame counter — raw `requestAnimationFrame` count
- **Visual sync helpers**:
  - Sweep bar — a vertical line that traverses the screen once per second
  - Frame flicker — a square that alternates black/white every frame, useful for camera shutter sync
- **Customization**: font size, foreground/background/accent colors, invert mode, hide cursor
- **Fullscreen toggle**

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Reset timer |
| `F` | Toggle fullscreen |
| `H` | Hide/show control panel |
| `+` / `-` | Adjust font size |
| `[` / `]` | Adjust timer count |

## Notes

The timer is driven by `requestAnimationFrame`, so its update rate is bounded by the monitor's refresh rate and the browser's frame scheduling. The displayed value still uses `performance.now()` / `Date.now()` at frame time, so sub-frame precision is preserved for the *captured* value — but visible refresh granularity is one frame.
