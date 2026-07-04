# FormulAlarm

A sleek black-themed alarm, timer and stopwatch app for Android, hardened for
Redmi (MIUI/HyperOS) reliability, with a powerful scheduling formula and
Gemini-powered voice control.

> This repository hosts **release downloads only**. The app checks here for
> updates and installs them itself.

## Install

1. Download the latest **`FormulAlarm.apk`** from
   [Releases](https://github.com/Megodking/formulalarm/releases/latest).
2. Open it on your phone and allow installation from your browser/file manager
   if prompted. (Google Play Protect may warn about an unknown developer —
   choose **Install anyway**.)
3. After the first install, the app updates itself: **Settings → App updates →
   Check for updates**, over any connection.

## The scheduling formula

```
N#+D > N#+D > … (DAY TIME)
```

- **N** – interval, with unit `s` `m` `h` `d` `w` (e.g. `3d` = every 3 days)
- **#** – how many times it repeats; leave it out to repeat until stopped
- **+D** – delay before this loop starts
- **>** – nest loops (each pass of a loop runs the loop after it)
- **(DAY TIME)** – anchor: a 24-hour time, a weekday, or both (e.g. `SUN 8:00`)

**Examples**

| Formula | Meaning |
|---|---|
| `12h` | Every 12 hours until stopped |
| `12h1` | Rings once, 12 hours from now |
| `3d5+7d(8:00)` | Every 3 days, 5 times, starting in 7 days, at 08:00 |
| `1w>1d5>3m10(SUN 8:00)` | Sunday–Thursday, 10 rings 3 minutes apart from 08:00 |
| `1w>1d5>3m10+30m(SUN 8:00)` | Same, but each day's rings start at 08:30 |

## Features

- Formula-driven alarms plus a simple point-and-click creation flow
- Standard alarms (one-time and by day of week), countdown timers, stopwatch
  with laps
- Snooze, and an **unsnoozable** mode for alarms that must wake you
- Voice control via on-device speech recognition + your own free Gemini API key
- MIUI/HyperOS reliability: exact alarms, boot rescheduling, battery-optimization
  and autostart guidance
- Self-update from this repository over any network connection
