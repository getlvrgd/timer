# Timer

A single-file countdown timer, sized to sit in the corner of a screen. No build, no
dependencies — open `index.html`.

## Using it

- **Start** doubles as Pause/Resume. **Stop** halts and holds the time on screen.
  **Reset** returns to the full duration. `Space` / `S` / `R` do the same.
- **Custom time** accepts `45` (minutes), `1:30` (mm:ss), `1:30:00`, `1h30m`, or
  `@3:45pm` / `until 15:30` to count down to a wall-clock time (rolls to tomorrow if
  that time has already passed today).
- **Presets:** 15m, 30m, 45m, 1h, 2h.
- **Alarm:** ring turns red, digits blink, card pulses, and a triple blip repeats
  every 1.8s until dismissed.

The countdown is wall-clock based rather than tick-accumulated, so a throttled
background tab doesn't drift. Remaining time also shows in the tab title.

## Theme

Uses the same design tokens as the LVRGD hub and leverage dashboard. The toggle
cycles light → dark → system and is stamped on `<html>` as `data-theme`, so the
explicit choice beats the OS preference in both directions.

## Keep-awake

The bolt icon holds a [Screen Wake Lock](https://developer.mozilla.org/docs/Web/API/Screen_Wake_Lock_API)
so the device won't sleep while the tab is visible. It lights up blue while the lock
is actually held. Caveats:

- Needs iPadOS/iOS **16.4+**; the icon dims out where unsupported.
- **Low Power Mode blocks wake locks in Safari.**
- Secure context only — serve over `https://` or `localhost`. A plain `file://` or
  LAN `http://` origin won't be granted the lock.
- The OS revokes the lock whenever the tab is hidden, so it is re-acquired on every
  return to visibility rather than requested once.
