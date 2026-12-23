# Packages

- `ui`: seed widget code (draw helpers, buttons, checkbox, fields, text area, popups, scrollbar, tooltip); API not yet exported.
- `audio`: queued PCM output through the default device via oto v3 (pure Go). One shared context per process; the first `Open` fixes its rate and channel count, later rates are resampled, a different channel count errors. Queue limit defaults to 0.5 s; excess is dropped.
- `gamepad`: pure-Go controller input. `Open` returns a `Manager` with `Events`, `Pads`, `Button`, `Axis`, `SetDeadzone`, `Close`. Every pad is normalised to the SDL standard layout (14 buttons, 6 axes) via an embedded SDL_GameControllerDB-format mapping table keyed by GUID, with an evdev-code fallback for unknown pads. Linux: /dev/input evdev, hotplug polled every second. Windows: XInput (four slots, no Guide button, no DirectInput). No rumble.
