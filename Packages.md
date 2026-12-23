# Packages

- `ui`: seed widget code (draw helpers, buttons, checkbox, fields, text area, popups, scrollbar, tooltip); API not yet exported.
- `audio`: queued PCM output through the default device via oto v3 (pure Go). One shared context per process; the first `Open` fixes its rate and channel count, later rates are resampled, a different channel count errors. Queue limit defaults to 0.5 s; excess is dropped.
