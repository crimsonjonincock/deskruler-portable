# screen-edge-ruler

Overlay ruler for measuring anything on screen: drag two handles, read the distance in pixels, keep the guide until you close it.

## What it does

- Two draggable handles, live pixel readout, `Shift` snaps to 5 px.
- Horizontal, vertical and diagonal measurement in one mode.
- Guides persist across windows and stay click-through until you grab a handle.
- Hotkey `Ctrl+Alt+M` toggles measurement mode.

## Usage

1. Run `screen-edge-ruler.exe`.
2. `Ctrl+Alt+M`, drag a handle to each edge you need.
3. `Esc` closes the guide, `Ctrl+C` copies the current value.

## Notes

- .NET 8 x64, 760 KB single file.
- Per-monitor DPI aware; mixed-DPI setups keep separate guides per display.
- No admin rights required.

## License

MIT
