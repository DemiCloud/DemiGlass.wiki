# Backend design

Status: approved 2026-12-18. SDL stays as the first backend and serves as a migration fallback until each native backend is proven on its platform. Windows and Linux are equal priority, and macOS comes later. Step 1 is in progress.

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

1. Extract the interface; the SDL backend implements it (no behaviour change).
2. Software rasteriser replaces `RenderFillRect`/`RenderCopy`/clip/textures.
3. Windows backend.
4. X11 backend.
