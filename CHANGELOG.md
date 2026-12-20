# Changelog

## 1.1.1 (2026-12-20)

- On a phone, the auto pyramid steps and the pyramid sequence each fit on one line.
- Start scrolls the page to the beat display, with the Stop button in view when the screen is tall enough.
- On a phone, the session header, the beat dots, and the bars row keep their height during a session, so the display no longer moves.
- The results tables fit a phone screen, so the page no longer scrolls sideways after an analysis.
- The bars row shows only the bars that fit, so the current bar is no longer cut off with triplets or sixteenths.

## 1.1.0 (2026-11-26)

- Start and Pause sit directly under the tempo.
- The tempo buttons move in steps of 1 and repeat while held, and a Tap button sets the tempo from your taps.
- The page fits a phone screen, with larger text and larger tempo buttons.
- The hosted site counts page visits with GoatCounter (no cookies, no personal data).

## 1.0.0 (2026-11-25)

- The app is split into `index.html`, `style.css`, and modules in `js/`, so it can be hosted as a regular site.
- `npm run build` also writes `dist/index.html`, a single file that opens by double-click.
- The version number is shown at the bottom of the page.
