# Daily Cash Calculator

Android app for tallying game-room machine meters at the end of each shift.
Records IN / OUT per machine, flags a FINISH lower than its START, and rolls
the shift totals up into weekly and monthly reports.

## Download

**[⬇ DailyCashCalculator-3.6.apk](https://github.com/daniel-yu-gold/calculator-app/raw/main/DailyCashCalculator-3.6.apk)**

Each release also keeps its own file name, so the link above always serves exactly this version (the unversioned `DailyCashCalculator.apk` can lag a few minutes behind while GitHub's cache refreshes).

| | |
|---|---|
| Version | 3.6 |
| Size | 45,562 bytes |
| MD5 | `473c2ed0465c2c58787f255bf19b5ba7` |
| Package | `com.happyfrog.dailycash` |
| Requires | Android 7.0 (API 24) or newer |

If a browser keeps handing you an older file, use this direct link — it is pinned to the exact commit and can never be stale:
https://raw.githubusercontent.com/daniel-yu-gold/calculator-app/main/DailyCashCalculator-3.6.apk

How to tell what is installed: tap the gear ⚙ in the app — the last line of Settings reads `v3.6 · built 12-16-2026`.

## Install

1. Open the link above on the tablet and download the file.
2. Tap the downloaded `DailyCashCalculator.apk`. Android will ask whether to
   allow installs from this source — turn the switch on.
3. Installing over an older version keeps the data already entered on the device.

## Notes

- Everything runs on the device. No account, no network needed to use it.
- START readings are carried over from the previous shift and cannot be edited.
- Weekly and monthly reports list every submission, so a shift that was closed
  twice is visible.
- The bottom of Settings shows the version and build date of the installed app.
