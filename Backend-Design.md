# Backend design

Status: SDL was dropped (2026-12-18): Windows (Win32) and Linux (X11) are native-only and build to a single static binary. macOS has no backend yet and is deferred; Run returns an error there.

Goal: single static binary, no cgo, no companion libraries. Replaces the runtime-loaded SDL path.

Not covered: accessibility (UIA / AT-SPI / NSAccessibility). Self-drawn widgets must publish their own tree, which is separate later work.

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
- Linux: X11 protocol over the socket in pure Go; `PutImage` (MIT-SHM optional); XWayland covers Wayland sessions.
- macOS: Cocoa via purego, last.
- SDL: removed. A future macOS backend would be Cocoa.

## Order

1. Extract the interface; the SDL backend implements it (no behaviour change). Done.
2. Software rasteriser replaces `RenderFillRect`/`RenderCopy`/clip/textures. Done (`ui/painter_soft.go`).
3. Windows backend. Done (`ui/backend_win32.go`).
4. X11 backend. Done (`ui/backend_x11.go`, using the pure-Go `github.com/jezek/xgb`).
5. Done: native is the only backend; SDL, `dl` and the `nosdl` tag are gone.

## Selecting a backend (as built)

- One backend per platform, chosen at build time: Win32 on Windows, X11 on Linux. No cgo, no tags, no environment switches.
- The real code differs from the sketch above: `ui/backend.go` splits it into a `driver` (window, events) and a `painter` (draw calls); native drivers always use the software painter.

## Known gaps

- Win32: no key-ups on focus loss. Borderless shadow and rounded corners on Windows 11 not yet requested from DWM.
- X11: no input method (dead keys and compose give no text), no MIT-SHM, clipboard lost when the window closes, no live-resize frame, fixed double-click time.
- Both: no horizontal wheel, no cursor shapes, one window per app.
