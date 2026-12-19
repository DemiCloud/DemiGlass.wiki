# Backend research

Requirements: Windows-native look, cross-platform, no cgo, **single static binary** (no companion DLLs/.so). Simple and fast first; fancy last.

Evidence is mostly self-reported READMEs and search summaries. Nothing here was built or run by us.

## Verdict

SDL (runtime-loaded via purego) meets "no cgo" but not "single binary": it needs `SDL2.dll`/`libSDL2.so` shipped alongside. Embedding the DLL and unpacking it at start-up is a workaround, not static linking.

DemiGlass lays out and rasterises text with Go fonts, but fills, clipping and glyph/image blits currently go through the SDL renderer (`RenderFillRect`, `RenderCopy`, `RenderSetClipRect`, textures; about 85 `sdl.*` symbols used by `ui`). A pure-Go backend therefore needs either a small software rasteriser (fill, clip, alpha blit into one RGBA buffer, then one present call) or a renderer interface. A software buffer is the simpler fit. The platform layer then only needs: a window, input events, blit a pixel buffer, clipboard, cursor, DPI. That is small enough to write directly per OS, with no third-party native library.

Proposed `backend` interface, one implementation per OS:

| OS | Implementation | External files |
|----|----------------|----------------|
| Windows | user32/gdi32 via `syscall`/`x/sys/windows` (system DLLs, always present) | none |
| Linux / Steam Deck | X11 wire protocol in pure Go (e.g. xgb); XWayland covers Wayland desktops | none |
| macOS | Cocoa via purego (system frameworks) | none; lowest priority |
| Any (optional) | keep SDL backend for odd platforms | SDL lib |

Open risks: native Wayland (no X11) needs its own backend; macOS via purego is the least proven; X11 clipboard and IME need care.

## Alternatives surveyed

| Project | cgo-free | Static binary | Look | Notes |
|---------|----------|---------------|------|-------|
| Fyne | no | n/a | Material-ish | rejected: cgo |
| Gio, Proton, nucular | mostly | yes | custom, not Win32 | Gio reports of darwin/arm64 failing without cgo |
| gogpu/ui | yes | likely | Material/Fluent/Cupertino | GPU stack, large; Fluent is closest to Windows |
| go-gui (go-gui-org) | yes | likely | self-drawn | new, README claims only |
| GOUI (golang-gui) | yes | Linux needs GTK/Pango/Cairo libs at run time | window-level native | new; native child controls not confirmed |
| Ebitengine (v2.10+) | yes on desktop | yes | none (we would draw) | game loop ticks constantly; heavy for idle GUI; usable as a pixel-blit backend |
| walk, wui, windigo | yes | yes | true Win32 | Windows only |
| andlabs/ui | no | no | native | cgo, unmaintained |
| Wails, glaze | glaze yes | needs OS web view | web | not Win32 look |
| Dear ImGui bindings | no (none found purego) | no | ImGui | rejected |

## Sources

- https://github.com/golang-gui/goui
- https://golang-gui.github.io/
- https://github.com/go-gui-org/go-gui
- https://go-gui.com/
- https://nsgo.dev/docs/comparison/
- https://dev.to/kolkov/go-gui-in-2026-gogpuui-v010-22-widgets-gpu-rendering-zero-cgo-1enf
- https://github.com/Gonutz/wui
- https://github.com/rodrigocfd/windigo
- https://github.com/lxn/walk/
- https://github.com/crgimenes/glaze/wiki
- https://github.com/ebitengine/purego
- https://ebitengine.org/en/documents/install.html
- https://github.com/go-gtk/gtk4
- https://awesome-go.com/gui/
