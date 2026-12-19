# Packages

- `dl`: dlopen / LoadLibrary and symbol lookup (purego).
- `sdl`: minimal SDL2 binding: window, renderer, textures, events, clipboard.
- `ui`: seed widget code (draw helpers, buttons, checkbox, fields, text area, popups, scrollbar, tooltip); API not yet exported.

SDL2 is loaded at run time: `SDL2.dll` beside the exe on Windows, `libSDL2-2.0.so.0` on Linux.
