# Backend design

Status: Windows (Win32) and Linux (Wayland and X11) are implemented and build to a single static binary. macOS has a Cocoa backend, tested by hand on Apple Silicon and Intel Macs (see ui/COCOA_DESIGN.md).

Goal: single static binary, no cgo, no companion libraries.

Accessibility: widgets record a semantic tree each frame (`ui/A11Y_DESIGN.md`); the Win32 backend serves it through MSAA (NVDA works; UI Automation is opt-in with `DEMIGLASS_A11Y=uia`). AT-SPI and NSAccessibility are not done.

## Shape

`ui` draws into one RGBA buffer (software: fill, clip, alpha blit, Go-font glyphs). A backend owns the window and presents that buffer.

```go
type Backend interface {
    Open(Config) error
    Size() (w, h, scale int)
    Present(buf []byte, w, h int)   // whole frame or dirty rect
    Wait(timeout time.Duration) []Event
    Wake()                          // for App.Post
    SetTitle(string)
    SetCursor(Cursor)
    Clipboard() string
    SetClipboard(string)
    Close()
}
```

Borderless/title-bar hit-test, min size, maximise/restore, icon, file drop and DPI are optional methods on the same interface.

## Per OS

- Windows: user32/gdi32 via `syscall`; `StretchDIBits` to present; `WM_NCHITTEST` for the title bar.
- Linux X11: X11 protocol over the socket in pure Go; `PutImage` (MIT-SHM optional). The scale is `Xft.dpi` over 96, re-read live when the root window's `RESOURCE_MANAGER` changes.
- Linux Wayland: hand-written pure-Go client (wl_shm buffers, xdg-shell, wl_seat, wl_data_device, xdg-decoration, cursor-shape with a bitmap fallback). Chosen when `WAYLAND_DISPLAY` is set and the socket opens, else X11; `DEMIGLASS_BACKEND=wayland|x11` forces one. Borderless windows and compositors with no frame (GNOME, WSLg) get a 4px client-side resize band, and a framed window on a compositor without xdg-decoration gets a toolkit-drawn title bar (title, minimize, maximize, close; drag moves, double click maximizes) in `ui/csd.go`; the window grows by the bar's height. Fractional scale (wp_fractional_scale + wp_viewporter), file drop, dead keys and the Compose key (the same composer as X11) work, and keymap keysyms for any script (Cyrillic, Greek, Arabic, Hebrew, Thai, kana and so on) type text. Fullscreen works. Not yet: input method, horizontal wheel, non-text clipboard.
- Tests that open real windows run only with `DEMIGLASS_TEST_WINDOWS=1`.
- macOS: Cocoa via purego.

## Order

1. Extract the backend interface. Done.
2. Software rasteriser (fill, clip, blit, textures). Done (`ui/painter_soft.go`).
3. Windows backend. Done (`ui/backend_win32.go`).
4. X11 backend. Done (`ui/backend_x11.go`, using the pure-Go `github.com/jezek/xgb`).
5. Native backends are the only backends. Done.
6. Wayland backend beside X11, selected at start. Done (`ui/backend_wayland.go`).

## Selecting a backend (as built)

- Windows has one backend (Win32). Linux has two, both always built in; the choice is made at start: Wayland if `WAYLAND_DISPLAY` is set and its socket opens, else X11, or forced with `DEMIGLASS_BACKEND=wayland|x11`. No cgo. The terminal backend is opt-in: build with `-tags tui` (it adds tcell); default builds leave it out.
- The real code differs from the sketch above: `ui/backend.go` splits it into a `driver` (window, events) and a `painter` (draw calls); native drivers always use the software painter.

## Known gaps

- Win32 input method: `backend_win32_ime.go` hides the IME composition window, sends the pending text as `EventPreedit` and the committed text as `EventText`, and keeps the candidate list at the caret (`driver.setIME`). Fields, text areas and editable combos draw the preedit underlined at the caret; the IME is off while no text widget has focus. Not yet tested with a real IME on every layout; no reconversion.
- Win32: no key-ups on focus loss. Borderless shadow and rounded corners on Windows 11 not yet requested from DWM.
- X11 input method: `backend_x11_xim.go` (protocol core, tested with a fake server), `backend_x11_ximconn.go` (X transport: `@server=NAME` selection from `XMODIFIERS`, `_XIM_XCONNECT`, property transport for long messages) and `backend_x11_ctext.go` (COMPOUND_TEXT decoding). It prefers on-the-spot preedit (callbacks), then over-the-spot, then no preedit; keys go to the server through FORWARD_EVENT and unused ones come back to the dead-key/Compose path. Not supported: dynamic event flow (trigger keys). New, untested against a real XIM server.
- X11: dead keys and Compose (sequences from `~/.XCompose` or the locale's system Compose file, else a small built-in Latin table), no MIT-SHM, clipboard lost when the window closes, no live-resize frame, fixed double-click time.
- All: no horizontal wheel on X11 and Wayland, no child window position or owner (extra windows come from `App.NewWindow`: one thread and backend each, one UI lock).
