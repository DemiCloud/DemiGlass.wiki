# DemiGlass design

Status: **unstable**. Nothing here is a compatibility promise before v1.0. Rename, move or delete freely.

## Goals

- One static Go binary per app. No cgo, no companion libraries; native Win32, Wayland and X11 backends (plus a Cocoa backend for macOS).
- Software-drawn widgets, Go fonts (`golang.org/x/image`), identical look on Windows, Linux and Steam Deck.
- Immediate-style drawing with retained app state: apps own their data, the toolkit draws and routes input.
- Shared by AproPoEs (first), net-scope (port of its Win32 GUI), doszer (last).

## Principles

Simplicity, usability and performance come first. Win32-like controls, cross-platform. Keep the API small and plain. Fancy is not banned, but it has the lowest priority when a trade-off forces a choice.

## Non-goals

- Native look and feel, accessibility toolkits, GPU rendering, web views.
- Backwards compatibility before v1.0.

## Packages

| Package | Role | State |
|---|---|---|
| `dl` | `dlopen`/`LoadLibrary` + symbol lookup | copied from doszer, works |
| `ui` | `App`, `View`, `Canvas`, `Theme`, layers, hit testing, widgets | first cut: exported App/Canvas/Theme/Field/TextArea; widgets are Canvas methods |

## What `ui` must provide

Existing (ported from doszer, in `ui/`): fill/round/outline, text and selectable text, button (normal/on/accent/ghost), checkbox, single-line field, text area, popup menus, scrollbar, tooltip, modal and popup layers, DPI scaling, focus handling.

Required by AproPoEs: pages/tabs, status bar, wrapped read-only result view, background-job-to-UI handoff (`Post(func())` wakes the loop), settings form (fields, checkboxes, dropdown, number input).

Required by net-scope's Win32 GUI (surveyed from `cmd/gui-win`, ~14k lines):

- **Table / list view** (`fw_listview.go`): columns with width, alignment and visibility; click-to-sort with indicator; multi-select and select all; copy rows as TSV, CSV or JSON; per-column header menu and "edit columns" dialog; column width and sort persistence; row context menu; zebra rows; hit test at cursor.
- **Snapshot dialog** (`fw_snapshot_dialog.go`): generic `Dialog[T]` with column spec, button spec, async row loading (`AddRow`, `LoadingDone`), refresh, loading hint, filter box. Covers most `dialog_*` windows (ARP cache, connections, DNS cache, routes, event log, interfaces).
- **Modal dialogs** (`fw_dialog.go`): centred on parent, button row (left group and right group), default button, separator, body text, checkboxes, dropdown button menus.
- **Info / stats panel** (`fw_statspanel.go`): header plus read-only list, resizable.
- **Forms** for port scan, probe, WOL, MAC lookup, hosts file editor: fields, checkboxes, number and address inputs, multi-line editor, progress and result lists.
- Main window: menu bar, toolbar, tree or list of hosts, split panes, status bar, tray icon (platform glue, outside the toolkit core).

Required by doszer (when migrated): its existing `internal/gui` is the superset; the toolkit absorbs the generic parts and doszer keeps menus, library and dashboard code.

Likely gaps in the current seed: tree, split pane, tabs, dropdown, scroll container with layout, menu bar, dialog framework, progress bar, charts (for dashboards), keyboard navigation, IME/text input.

## Public API (first cut, will change)

```go
app := ui.New(ui.Config{Title: "App", Size: ui.Size{W: 900, H: 680}}) // Config also has Theme *Theme
app.AddPage("Price", priceView)       // a tab; the toolbar shows the tabs, a status bar sits below
err := app.Run()                      // blocks; Post and Quit are safe from any goroutine

type View interface {
    Draw(c *ui.Canvas, r ui.Rect)     // draw and register widgets for this frame
    Event(e ui.Event) bool            // keys, text, wheel, mouse; true if handled (checked before the focused field)
}
```

- `App`: `New`, `AddPage`, `Run`, `Post(fn)` (runs `fn` on the UI goroutine, wakes the loop), `Quit`, `SetTheme`.
- `Canvas` (immediate-mode, valid inside `Draw`): `Fill`, `Round`, `Outline`, `Text`, `MonoText`, `TextWidth`, `LineHeight`, `Wrap`, `Ellipsize`, `Button`, `Checkbox`, `Scrollbar`, `Tooltip`, `OpenMenuItems`, `OpenPopup`, `Say`, `OnClick`, `Hovered`, `PushClip`, `PopClip`, `SelText`, `Px`, `Cols`, `Rows`, `Cells`, `RowHeight`, `Mouse`, `Theme`. `Cols(px, cols)` and `Rows(px, rows)` give a size in pixels in a window and in whole character cells in a terminal; `Cells()` says which.
- `Field` (single line: `Text`, `Placeholder`, `OnEnter`, `OnChange(text)`, `Nav`, `Set`) and `TextArea` (`NewTextArea`, `Set`, `Text`, `Insert`) hold their own state.
- `Theme` is a struct of `RGBA` colours plus `ControlH`; `DarkTheme()` is the default.
- `Rect`, `Size`, `RGBA`, `Event`, `EventKind`, `Key*` scancodes (the whole USB HID keyboard page: letters, digits, F1 to F24, keypad, modifiers; `ui/keys.go`), `App.SetCursorVisible`, `Button*` styles.

### Shell, loop, modals, menus (additive)

- `Config`: `Root` (one View owns the window; no pages, toolbar or status bar), `Borderless` (ignored on macOS, which keeps its native title bar and traffic lights; `App.Borderless()` says whether to draw your own), `HitTest(x, y int32) int` (device pixels; returns `HitNormal`, `HitDrag` or `HitResize*`), `Icon`, `MinSize`, `Hidden`, `OnShow` (once, after the first frame; `App.Focus` works there), `Maximized` and `Pos` (ignored if off every screen; restore a saved window; read back with `App.Size`, `App.Maximized`, `App.Position`; Wayland and terminals report no position), `SessionID` and `OnSession(id)` (Wayland: save the id `OnSession` gives and pass it back as `SessionID` so a compositor with xdg-session-management, as Mutter 51 and KWin 6.7 have, restores the window's place; others ignore both), `Scale`, `Log`, `Settings`, `MenuKey` (the key that opens the menu bar; default F10).
- `Config.State` (`*ui.WindowState`: `width`, `height`, `pos`, `maximized`, `session` as flat JSON): New applies it, then the toolkit keeps it current (size and position only while not maximized; updated on resize, on quit and before `OnClose`). The app owns the file and when to save; embed `ui.WindowState` in a prefs struct to keep flat keys.
- `App`: `Show`, `Raise`, `SetTitle`, `Maximized`, `Position`, `Maximize`, `Restore`, `Minimize`, `Hide`, `SetTray(*Tray) bool` (opt-in notification-area icon with tooltip, menu and click; Windows, macOS (NSStatusItem) and Linux through StatusNotifierItem when a watcher is running; false in the TUI: keep a normal window), `Notify(Notification) bool` (an OS notification outside the window: a toast on Windows, through the tray icon or a temporary one removed when the toast is clicked or gone; org.freedesktop.Notifications on Linux, sent from a background goroutine with a 3s limit; on macOS, in the TUI or on any failure it shows the text as a `Toast` itself and returns false), `WindowHandle`, `Scale`, `Invalidate`, `Every(d, fn) (stop)`, `Clipboard`, `SetClipboard`, `ClipboardImage() image.Image`, `SetClipboardImage(image.Image)` (an image as PNG: `image/png` on X11 and Wayland, "PNG" plus a DIB on Windows, `public.png` on macOS; nil in the TUI), `PushModal`, `PopModal`.
- `Config.OnCloseRequest func() bool` runs when the user closes the window (close button, Alt+F4, window manager); false keeps it open, and the app calls `App.Quit()` after its own confirmation (Quit does not ask again). Not asked for `Quit`, a lost display connection or terminal signals; not yet on macOS. `TextArea.Changed()` and `App.Focused()` (the focused `Field` or `TextArea`) are there for apps that guard unsaved text. Web links dragged from a browser arrive as `EventDropText` on X11, Wayland and Windows (also from `UniformResourceLocatorW` when no text format is offered).
- Events: `EventKeyUp`, `EventDropFile` (`Files` and the drop position `X`, `Y`) and `EventDropText` (`Text`), both only when no `DropZone` took them; `Event.Alt`, `Event.Repeat`; `Event.Caps`, `Event.Num`, `Event.Scroll` (lock state on key events: Scroll is Win32 only, macOS has no Num, a terminal reports none); Ctrl+Q goes to the view first and quits only if no handler takes it; while a Field or TextArea has focus a Table ignores keys; `KeyF10`, `KeyLAlt`, `KeyRAlt`.
- Modals: a stack; only the top one gets input, the ones below are drawn dimmed (`Theme.Backdrop`). Esc closes the top unless its `Event` handles it; focus returns on close; an optional `Closed()` method on the View is called. `Dialog{Title, Body, BodySize, Left, Right}` with `DialogButton{Label, Do, Default, Cancel, Keep}`: Enter presses the default button, Esc the cancel one. `Dialog.Center` centres the title, `Dialog.OnClose` runs once it has closed (any way), and a button closes the dialog before its `Do` runs (unless `Keep`), so a `Do` can open the next dialog. Ctrl+C in a dialog with nothing selected copies the whole dialog as text (title, body, and the buttons on one tab-separated line), like a Win32 message box; `Alert` and `Confirm` text is selectable. `App.ModalOpen()` says whether any modal is open. `Canvas.OnTop(fn)` draws and hit-tests `fn` above the modals and their dimming (a custom title bar's caption buttons). `Canvas.SelectableMono` is `SelectableText` in the monospaced face; `Canvas.SelectableLine(region, line, s)` adds an undrawn (off-screen) line to a region.
- Ready-made dialogs: `App.Alert(title, text)` (over 12 lines the text scrolls in a read-only, copyable view), `App.Confirm(title, text, okLabel, ok)` (`okLabel` "" is `Strings.OK`), `App.ConfirmDanger` (red confirm button, Cancel is the default so Enter cancels) and `App.About(AboutInfo{Name, Version, Description, URL})` and `App.BillOfMaterials([]Component{Name, Version, URL, Missing})` (names left, a link when there is a URL, versions right-aligned, scrolls with wheel and keys, Copy puts "name version" lines on the clipboard). Their button labels come from `Strings.OK`, `Cancel`, `Close`, `About`, `BillOfMaterials`.
- `QR{Text, Level, Module, Quiet}` (`ui/qr.go`): QR code via the pure-Go `skip2/go-qrcode` encoder (unmaintained since 2020 but small and cgo-free; swap for an own encoder if it ever matters). Always black modules on white with a 4-module quiet zone, so it scans in any theme. Window: `Module` logical px per module (4). Terminal: one module per column, two per row, drawn with `▀` (fg = upper module, bg = lower); size is whole cells. `Draw(c, r) bool` centres the code in `r` and draws nothing and returns false if it does not fit, because a clipped code cannot be scanned; the caller then shows the text. `Err()` is `ErrQRTooLong` and never contains the text; `String`/`GoString` hide it. The glyphs are drawn through the renderer directly so no accessible node per half block is made; the caller should show the text too.
- Menus: `MenuItem{Label, Shortcut, Separator, Disabled, Checked, CheckedFn, Radio, KeepOpen, Dot, Sub, Do}` (`Dot` is a status-light colour in the check column, and on a `Checked` item it colours the tick; also say it in the Label for those who cannot see colour; `CheckedFn` is asked on every draw, so bind it to your own state; `Radio` shows a dot instead of a tick; a chosen item closes the menu unless `KeepOpen`), `Canvas.OpenMenuItems`, `MenuBar{Menus}` (click, hover-switch, F10, Alt tap, arrow keys).
- Buttons: `ButtonDanger` is for destructive actions (delete, discard); `Theme.ButtonDanger` colours it. A button acts when the mouse is released over it (not on press), shows a darker pressed shade while held, and drops the press if the pointer leaves before release; Enter or Space on a focused button shows the pressed shade for 120 ms.
- `Canvas.Status(s)` sets the status bar text for one frame (page mode only); `Canvas.App()`; `App.Focus` takes a `*Field` or a `*TextArea`; both have `ReadOnly` and `Disabled`.

### Table

`Table{Columns, Len, Cell, Less, Key, OnChange, OnActivate, OnMenu, NoStripes, Placeholder}`, drawn with `t.Draw(c, rect)` and fed events with `t.Event(e)` from the owning View. The app owns the data: `Len` and `Cell(row, col)` are asked for what is on screen, so only visible rows cost anything (50,000 rows sort and filter in about a quarter of a second). `Column{Title, Width, Align, Hidden, NoSort}`; `Width` is in logical pixels.

Chip cells: `Chips(row, col) []string` (optional) draws a cell's labels as read-only chips in the `MultiCombo` style, without the close button; when they do not fit the last ones give way to a `+N` chip (the first always shows, cut with an ellipsis if need be), and `Column.Align` places the row of chips. `Cell` should still return the labels joined (for example with ", "): sorting, filtering, copying and the accessibility name use it. A cell for which `Chips` returns nothing draws its `Cell` text.

In-cell editing: `Editable(row, col) bool` says which cells the user may edit; F2, Enter or a double click on one lays a text field over the cell with its text all selected (other cells keep `OnActivate` and `OnActivateCell`). Enter, Tab (on to the next editable cell, Shift+Tab back) or a click elsewhere commit; Esc cancels. A commit calls `OnEdit(row, col, text)` only if the text changed, and the table keeps showing `Cell` until the app's data changes. With `Key` set the edit follows its row through `Refresh` and re-sorts, and is dropped if the row goes. `Table.Edit(row, col)` starts one from code and `Editing()` reports it. `Choices(row, col) (items, free)` swaps the text field for a drop-down on the cells it returns items for (an `Editable` cell still): the cell shows a text field with an arrow and its list open under it; typing narrows the list to the items containing the text (ignoring case), Enter takes the highlighted match (or the item the arrow keys are on), a pick commits through `OnEdit`, Esc or a click elsewhere cancels, and text that is not a whole item is dropped. With `free` the list opens from the arrow, F4 or Alt+Down, Enter commits the typed text unless the arrow keys are on an item, and typed text that matches an item (ignoring case) is reported with the item's own spelling. `DateFormat(row, col) string` (a Go time layout, "" for a plain cell) makes a date cell: the same text field with an arrow, F4 or Alt+Down opening a calendar (the one `DatePicker` uses, owned by a hidden `DatePicker` that does the parsing); typing moves the calendar to the day it reads, a pick or Enter commits, the commit is written back in the layout (so `2/3/2026` becomes `2026-03-02`), an empty text clears the cell and text that is no date is dropped. Esc closes the calendar first, then cancels the edit. Tab is caught in `App.cellEditKey` before focus traversal, and the editor is a `Field` drawn at row height (`drawFieldIn`) that is not a Tab stop.

- Sort: a header click cycles ascending, descending, neutral (data order, no arrow). Numbers compare as numbers, text without case, or set `Less`. Every sortable column reserves the arrow's room, so labels never move. `SortBy(col, desc)` (-1 for neutral), `SortState()`.
- Row predicate: `Table.Keep func(row int) bool` (data row index) is checked first and ANDed with the text filter, for queries the text filter cannot express (`open:22`, `vendor:Cisco`); call `Refresh` after what it tests changes.
- Filter: `SetFilter(s)` takes a small query, parsed by `ui.ParseFilter` (reusable: `Filter.Match(cells)`), case-insensitive over shown cells: `admin` contains; `res-*` starts with; `*-admin` ends with; space-separated terms must all match; `-access` excludes; `"two words"` is one phrase. A term with `*` matches the whole cell; no regex; a lone `-` or `*` is ignored. `Shown()` counts them; `ShownRows()` gives their data row indices in display order (a copy).
- Selection: click, Ctrl+click, Shift+click and drag, plus Up, Down, PageUp, PageDown, Home, End (Shift extends), Ctrl+A, Esc. `Selected()`, `Select(rows...)`, `SelectAll()`, `Cursor()`, `ScrollTo(row)`. Rows are data indexes. Set `Key(row)` to a stable identity and the selection and cursor follow their rows through `Refresh` when rows are added, removed or reordered.
- Columns: drag a header to reorder, drag its right edge (a hitbox about 8 px wide) to resize, double-click the edge to fit the widest cell, right-click a header to show or hide columns. The pointer becomes a left-right arrow over an edge. `Layout()` and `SetLayout(s)` save and restore order, widths, visibility and sort as one string, matching columns by `Title` so a layout saved by an older version still applies (new columns go last); `ColumnItems()` is the header menu's show/hide list for an app menu; `ColumnOrder`, `SetColumnOrder` do the order alone.
- Copy: Ctrl+C copies the selected rows (the cursor row if none), shown columns only. `Export(ExportTSV or ExportCSV, header)` returns every shown row as text, led by the column titles when `header` is true.
- `OnActivate(row)` is a double click or Enter; `OnActivateCell(row, col)` is the same with the column (an index into `Columns`; for Enter, the last one clicked), `OnMenu(row)` returns the context menu items (-1 for empty space).

### Cursor

`App.cursor` is reset to `CursorArrow` every frame; a widget asks for another shape while it draws (`CursorResizeH` so far) and the shell applies it through the driver's `setCursor` (Win32 `SetCursor` on `WM_SETCURSOR`; X11 glyphs from the `cursor` font). Add a constant and map it in both backends for a new shape.

### Tabs

`Tabs{Titles, Selected, OnChange}`: `Draw(c, r)` paints a 30px strip and returns the rest of `r` for the page, which the app draws itself. Click selects; Ctrl+Tab / Ctrl+Shift+Tab (or Ctrl+PgDn/PgUp) cycle from anywhere; Left/Right/Home/End work once a tab was clicked. Tabs that don't fit share the width and ellipsize their titles.

### Combo

`Combo{Items, Selected, Placeholder, Disabled, OnChange}`: `Draw(c, x, y, w)` paints a ControlH-tall box; a click, or Enter/Space/F4/Alt+Down once focused, opens the list (the existing popup). Up/Down/Home/End change the item without opening. `Selected` is -1 for no choice.

### StatusBar

`StatusBar{Sections []StatusSection}`; a section has `Text`, `Width` (0 shares the leftover), `Align`, `OnClick` (makes it a button), `Tip`, `Runs` (a `[]TextRun{Text, Strike}` that replaces `Text`, so part of a cell can be struck through; `Canvas.StrikeText` draws a struck string anywhere), `Live` (a screen reader speaks each change via `App.Announce`). The app reserves `Height(c)` at the bottom and calls `Draw(c, r)` there. A `Say` message replaces the first section until the next one. (`Canvas.Status` only feeds the old page-mode bar, not a Root app.)

Apps own their data; the toolkit draws and routes input. Not yet there: tree, split panes, number input, dropdown widget (use `OpenPopup`), per-metric theming beyond `ControlH`.

## Look and menu behaviour (reference: doszer)

doszer's GUI is the reference look: dark, flat, rounded cards, a status bar, and a dimmed backdrop behind modals. These menu behaviours were learned the hard way and must not regress. They are invisible until they break:

- The menu bar can sit in the title row, beside the min/max/close buttons, using `Config.Borderless` plus `HitTest`. This is optional; a normal title bar also works.
- While one menu is open, hovering another label on the bar switches to it, with no click needed.
- An open submenu keeps its parent menu open while the pointer is on the child.
- F10 or a tap of Alt opens the first menu. Left and Right move between menus.
- Mnemonics: `&` in a `Menu` or `MenuItem` label marks the hotkey (`&File`); `&&` is a literal `&`. Alt+letter opens the bar menu. In an open menu a bare letter picks the item: a lone match runs (or opens its submenu), several matches cycle, disabled items are skipped. The bar underlines hotkeys only while Alt is held or a menu is open; popups always do. Plain dropdown lists (`OpenPopup`) do not parse `&`.
- Submenu aim: moving toward an open submenu does not switch rows. The pointer's recent path (origin is the last rest) is extrapolated to the submenu's near edge; while it is heading there the row switch is held, until the pointer stops for 120 ms or 800 ms pass. A resting pointer resets the hold. Parent and submenu overlap by 2 px. Turn on `Config.Log` to see each decision.

## net-scope needs (from screenshots, 2026-12-18)

net-scope is table-heavy and light-themed. It need not look like native Win32 or Windows 9x/XP, only like a desktop application.

- Table: sort by clicking a header, drag headers to reorder columns, resize columns, live row filter from a search field, horizontal scroll, ellipsis on cut-off cells, striped rows.
- Tabs, dropdown (combo box), checkbox, disabled buttons, placeholder text in empty views.
- Status bar with several sections.
- Light theme.
- Tool windows (e.g. "ARP Cache") are separate top-level windows with their own minimise, maximise and close. Needs more than one OS window; in-window modals (e.g. "About") stay as they are.

## User settings and themes (planned, 2026-12-18)

Every DemiGlass app (doszer, net-scope, AproPoEs so far) takes the same GUI settings from a `[gui]` section of its own TOML config, so users learn them once. Nothing is released yet, so names may still change freely.

- Layers: DemiGlass defaults, then the app's defaults, then the user's `[gui]`. Missing keys keep their default. Unknown keys and bad values warn and fall back; they never stop the app.
- First keys: `theme` (`dark`, `light`, `system`; empty is `system`), colour overrides as hex (`[gui.colors]`), `scale`, `font`, `rounded`, `soft`.
- The app decides structure (its own title bar, layout); settings are only look and accessibility.
- Sharing a theme is copying and pasting a `[gui]` block (with its `[gui.colors]`) between configs. No theme files, no shared settings file for now, so DemiGlass reads no TOML: apps decode `[gui]` into `ui.Settings` (toml-tagged) with their own parser.
- Colour names become a public contract once people share themes: before that, move app-specific colours (doszer's DOS/Shell/OS) out of `Theme` and name the rest by purpose.
- Done: light theme, `ui.Settings` (`Resolve(base)` returns the theme and warnings; `ColorKeys`, `ParseColor`), and the system default: an app that sets nothing follows the OS (`App.FollowSystem`, `App.Following`, `App.Dark`); `SetTheme` or `Config.Theme` ends it. `HighContrastTheme` (`Theme.HighContrast`, `App.HighContrast`) is black and white with yellow and cyan accents; while following, Windows high-contrast mode and the portal's `contrast` setting switch to it live. On Linux the OS dark/light and contrast come from the XDG settings portal (`org.freedesktop.appearance`, via pure-Go godbus), read once and followed by `SettingChanged` signals; without a session bus or portal the OS says nothing and the app uses dark. On macOS the appearance is read once from `AppleInterfaceStyle` (`NSUserDefaults`, via purego) and followed live through `AppleInterfaceThemeChangedNotification` on `NSDistributedNotificationCenter`; contrast comes from `NSWorkspace.accessibilityDisplayShouldIncreaseContrast` ("Increase contrast") and follows `NSWorkspaceAccessibilityDisplayOptionsDidChangeNotification`. While following on Windows, text, and the row and control heights drawn from it, also scale by `TextScaleFactor` (`HKCU\Software\Microsoft\Accessibility`, 100 to 225); padding and chrome stay. Layout that places widgets by fixed pixel offsets should use `Canvas.RowHeight` instead.
- `Config.Settings` takes the decoded `[gui]` table directly: `theme` (empty or `system` follows the OS, with `[gui.colors]` applied to both dark and light), and `scale` (also scales the initial and minimum window size). Bad entries go to the log. `Config.Theme` and `Config.Scale` win when set.
- `Theme.OnAccent` colours text and glyphs on accent and danger fills (zero alpha is white); the window's close button hovers in `ButtonDanger`. `SynKeyword`, `SynType`, `SynString` and `SynNumber` colour code blocks; zero alpha derives each from the background's lightness. `Theme.ControlLine` outlines fields, boxes and lists (zero alpha is `Line`; the defaults reach about 3:1 against the surface, WCAG 1.4.11) and `Theme.Placeholder` colours hint text (zero alpha is `Muted`, above 4.5:1). `Tabs.Mark` (off by default) adds a 2px accent line along the selected tab's top. A combo's arrow has its own hover shade, and clicking an editable combo's text only focuses it.
- Colour keys: background, bar, menu_bar, popup, surface, surface_hover, highlight, field, button, button_on, button_accent, button_danger, accent, selection, text, muted, faint, line, error, disabled, shadow, backdrop, on_accent, stripe, control_line, placeholder, syn_keyword, syn_type, syn_string, syn_number, scroll_track, scroll_thumb.
- `rounded = false` squares every corner. `font` and `font_bold` are paths to TTF/OTF files (bold falls back to `font`; a bad path logs a warning and keeps the built-in). Not yet read: `backend`. `soft` was removed: the painter is always software. No backwards compatibility until 1.0.

## Extraction plan

1. Settle AproPoEs' GUI under real use (the gate: "stable").
2. Export `App`, `View`, theme and the existing widgets here; AproPoEs imports them (about an hour).
3. Add table, dialog framework, tabs, dropdown, menu bar driven by net-scope's needs; port net-scope's Win32 GUI.
4. Migrate doszer last.

Step 2 is done here as a first cut (`ui/` exports App, View, Canvas, Theme, Field, TextArea); AproPoEs still uses its own copy.

## Keyboard focus

Tab / Shift+Tab walk the stops registered each frame (buttons, checkboxes, fields; only the topmost layer registers), wrapping. Enter or Space presses a focused button or checkbox; Esc drops the focus; a click clears it. A focused button or checkbox gets a 2px Accent ring. Combo, Tabs and Table are stops too (a stop with no action leaves Enter and the arrow keys to the widget).

## Versioning

`v0.x` tags only. Apps pin an exact commit or tag and update deliberately.

## Radio, Slider, Progress, List

Same pattern as Combo: Draw from the View, Event from its Event, one Tab stop each (Progress has none). Radio is one stop for the whole group (arrows move). Slider drags and takes Left/Right/PgUp/PgDn/Home/End. List scrolls, has a scrollbar, Enter or double-click calls OnActivate. The gallery demo shows them on the Tabs page, Settings tab.

## Spin, Splitter, Tree, Switch

Spin is a stepped number box (arrows, wheel, keys). Splitter lays out two panes and returns both rects; Pos survives window resizes. Tree draws TreeNode hierarchies with disclosure glyphs and keyboard navigation. `Tree.OnMenu(n)` returns context-menu items (n is nil on empty space; a right-click selects the node first). `TreeNode.Lazy` marks a node whose children load on first open: `Tree.OnExpand(n)` fires once, and may fill `n.Children` now or later. Switch is a toggle. All are Tab stops. CursorResizeV exists for horizontal dividers. Shell demo: Tabs page, third tab.

## Card, StatTile, TitleBar

`Card{Icon, Title}` is a titled panel on `Theme.Surface`: `Draw(c, r)` returns the inner rect and `Height(c, contentH)` gives the height that fits content of that height. `StatTile{Icon, Label, Value, Delta, OnClick}` is a one-figure tile (`Height(c)`, `Draw(c, r)`); with `OnClick` it hovers and acts as a button. Icons are short strings drawn as text (a symbol, emoji or Nerd Font glyph), or an `Image image.Image` with an alpha channel drawn a text line high as a mask tinted by the theme (Card muted, StatTile accent); the toolkit ships no icon set. A terminal shows the string. `Canvas.Image(img, x, y, size, tint)` is the public primitive (zero tint draws the image as is; keep passing the same image value, it is uploaded once). Both render in a terminal with square corners.

`TitleBar{Icon image.Image, Tip string, Menu *MenuBar}` draws icon, menus and the caption buttons on one row of a borderless window. Set `Config.HitTest` to `bar.HitTest`: empty space drags, menus and buttons do not, and the toolkit adds the resize edges. Route events to `Menu.Event` yourself. `MenuBar.EndX()` is where the last label ends. In a terminal it is just the menu row.

## GroupBox, ScrollView, Toast, DatePicker

GroupBox is a titled frame; Draw returns the inner rect. ScrollView clips and scrolls content: Draw returns the content rect, End draws the scroll bar; pass child widgets mouse events only where Visible is true. App.Toast shows a transient message for 3s, up to 3 stacked. DatePicker shows a date and opens a popup calendar (arrows, PgUp/PgDn change month, Delete clears). Shell demo: Tabs page, Overview tab.

## Separator, Link, Expander, ContextMenu, typed Spin

Separator is a 1px rule. Link is accent text, underlined on hover (CursorHand), a Tab stop. Expander is a disclosure header (reuses the Tree triangle); the caller draws the body only when Open. Canvas.ContextMenu(r, items) opens the normal popup menu on a right click inside r; call it before drawing the content in r. Spin accepts typed numbers: click the text or type digits, Enter commits (clamped), Esc cancels. Shell demo: Tabs page, Overview tab.

## Graph

`ui.Graph` (`ui/graph.go`) is an interactive node-link diagram, built for a network map. Nodes are `GraphNode{ID, Label, Color, Icon, Glyph, Size, Dashed, Badge, Pinned, X, Y, Data}`: colour fills the disc, `Icon` (an `image.Image`) or `Glyph` (text) sits in it, `Dashed` draws a dashed outline (say for a guessed device class) and `Badge` is a small corner dot (say up or down). Edges are undirected `GraphEdge{From, To, Color, Width, Dashed}` by node ID; an edge whose node is missing is kept and drawn once the node exists.

`SetNode`, `SetEdge`, `RemoveNode`, `RemoveEdge` are O(1) map work (`RemoveNode` reindexes) and the layout reacts incrementally, so call them per scan result. An updated node keeps its place and pin. `Layout` is `GraphForce` (grid-bucketed repulsion, spring edges, cooling until it settles, one round a frame above 800 nodes) or `GraphRadial` (BFS rings from `Root`, sectors sized by subtree, nodes ease to their targets, unreachable ones on an outer ring). Dragging a node pins it and calls `OnMove` on release; `SetPos` and `Unpin` do the same from code.

The view fits all nodes until the user pans or zooms; `Fit` or `0` fits again. The wheel zooms about the pointer, dragging the background pans. Click selects (`OnChange`), double click or Enter calls `OnActivate`, right click or Menu calls `OnContext(id, x, y)` (id empty on the background), arrows select the nearest node that way. Labels hide below zoom 0.5 unless selected or hovered; the tooltip is the label or `OnHover(id)`. Lines are runs of `Fill` rects since the canvas has no line primitive. There is no pinch event, so zoom is wheel and `+`/`-`. For a11y there is one Graph node plus a list item per visible node (up to 200). The gallery shows it on the Map tab.

## Timeline

`ui.Timeline` (`ui/timeline.go`) draws events as markers on lanes over a shared time axis. Input is a plain slice: `SetEvents([]TimelineEvent)` or `Append(...)`, each event a `Time`, a `Lane` name, a `Label` and a `Detail`. Lanes show in order of first appearance, or as listed in `Lanes` (events of other lanes are hidden), so the app filters by passing a different slice or list. `LaneColor` overrides the derived lane colours.

Markers closer than 12 logical pixels merge into one with a count (`MarkerSize`, in dp, sets the dot diameter; the merge distance and lane height then follow it); clicking it zooms to its events. The wheel zooms about the pointer, Shift+wheel and dragging pan, `0` or `FitAll` fits. Until the user zooms or pans the view keeps fitting the events, also as they are appended; afterwards appends leave it alone, except with `Follow`, which scrolls to the newest event while it was in view. Selection is by click or Left/Right/Home/End and calls `OnChange(i)` with the index into the slice; `Select(i)` sets it and calls `OnChange` if the selection changed. Hovering shows the event in a tooltip. For a11y there is one Timeline node plus a list item per visible marker (up to 200), with the detail as description and Invoke to select or zoom. Ticks come from a table of steps from 1 ms to a week and are labelled in local time. The gallery shows it on the last Tabs page.

## State binding

Callback rule: `OnChange` runs when a value changes, whether the user or a `Select`/`Set` call changed it, and not when `Select`/`Set` is given the current value. The text setters (`Field.Set`, `TextArea.Set`, `Combo.SetText`) are the exception and stay silent because binding uses them.

Binding is optional: a widget keeps its own `Text`, `On`, `Value` or `Selected`, and `Set` and `OnChange` keep working. `Model[T]` (`ui/model.go`) is `Get`, `Set` and `Subscribe`; `Value[T]` is the standard one, made with `NewValue(app, v)`. `Set` is safe from any goroutine: it stores the value at once and posts one notification to the UI goroutine, however many `Set` calls come before the next frame. `Bind(model)` on a Field, Switch, Slider, Spin, Radio, List, VirtualList, Tabs, Expander, DatePicker, MultiCombo (a `Model[[]string]`) or Combo shows the model's value, wraps `OnChange` so the user's edits are written back (an `OnChange` set earlier still runs), and subscribes so model changes reach the widget. `Combo.Bind` takes the chosen index; `Combo.BindText` takes the box text instead (an item, or the free text of a ComboEdit box). Set `Items`, `Min` and `Max` before `Bind`, since the first value is clamped to them.

`ListModel[K, T]` (`ui/listmodel.go`) is `Len`, `Key(i)`, `At(i)` and `Subscribe`. Changes are `Inserted`, `Removed`, `Updated` or `Reset`, each naming a row by key and never by index, and they arrive in one batch per frame. `Rows` is the standard one: `Upsert`, `Remove`, `Reset`, safe from any goroutine; views read a copy taken when the batch is delivered, so a frame never sees a half-changed list. `BindList` and `BindTable` keep the chosen rows chosen by key while others come and go (a removed row leaves nothing chosen). There is no batch API; coalescing does that job. `TreeModel[K, T]` (`ui/treemodel.go`) is the same for a tree: `Len(parent)`, `Key(parent, i)`, `At(key)` and `Subscribe`, with a nil parent meaning the top level. `Nodes` is the standard one, with `Upsert(parent, row)`, `Remove(key)` (a node and everything under it), `Reset(roots, children)` and `Lookup`, all safe from any goroutine. `BindTree(tree, model, text)` rebuilds the tree on every change and keeps the open nodes and the chosen node by key.

## Identity and focus

`Canvas.ID(id)` optionally names the next widget drawn. It lands in `Node.ID`, which `Sim.FindID` searches and the UIA provider reports as AutomationId (otherwise a position-based `dgN`). Nothing requires it. `Canvas.Label(name)` likewise sets the accessible name of the next widget, so repeated buttons (a "Delete" on every row) read as "Delete Alice" and "Delete Bob". Focus never dangles: if the focused Field or TextArea is not drawn in a frame, it is dropped at the end of that frame. A modal saves the page's text focus and keyboard-focused control and gives both back when it closes.

## Threading

One UI goroutine owns every widget and the `App`: events, callbacks, `Draw` and `View` run on it. Other goroutines may call only `Post`, `Every`, `Invalidate`, `Quit`, `Show`, `Raise` and `Model` setters; everything else, including `Toast`, `Focus`, `Notify`, `SetTitle` and `SetTheme`, goes through `Post(func(){...})`. `DEMIGLASS_CHECK_THREAD=1` (always on in `Sim`) makes those UI-only methods panic when called from another goroutine, naming the method (`ui/threadcheck.go`). The check is a sample, not a proof: widget methods have no `App` to ask.

## App internals

`App` is being split by responsibility into unexported types it embeds, so call sites stay short. `focusState` (`ui/focus.go`) owns text focus, the Tab and Enter/Space/Esc key handling (`key`, `tabMove`, tested without an App), the keyboard-focused control, Tab stops and the per-frame check that drops focus from a field that left the tree; modals save and restore it as a unit. `selectState` (`ui/selectable.go`) owns mouse text selection, its hit test, start, drag and copied text (`selAt`, `selStart`, `selDrag`, `selected_`, with the mouse and column measuring passed in, tested without an App), and the selectable lines drawn this frame; `a11yState` (`ui/a11y_state.go`) owns the accessibility tree and decides what it holds (`note`, `begin`, `end`, `snapshot`, `announce`), with the focus state passed in. `pointerState` (`ui/pointer.go`) holds the mouse position and the frame's hit regions, `inputMethod` (`ui/ime.go`, the `ime` field) the composition and caret place, holding no `*App` and driven through `setPreedit`, `at` and `sync`, `noticeState` (`ui/toast.go`) the status, message and toasts, and `overlayState` (`ui/modal.go`) holds the open popup, the modal stack and the context-menu hook. `themeState` (`ui/theme.go`) holds the theme and OS following, and `windowState` (`ui/winstate.go`) the loop flags. `windowManager` (`ui/winmgr.go`, the `win` field, the first split by behaviour) owns the driver, size, scale, cursor and the window commands (show, raise, title, maximize, tray); it holds no `*App` and reports a new scale through a callback, so `ui/winmgr_test.go` tests it with a fake driver. `postQueue` (`ui/post.go`) holds the functions other goroutines posted, and `frameState` (`ui/app.go`) the page, layer and clip stack of the frame being drawn. `renderer` (`ui/render.go`, the `rd` field) owns the painter, fonts, cell or square mode, cached faces and textures, the frame counter and the text Sim records, with the primitives in `ui/draw.go` (fill, round, outline, text, image, wrapping); it holds no `*App`, knows nothing of focus, hit regions or the accessibility tree (`App.text` adds the a11y note), and `ui/render_test.go` tests it with a fake painter. `App.fill`, `round`, `textWidth` and the like are one-line forwards. `ui/boundary_test.go` fails if `winmgr.go`, `render.go`, `draw.go`, `a11y_state.go`, `ime.go`, `focus.go`, `selstate.go`, `post.go` or `cell_text.go` mention `App`; the App side (forwards and methods needing both) lives in `ui/app_glue.go`. What stays on `App` is config, fonts, pages and tooltips. The target shape is App for lifecycle and coordination with input, rendering, accessibility and window management behind it; none of it is public API.

## Native file dialogs

`App.OpenFile` and `App.SaveFile` (`FileDialog`, `FileFilter`) run the OS dialog off the UI thread and call back on it. Windows uses `GetOpenFileName`/`GetSaveFileName`. Linux asks the XDG desktop portal's `FileChooser` over D-Bus first (`ui/shell_portal_linux.go`; works on Wayland and X11, and in a sandbox), then falls back to zenity or kdialog; a portal that is missing or cannot show the dialog falls through, a cancel does not. The portal call passes no parent window yet, so the dialog is not attached to the app's window. On macOS `NSOpenPanel`/`NSSavePanel` (purego, `ui/shell_darwin.go`) run modally on the UI thread, since AppKit wants the main thread; the panels take one extension list, so the filters are merged. `Open` uses `open` and `RunInTerminal` drives Terminal through `osascript`.

## Window position restore

A saved window position is used only if it is reachable: its title bar must land on a monitor (`reachable` in `ui/backend.go`, tested in `reachable_test.go`). On Win32 the monitors come from `EnumDisplayMonitors` (`screenRects`), not the virtual screen's bounding box, so the empty corner of an L-shaped layout counts as off screen; with no monitor reported it falls back to the bounding box.

## Text editing core

`ui/textedit.go` holds the helpers Field and TextArea share. The caret is a byte offset, but it only ever rests on a grapheme-cluster boundary (`nextStop`, `prevStop`, via `rivo/uniseg`), so Backspace removes a whole emoji with its skin tone or a letter with its accent. `prevWord` and `nextWord` classify runes as space, word or punctuation and drive Ctrl+Left, Ctrl+Right, Ctrl+Backspace and Ctrl+Delete. `cleanPaste` and `cleanLine` normalise CRLF and CR to LF and drop control characters and invalid UTF-8; a Field also drops newlines and tabs, a TextArea turns tabs into four spaces. Undo goes through an `editor` interface (`ui/undo.go`), so both widgets use the same `edit`, `typed` and `undoRedo`.

`Field.Password` draws one bullet per grapheme and measures caret, selection and hit-testing on the bullets. Copy and cut do nothing (and are greyed in the edit menu), word keys jump to the ends, a double click selects everything, and the accessibility value is the bullets. Bidirectional text is deferred.

## Undo, SelectableText, edit menu

Field and TextArea keep an undo and redo history (`ui/undo.go`, 200 steps). Ctrl+Z undoes; Ctrl+Y or Ctrl+Shift+Z redoes. A run of typing, or of deleting, with the caret where the last edit left it is one step; a space starts a new typing step, and paste, cut or an edit that replaces a selection is its own step. If the app assigns `Text` itself, the history no longer matches and is dropped.

`Canvas.SelectableText(region, line, s, x, y, size, bold, col)` (`ui/selectable.go`) draws like Text and lets the user drag, double-click a word, triple-click a line, and copy with Ctrl+C or a right-click menu. Lines that belong together share a region name and are numbered from 0 top to bottom; a drag runs across lines of one region and the copy joins them with newlines. Draw every line of a region each frame, even when scrolled out of view, or it copies as empty. Regions are forgotten at the end of each frame. A negative line draws plain Text.

A right click in a Field or TextArea opens the standard edit menu (`ui/editmenu.go`): Undo, Redo, Cut, Copy, Paste, Delete, Select All, each with its shortcut shown. Items grey out when they cannot apply (nothing selected, empty history, empty clipboard, no text). The caret moves to the pointer unless the click is inside the selection. A ReadOnly field or area still selects and copies; the editing items are greyed.

## DatePicker: Format, mask, calendar

`DatePicker.Format` is a Go time layout (default `2006-01-02`, ISO 8601). In a numeric layout (only `2006`, `06`, `01`, `1`, `02`, `2` and punctuation separators; `ui/datemask.go`) the text is a mask. A faint ghost template (`YYYY-MM-DD`) shows behind it and each typed digit replaces its template character in place, so the text is drawn in the monospace font to keep the columns aligned. Separators are not typed: they are added when a field fills, and a typed `/`, `.` or `-` ends the current field, zero-padding a lone digit when the layout is padded. Backspace removes the last digit; other characters and extra digits are ignored. A finished month or day out of range shows red. Layouts with month or day names are edited as plain text and read with Format.

An open calendar follows the typing: as each field is finished (typing `2002` moves it to that year, then the month once the day field starts) the calendar jumps to it, clamped to MinDate/MaxDate and the month's length; a fully parsed date selects its day. The calendar also drills down: click the "Month Year" title for the year's months, click the year there for a page of 20 years; pick the year, then the month, then the day. Esc goes back one level.

## Spin scrubbing

Pressing on a Spin's text and dragging sideways scrubs the value like an invisible slider (`ui/spin.go`): one Step per 6 logical pixels, ten times faster with Shift. The drag starts after a 3px move and carries on if the pointer leaves the box; a press that does not move starts typed editing as before. CursorResizeH shows while hovering the text.

## Focus ring only for the keyboard

The 2px accent focus ring on Radio, Switch and Slider is drawn only when the control got focus by Tab (`kbOn`); a click clears the keyboard focus and so the ring. Radio's circle outline is neutral (Line, Muted on hover) and only the selected dot is Accent; the ring goes round the chosen item, or the first when none is chosen.

## Editable Combo, Label, Tooltip, triple-click

- `Combo.Mode = ComboEdit` (or `ComboFilter` for items only): type into the box; the list filters as you type. The text is edited like a `Field`: caret (also when empty), selection (drag, double-click word, triple-click all), Ctrl+A/C/X/V/Z/Y. A click on the text places the caret; only the arrow opens the list. A focused box shows its text selected, so typing replaces it. Enter commits the chosen item or the typed text (`OnChange(-1)` for free text); Esc reverts.
- `Combo.Filter`: the same filtering with no free text. Enter takes the highlighted match (the first, or the one the arrow keys are on); Esc, or leaving with text that is not a whole item, puts the chosen item back. With both set, free text is allowed.
- Drop-down lists (`Combo`, `Canvas.OpenPopup`, Table choice editors) show at most 10 rows and scroll (wheel, arrow keys keep the item in view, scroll bar). They open under the control, or above it when that has more room, and never cover it. The scroll bar cannot be dragged yet.
- A click that hits no `Field` ends text focus on the page and inside modals (only an open popup keeps it, so edit-menu clicks work).
- `Combo` and `App.Focus`: a `*Combo` is `Focusable`, so a dialog can put its first focus on one.
- `Label{Text, Bold, Muted, Wrap}.Draw(c, x, y, w)` returns its height.
- `Canvas.Tooltip(r, text)`: shown after 500ms of rest over r; move, click or key dismisses it.
- Field and TextArea: triple-click selects the whole text (Field) or line (TextArea). Dragging a selection past the top or bottom of a TextArea scrolls it.

## Layout: widgets report, containers negotiate

Widgets only report what they need: `Measure(c *Canvas) (w, h Span)` (`ui/measure.go`). A `Span` is `{Min, Pref, Max}` in pixels; `Max == 0` means no limit. A widget knows nothing about its parent. One solver in `ui/layout.go` shares the space, so every container reads the numbers the same way.

- Tracks: `Fixed(n)` never shrinks; `Flex(w)` takes leftover space by weight; `Pref(n)` takes its size but shrinks when space is short; `Content(span)` is `Pref` with a measured span. `.Min(n)` and `.Max(n)` clamp any track.
- Order: Fixed tracks first, then Pref and Content tracks at their preferred size, then Flex tracks at their minimum. If the total is too big, Pref and Content tracks shrink toward their Min in proportion. Otherwise the leftover goes to Flex tracks by weight, up to their Max, with cumulative rounding so sizes add up.
- Containers: `Down`, `Across`, `Grid`, and `Stack` (`Put`, `Skip`).
- Sizes come from `Metrics`, not literals: `ButtonMinW`, `FieldMinW`, `FieldPad`, `DropW`, `SpinW`, `GlyphW`, `RadioSize` (`TestNoNewPxLiterals` keeps new `px(n)` literals out). A button never gets narrower than `ButtonMinW`; a field can shrink to `FieldMinW`; a wrapped `Label` shrinks to its longest word and grows taller (`HeightAt`).
- Dialogs and popups never exceed the window. A dialog's button row that is too wide gives each button an equal share and ellipsizes the labels; titles and popup item labels are ellipsized (a popup item's `&` mnemonic marker is stripped first, so it never counts toward the width, and an underline that falls in the cut is dropped: `fitMnemonic`).
- Acceptance test: the gallery's date picker stays fully visible at 225% text size with no per-app geometry (`examples/gallery/textscale_test.go`, using `Sim.SetTextScale`).

## Panel

`Panel{Title, Body, Size, Pos, Resizable, OnClose}` is a movable window inside the app window; `Open(app)`, `Close()`, `Raise()`. It has a title bar to drag it by and a close button, and with `Resizable` its edges resize it. Unlike a `Dialog` it does not block: the page and other panels keep working, a click raises a panel, and the active one (last clicked) gets key and text events first. Panels draw above the page and below modals; the page under a panel gets no hover (`App.cover`). A panel is clamped so its title bar stays on screen; in the terminal it snaps to cells. `Pos` zero cascades from the centre; `Size` zero is 360 x 240. Separate OS windows are `App.NewWindow`.

## Drag and drop

One API for drags inside the window and files from the file manager.

- `Canvas.DragSource(r, fn)`: a press in `r` that moves a few pixels asks `fn` for a `DragData{Files, Text, Value, Label, Image}`. `Value` is for drags inside the window only; `Image` is a 48 px picture drawn beside the pointer in place of the label; a drag that leaves the window shows it as the system drag icon (X11, Wayland, Win32). When the pointer leaves the window with `Files` or `Text` set, the drag goes to the OS (X11 XDND source, Wayland `wl_data_source` + `start_drag`, Win32 `DoDragDrop` with `CF_HDROP` / `CF_UNICODETEXT`), copy only; the in-window drag ends there. The terminal backend has no drag-out.
- `Canvas.DropTarget(r, kinds, hint, drop)` and `DropTargetIf` (adds an accept test, used for drags inside the window): `kinds` is a mask of `DropFiles`, `DropText`, `DropValue`. `DropOver(r)` and `Dragging()` let a view draw its own feedback.
- Feedback is drawn by the toolkit: every target that takes the drag gets a faint accent wash, the one under the pointer a stronger one, an outline and its `hint`; a label chip follows the pointer for drags inside the window. Esc cancels.
- Drags from outside hover as `DropFiles` or `DropText` (the names and text are unknown until the drop; a file list wins when a source offers both). The topmost target under the pointer decides; targets under a modal are ignored. A drop no target takes arrives as `EventDropFile` (`Files`) or `EventDropText` (`Text`).
- Backends: X11 (XDND), Wayland and Win32 (an OLE `IDropTarget`; `WM_DROPFILES` stays as a fallback) report hover, the drop position, and files or text dropped from other applications. `dnd.go` is `App`-free (the boundary test checks it).

## VirtualList and faster sorted Table
`VirtualList` (`ui/virtuallist.go`) is a scrolling list whose rows the app draws itself through `Row(c, i, r)`; only the visible rows are asked for, so a million rows cost the same as twenty. `Len` gives the count, `RowH` or `FixedH` the logical height per row (0 means `Metrics.ControlH`). Scrolling is row-aligned. The widget draws selection, hover and the keyboard focus ring; the app draws the content. `Key` names a row so `Refresh` keeps the choice on its row when the data changes. Each visible row is a `RoleListItem` node for screen readers (`Name`, default "Row N").

`Table.Refresh` with the default comparison parses and lower-cases each cell once before sorting (about 29 ms to 4 ms at 10,000 rows), then sorts stably.

## Drop zones
`Canvas.DropZone(DropZone{Rect, Kinds, Hint, Style, Accept, Reject, Effect, Paint, Drop})` makes a rectangle a place a drag can end, for a text field or a card, say. `Canvas.DropWindow(DropZone{...})` makes the whole window one, for an application that takes files anywhere (a build tool that starts a job per ISO, a launcher that runs a dropped game). Call either each frame, like `DragSource`. Of overlapping zones the one registered last wins, so register a window zone first and smaller ones after; a dialog above still takes its own drops.

`Style` picks the overlay shown while a drag the zone takes is over the window: `DropAuto` draws a panel when the zone is big enough and a plain highlight otherwise, `DropHighlight` always the highlight, `DropPanel` the panel (the default for `DropWindow`). The panel is a translucent wash, a dashed border inset from the edge (`Metrics.DropDash`), a download icon and the hint beneath, brighter under the pointer (`ui/dnd_zone.go`). 

`Accept func(DragData) bool` lets the consumer say which drags a zone takes, for one that wants `.dosz` files and not the rest. It sees the dragged `Value` for drags inside the window and, for drags from other applications, the file list where the backend can read it while hovering (Win32); elsewhere the files are only known at the drop, so the zone is assumed to take the drag until then and a refused drop does nothing.

What a refused drag does is also the consumer's choice. With `Reject` set (the text to show), the zone stays under the pointer, dims, shows that text, the source gets a no-drop cursor and the drop is ignored. With `Reject` empty the drag passes through to zones beneath it and then to the page's `EventDropFile` or `EventDropText`, as if the zone were not there. The look is the application's too: `Paint func(*Canvas, DropPaint)` replaces the toolkit's overlay for that zone, for a zone that takes the drag and (if `Reject` is set) for one that refuses it. `DropPaint` carries the `Rect`, the `Text` (the hint, or the reject text), `Over` (the pointer is on it), `Refused` and `Effect`, so an application can draw a red cross and a message of its own, or nothing. `Effect` (`DropCopy`, the default, or `DropMove`) sets the cursor the source shows over a zone that takes the drag (`DROPEFFECT`, XDND action, `wl_data_offer` action).

## CodeBlock
`NewCodeBlock(text, lang)` and `b.Draw(c, rect)` show source text read-only in the monospaced face with line numbers, selection, copy and a scrollbar (it is a `TextArea` underneath). Long lines scroll sideways: Shift+wheel, or a bar along the bottom edge that appears when the longest line is wider than the box. Its size is the consumer's: give it any rect, for instance one pane of a `Splitter`, as the gallery does. Line numbers are on by default; set `NoLineNumbers` on the block (it is a `TextArea` field) to hide them. `Set` and `SetLang` colour the text again; `LangForFile(name)` maps an extension to a language.

Colouring is a `Highlighter`, `func(lines []string) [][]Token`, one token slice per line (`Token{From, To, Kind}` in runes; kinds are plain, keyword, type, string, number, comment, key; colours follow the theme's light or dark background, and high contrast uses its accent colours). It sees all the lines at once so it can follow a block comment over several. Languages are looked up by name in a registry:
- `RegisterLanguage(name, highlighter, ".ext"...)` adds a language or replaces a built-in one, for every block and `LangForFile`.
- `CodeBlock.SetHighlighter(h)` colours one block its own way.
- `Grammar{Words, LineComments, BlockOpen/BlockClose, Quotes, RawQuote, Keyed, Sections, WordChars}` is a declarative highlighter for the common shapes (`Grammar.Highlight` is a `Highlighter`), so a new C-like or config language is one struct literal. `Words` and `MergeWords` build its word sets.

Built in (`ui/codeblock.go`): go, json, toml (also ini, cfg, conf) and yaml. Anything else draws plain, which is also what a highlighter gets that returns the wrong number of lines.

## Localization

`Config.Strings` (`ui.Strings`) translates the text the toolkit shows itself: the edit menu (Undo to Select All, Copy all), file dialog titles, and `Calendar` (month and weekday names, long and short, plus the `time.Format` layouts for the header and the spoken day name; the layout words January, Jan and Monday take their names from the table). Empty fields stay English; `EnglishStrings()` is the base to copy. The table is process-wide, set once by `New`. The gallery shows it with `-lang fr` (examples/gallery/french.go). Right-to-left text (bidi) is deferred.

## Frame, capture, fullscreen (v0.10.0)

`Frame` owns an RGBA buffer and one painter image; `Update` converts into the buffer under a mutex and `Canvas.Frame` uploads only when it changed, so a stream allocates nothing per frame. `FrameOpts.Prescale` keeps a second, whole-number-enlarged copy (factor up to 8, rebuilt only when the picture or factor changes) and draws that smoothly. `WorkArea` is the monitor's work rectangle on Win32 and `_NET_WORKAREA` on X11 (root geometry as fallback); `CanCapture` is true where the backend implements `captureMouse`. Window extras (`setFullscreen`, `fullscreen`, `center`, `setIcon`) are an optional driver interface, so the terminal backend no-ops. Wayland has no way to place a window or set an icon, so `Center` and `SetIcon` do nothing there; fullscreen uses `xdg_toplevel.set_fullscreen`. `CaptureMouse` warps the pointer back to the window centre after each move and reports the offset as `DX, DY` (Win32 `ClipCursor` plus `ShowCursor`; X11 `GrabPointer` with a blank cursor). Wayland binds `zwp_pointer_constraints_v1` and `zwp_relative_pointer_manager_v1`: `CaptureMouse` locks the pointer (persistent, so it relocks on refocus), hides it with a null cursor and turns the unaccelerated relative motion into `DX, DY`; `CanCapture` is false where either global is missing. macOS would use `CGAssociateMouseAndMouseCursorPosition`; not done. Super is not an `Event` modifier: its scancodes (227, 231) already arrive as key events. `EventFocusLost` comes from `WM_KILLFOCUS`, X11 `FocusOut` and Wayland keyboard leave, and clears the held-modifier state.

## MultiCombo, Chip, Groups

- `MultiCombo{Items, Placeholder, Disabled, Groups, ChipWidth, OnChange}`: `Draw(c, x, y, w)` returns the box height. Chosen items are chips with their own ×; typing filters the list of the rest; the list stays open while items are added; a × button clears all. The chips are strings: `Values`, `SetValues` (silent), `Has`, `Add`, `Remove`, `Clear`; `OnChange(values)`. With `AllowCustom` text that is no item can be a chip too. Enter adds the highlighted item, else the first match; Backspace on empty text removes the last chip; Esc closes. A `*MultiCombo` is `Focusable`.
  Custom chips: `AllowCustom` lets typed text that is no item become a chip (an `Add "text"` row ends the list; Enter commits the text, an item it matches whole wins; pending text also becomes a chip when focus leaves, by an outside click or Tab, and Esc discards it); `CustomSep` (e.g. `" ,"`) lists runes that commit the text before them. A custom chip is a negative index in `Chosen`/`OnChange`; read and set chips as strings with `Values`, `SetValues` (silent), `AddValue` and `OnValues`.
- `Canvas.Chip(x, y, maxW, label, ChipStyle)`, `ChipSize`, `ChipClose` and `Chips` draw generic tags: read-only or closable, with an optional `MaxWidth` (logical pixels) that truncates every chip to a shared width.
- `Combo.Groups` and `MultiCombo.Groups`: `Groups[i]` heads a group starting at item i, as a non-selectable muted row; `""` is just a divider. A divider separates groups; a heading shows only while a group has a visible item.

Committing text that is no date (or a day outside MinDate and MaxDate) no longer reverts it: the text stays, drawn red, `Value` keeps its old day, `OnInvalid(text)` fires, and `Invalid()` / `InvalidText()` report it. Editing again starts from that text; Esc, a valid date, `Set` or clearing the text ends it. Table has no date cell editor yet (follow-up).
