# Roadmap

Where DemiGlass stands against what a long-term dependency needs. Pre-1.0: order and scope can change.

| Area | Today | Next |
|---|---|---|
| Rendering | Immediate-mode canvas, software painter. Redraws only when dirty (input, timer, `Post`), but repaints the whole window. | Present only the damaged rectangle (Wayland, X11, Win32); skip clean widgets. |
| Layout | Widgets take explicit `Rect`s. `Across`, `Down`, `Grid`, `Inset` split a rect into tracks (`Fixed`, `Flex`). | Min/max sizes and content-sized tracks; migrate the gallery example. |
| Threading | One UI goroutine; other goroutines use `Post` and `Every`. | Document the rule; detect off-thread calls in tests. |
| Accessibility | Windows: MSAA provider (buttons, checkboxes, fields, text; focus events, live announcements for toasts via `App.Announce`, text regions, expander and splitter nodes, tooltips as descriptions, `Canvas.Context` to name the row a control belongs to, opt-in live status bar sections); NVDA announces focus changes. UI Automation provider is opt-in (`DEMIGLASS_A11Y=uia`); focus events from it do not reach NVDA yet. Narrator untested. macOS: NSAccessibility elements per node, written blind and awaiting a VoiceOver tester. Linux: AT-SPI provider (tree, states, extents, click, text, focus and announcements) on X11 and Wayland, tested on the bus but not yet with Orca. | Test with Narrator and JAWS; more widgets (tabs, lists, tables, menus); a VoiceOver pass on macOS. |
| Input methods | macOS: NSTextInputClient (dead keys, marked text, candidate window at the caret), not yet tested on a Mac. Windows: inline preedit in fields, text areas and editable combos; candidate list at the caret; IME off outside text widgets. Wayland: zwp_text_input_v3 (preedit, commit, caret rectangle; tested against a fake compositor only). Clipboard chords Ctrl+Insert, Shift+Insert, Shift+Delete; PRIMARY selection (select to copy, middle-click to paste) on X11 and Wayland. | X11 XIM; primary on Windows/macOS/TUI; testing macOS NSTextInputClient (written, untested by a Mac user); reconversion. |
| Drag and drop | `DragSource` / `DropTarget` for drags inside the window and files from the file manager, with a drop-zone overlay; hover and drop of files and text from other applications on X11, Wayland and Win32. | Drag images; dragging out of the window to other applications. |
| Testing | `Sim` for widgets; backend tests against a fake Wayland compositor; real-window tests opt in (`DEMIGLASS_TEST_WINDOWS=1`). | CI on Linux (Xvfb) and Windows; screenshot checks; macOS runner with its backend. |
| Developer experience | Small apps are quick; the gallery example is the reference. | Let Doszer and AproPoEs drive the list; document each widget. |
| Wayland | Server-side frame, resize band, clipboard (text), file drop, fractional scale, dead keys. | Client-drawn frame for GNOME, horizontal wheel, fullscreen, non-text clipboard. |
| macOS | Cocoa backend (purego): native title bar and traffic lights, Retina scale, mouse and keyboard; run by testers on Apple Silicon and Intel; `scripts/macos-app.sh` builds the `.app` zips. | native menu bar, resize cursors, a transparent title bar variant. |
