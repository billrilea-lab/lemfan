# LemFan 0.4.0 — Release Notes

**Build 202611071733.** The first public package.

## What's in the package

| File | What it is |
|---|---|
| **LemFan.app** | The app itself — menu-bar app, fan helper, and watchdog |
| **Install or Update LemFan.command** | Installs LemFan, or updates an existing install to this version |
| **Uninstall LemFan.command** | Removes LemFan |
| **READ ME.txt** | The short version of install and first steps |
| **VERSION.txt** | The version and build, in plain text |

## What's in 0.4.0 — the proven feature list

Verified live on a production Mac Studio (Apple M3 Ultra) on December 15, 2026:

- **Live temperature monitoring** — 29 named sensors (CPU cores, GPU, SSD, power), 634 temperature keys and 77 additional hardware sensors read underneath; peaks tracked.
- **Automatic fan curve control** — the curve runs the machine on its own, adjusting smoothly (max 300 RPM per step). Live curve on our Studio: 104 °F → 20% · 140 °F → 55% · 176 °F → 90% · 194 °F → 100%.
- **Manual fan control** — order a fan to a speed over the app or the API; it goes there and holds (demonstrated: 50% → 2,311 RPM, held, then control handed back and verified).
- **Preset modes** — Quiet, Balanced, Curve, Manual, Max, Auto (Apple).
- **Heat Witness** — learns each hour's normal heat and power for your machine, then flags unexplained heat and names the busiest program responsible. Fired for real on December 15, 2026 (447 log entries and counting).
- **The Dead-Man's Switch** — a watchdog checks the fan controller every 15 seconds; if it stops answering, the fans fall back to Apple's automatic control. Its log shows real saves on **December 4 and December 10, 2026**.
- **Starts by itself** — helper and watchdog are system daemons that start at boot; the app launches at login. Proven on the December 7, 2026 boot.
- **REST API v1** (local network, port 8765, token-protected — no token, no answer): status, fans, sensors, health, cluster routes, plus fan-speed and back-to-auto commands.
- **Phone web app** — served by LemFan on your local network; pair once with a 64-character code; installable to a phone home screen.
- **Fleet (cluster) view** — every LemFan Mac on one screen: name, model, CPU temp, both fans, power draw, mode, witness state.
- **Temperature alert rule** — in the app and armed on our machine: CPU at or above 203 °F → alert, 10-minute cooldown, plus a notify-on-thermal-pressure switch.
- **Command-line tool** (`lemfan-cli`) — status, fans, sensors run and verified.

In the app but **not yet proven live** (graded honestly): Meeting Mode (quiet fans while the mic is on), text (iMessage) alerts, Health Passport PDF export, CSV logging, monitoring on fanless Macs, and Intel Macs. They are in the build; they have not been run end-to-end, and we don't claim them as proven.

## Known defects — stated plainly

1. **The ~30-second fan dip after a speed order.** About 30 seconds after a fan speed is ordered from outside (the API demonstration), both fans briefly drop to their 1,000 RPM minimum before the curve re-takes them. The ordered speed *is* reached and held first, and the fans return to the curve on their own — it is not unsafe, but it is a visible bump you can hear. It is fix ticket #1.
2. **The command-line sensor table prints GPU temperatures as negative numbers** (for example −8.8 °C) while the app's own data feed shows the same sensors at a normal 28–36 °C. The data is right; the plain-text table prints it wrong. Fix ticket #2.

## Signing status

This build is **not yet code-signed or notarized by Apple** — signing is in progress. macOS will warn on first open; right-click the app → **Open**, or allow it under **System Settings → Privacy & Security**. See the Honest notes section of the README.

## System needs

- Apple Silicon Mac (fan control tested on Apple Silicon only).
