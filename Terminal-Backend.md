# Terminal backend

The same widget tree runs in a terminal. It draws on a grid of cells (8x16 layout pixels each) with tcell; one-row controls, no rounded corners, truecolor.

## Build and run

Opt-in: build with `-tags tui` (adds tcell; default builds do not link it). Then set `DEMIGLASS_BACKEND=tui`, or run on Linux with neither `WAYLAND_DISPLAY` nor `DISPLAY` set. Without the tag the variable prints a one-line note and the platform backend is used.

    go build -tags tui ./examples/gallery && DEMIGLASS_BACKEND=tui ./gallery

## Glyphs

`DEMIGLASS_GLYPHS` picks the glyph set: unset is plain Unicode; `extended` adds rounded switches and progress bars and round knobs (needs a terminal font with those glyphs; one place to get them is Nerd Fonts); `ascii` forces ASCII stand-ins. ASCII is automatic on the Linux console, dumb terminals (`TERM=linux|dumb|vt100|vt102|vt220`) and non-UTF-8 character sets.

## Images

`Canvas.Image` reserves the cells under the picture and fills them with `▒`. Where the terminal answers Sixel in its device attributes, the picture is drawn over those cells (Plan 9 256-colour palette, dithered, transparent background) and redrawn only when the cells under it change; if anything is drawn over it, such as a popup, the placeholder shows instead. The probe runs once before the screen is taken (Sixel, Kitty graphics, cell pixel size) and is skipped under tmux or screen and off a TTY. `DEMIGLASS_TUI_SIXEL=0|1`, `_KITTY`, `_TRUECOLOR` override it, `DEMIGLASS_TUI_PROBE=0` skips it. Tinted masks (icons) draw nothing; Kitty and iTerm2 graphics are not used yet.

## Layout in cells

`Canvas.Cells()` tells a view it is on a grid. `Canvas.Cols(px, cols)` and `Canvas.Rows(px, rows)` give the pixel size in a window and a whole number of cells in a terminal, so one tree lays out in both.

## Input

- Keyboard protocols (kitty, modifyOtherKeys, win32 input) are enabled by tcell; modified keys arrive as key events with modifiers.
- Bracketed paste arrives as one `EventText`, so it never triggers shortcuts or Enter.
- F10, or `Config.MenuKey`, opens the menu bar's first menu (some terminals keep F10).
- Ctrl+Z suspends the program like a shell job and redraws on `fg`. In a focused text field or text area it stays undo. Unix only.
- `App.RunAttached(name, args...)` hands the terminal to a command (a `sudo` or `ssh` password prompt), waits, then repaints. Other backends return an error; use `RunInTerminal` there.
- Mouse and the clipboard (OSC 52) work where the terminal supports them. Ctrl+click toggles a table row; Alt+click extends the selection like Shift+click, which most terminals keep for their own text selection.

## Drag and drop

Drags inside the window use the mouse as in a window. A terminal has no drag from another application: a dropped file is pasted as its path. When a bracketed paste is made only of existing absolute paths (quoted, backslash-escaped, or `file://` links), a `DropZone` that takes files under the pointer receives it as a drop; otherwise, or with no such zone, it is `EventText` as before, so pasting a path into a text field still works.

## Exit

Run owns the alternate screen. Closing the window, SIGTERM and SIGHUP all restore the terminal.
- `Graph` draws for the grid: nodes are one-row blocks (glyph inside, badge above the right edge, label placed below, above or beside so it never overlaps a node or another label, shortened to fit), edges are line glyphs (`─ │ ╲ ╱`, dashed and heavy variants).
