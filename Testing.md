# Testing and automation

`ui.Sim` runs an App with no window: a software-painted frame, a fake mouse and keyboard, and a record of every string drawn. Tests (and AI or other automation) drive the UI by what it shows, not by pixels.

```go
s := ui.NewSim(ui.Config{Root: myView}, 640, 400)
s.ClickText("File")      // click the centre of that text
s.Hover("Theme")         // open a submenu
s.ClickText("Light")
s.Has("Saved")           // is it on screen?
s.Dump()                 // "File"@12,6, "Theme"@40,60, ...
s.PNG("frame.png")       // look at a frame
s.Move(x, y); s.Key(sc, "ctrl"); s.Type("text")
```

- `Find`/`Has`/`ClickText`/`Hover` match the topmost text equal to the argument, else containing it. A missing text returns an error that lists what is on screen.
- The accessibility tree is there too: `s.Nodes()`, `s.FindNode(ui.RoleButton, "Save")`, `s.Invoke(ui.RoleCheckBox, "Dark")` (what a screen reader's activate does) and `s.Tree()` (one line per node). Find controls by role and name rather than by position.
- Window-level calls, for a program that must not take the user's focus: `s.Resize(w, h)` (runs `OnResize`), `s.Image()` (the last frame as an `image.Image`; `s.PNG(path)` writes it), `s.Close()` (as the close button: `Config.State` is brought up to date, then `OnClose` runs, once) and `s.Closed()`. `Sim` is exported, so another module's tests can use it; no display is needed.
- Drag from another application: `s.DragOver(x, y, data)`, `s.DragLeave()`, `s.Drop(x, y, data)` and `s.DropOnText(text, data)` (the middle of the topmost matching text), with `ui.DragData` holding `Files` or `Text`. `s.RequestClose() bool` is the close button asking: false if `Config.OnCloseRequest` refused.
- Popups from code: `App.PopupOpen()`, `App.ClosePopup()` and `App.OpenSubmenu(i)` (drawn on the next frame), for screenshots of submenus.
- `Sim.App()` is the real App, for anything else (for example `Sim.App().cursor`, the pointer shape the page asked for).
- Table tests live in `ui/table_test.go`: sorting, filtering, keys, layout, the resize hitbox and cursor, and 50,000 rows against a time limit.
- Frames run synchronously on the caller's goroutine; `Post` calls run on each frame.
- Time-based behaviour (the submenu aim, which needs the pointer to rest 120 ms) sees real time, so a test that wants a rest sets `popup.moved` back or sleeps.

## Diagnostics

`Config.Log` (an `io.Writer`) or `$DEMIGLASS_LOG=file` turns on one timestamped line per decision (`App.logf`). The shell example has `-log file`. A Windows exe started from WSL takes a Windows path.
