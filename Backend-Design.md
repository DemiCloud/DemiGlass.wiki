# Backend design

Status: approved 2026-12-18. SDL stays as the first backend and serves as a migration fallback until each native backend is proven on its platform. Windows and Linux are equal priority, and macOS comes later. Steps 1-4 are done (2026-12-18); native backends are opt-in until proven by use.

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
- SDL: optional fallback backend, behind a build tag.

## Order

1. Extract the interface; the SDL backend implements it (no behaviour change). Done.
2. Software rasteriser replaces `RenderFillRect`/`RenderCopy`/clip/textures. Done (`ui/painter_soft.go`).
3. Windows backend. Done (`ui/backend_win32.go`).
4. X11 backend. Done (`ui/backend_x11.go`, using the pure-Go `github.com/jezek/xgb`).
5. Make native the default per platform once proven; then SDL behind a tag.

## Selecting a backend (as built)

- Default build: SDL2 (loaded at run time). `DEMIGLASS_BACKEND=win32` or `x11` picks the native backend; `DEMIGLASS_SOFT=1` paints in software on SDL.
- `-tags nosdl`: SDL is not linked; the native backend is the only one. With `CGO_ENABLED=0` on Linux this is a fully static binary. Without the tag, purego links libc dynamically on Linux.
- The real code differs from the sketch above: `ui/backend.go` splits it into a `driver` (window, events) and a `painter` (draw calls); native drivers always use the software painter.

## Known gaps

- Win32: no key-ups on focus loss. Borderless shadow and rounded corners on Windows 11 not yet requested from DWM.
- X11: no input method (dead keys and compose give no text), no MIT-SHM, clipboard lost when the window closes, no live-resize frame, fixed double-click time.
- Both: no horizontal wheel, no cursor shapes, one window per app.
