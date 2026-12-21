# LemFan

![LemFan — fan control and thermal watchdog for Apple Silicon Macs](lemfan-github-banner.png)

**Fan control and a thermal watchdog for Apple Silicon Macs.**

LemFan watches your Mac's heat, runs its fans on a curve you control, and — this is the part nobody else sells — it learns what "normal" looks like on *your* machine and raises the alarm when something is cooking it for no reason, naming the program doing it.

Built and run daily by LemDev. LemFan has guarded a working Mac Studio (Apple M3 Ultra, 96 GB) running heavy AI workloads since December 7, 2026. Everything claimed on this page was verified live on that machine on December 15, 2026.

---

## What LemFan does

- **Live temperature monitoring** — 29 named sensors shown (CPU cores, GPU, SSD, power), with 634 temperature keys and 77 additional hardware sensors read underneath.
- **Automatic fan curve control** — the fans follow a temperature curve and adjust smoothly, all day, on their own. The curve running on our Studio today: 104 °F → 20% · 140 °F → 55% · 176 °F → 90% · 194 °F → 100%.
- **Manual control when you want it** — set a fan to a speed and it goes there and holds. Preset modes in the app: Quiet, Balanced, Curve, Manual, Max, and Auto (Apple).
- **Control it from your phone** — LemFan serves a phone-friendly web app on your local network. Pair a phone once with a code, then check temps and fans and change speeds from the couch.
- **A real control API** — a token-protected REST API (v1) on the local network: status, fans, sensors, health, and the fleet view, plus fan-speed commands. Scripts and other tools can drive it.
- **Fleet (cluster) view** — every Mac running LemFan shows up on one screen: name, model, CPU temp, both fans, power draw, mode, and witness state.

## What the others don't do

The shelf LemFan sits on, at their own published prices (December 2026):

| Product | Price | Fan control | Watches & learns | Fleet view | API |
|---|---|---|---|---|---|
| **LemFan** | $5 / yr · $15 lifetime | Yes | **Yes — Heat Witness** | **Yes** | **Yes** |
| Macs Fan Control Pro | $14.95 per Mac | Yes | No | No | No |
| TG Pro | $10 (up to 3 Macs) | Yes | No | No | No |
| iStat Menus | $11.99 | Yes — **but the App Store version ships without fan control at all** | No | No | No |

Two things set LemFan apart:

### Heat Witness — it names the culprit

LemFan learns what normal heat and power look like for each hour of the day on your machine. When heat shows up that nobody can explain, it writes it down — what, when, how hot, how much power, and **which program is doing it**. From its own log on December 15, 2026, on our Studio:

> *Unexplained heat for 1 min: chips at 96 °F (normal now 74 °F), drawing 31 W (normal 15 W), but nobody has used it for 2,294 min, macOS reports CPU 7% and network 1 KB/s. Busiest visible programs: firecrawl-local 100%, WindowServer 16%, LemFan 10%.*

It caught a background program cooking an idle machine and named it. That is a maintenance and security alarm no other fan app sells.

### The Dead-Man's Switch — if the controller dies, the fans don't stay stuck

A separate watchdog checks the fan controller every 15 seconds. If the controller ever stops answering, the fans fall back to Apple's automatic control instead of staying stuck at whatever they were last told to do. This is not theory — it has already fired for real on our machine, twice, in its own log:

- **December 4, 2026** — "helper down — fans set to automatic," then "helper answering again — watching"
- **December 10, 2026** — same save, again

## The proven running record

- Running on a production Mac Studio since the **December 7, 2026** boot — the watchdog was up 8 seconds after boot, the app 34 seconds after, and both were still running when checked on December 15.
- Verified live December 15, 2026: live sensor read-outs, the curve driving fan targets up on its own when a background job heated the machine, and a full outside control test — a fan was ordered to 50% over the API, spun up to 2,311 RPM, held, and control was handed back and verified.

## What you need

- An **Apple Silicon Mac** (fan control tested on Apple Silicon).
- That's it. No account, no cloud. LemFan runs on your machine and talks on your local network only.

## Price

Prices set November 3, 2026:

- **14-day free trial** — the full app.
- **$5 — 1 year, 1 Mac** → **[Buy the 1-year license](https://buy.stripe.com/7sYdR985U06a8cQgj1b3q0Q)**
- **$15 — Lifetime, 2 Macs, with 2 years of updates** → **[Buy the Lifetime license](https://buy.stripe.com/00weVd4TI2ei9gU5Enb3q0R)**

Pay by card at the link; your license is confirmed by email the same day. Download the app from the Releases page on this repo.

## Install

1. Download the LemFan package from the Releases page and open it.
2. Run **Install or Update LemFan.command**. It installs the app, the fan helper, and the watchdog, and sets LemFan to start with your Mac.
3. Open LemFan from your menu bar and pick a mode.
4. To use your phone: turn on phone access in LemFan, open the address it shows on your phone, and enter the pairing code LemFan gives you. A wrong or expired code is rejected.

To remove it, run **Uninstall LemFan.command** from the same package.

## Honest notes — read these first

- **This build is not yet code-signed or notarized by Apple.** Signing is in progress. Until it lands, macOS will warn you the first time you open LemFan. To open it anyway: **right-click the app → Open**, or allow it under **System Settings → Privacy & Security**. We would rather tell you that up front than dress it up.
- **There is no Windows version yet.** A Windows build is designed; it is not built. This page and this download are Mac only.
- **Support is by email:** help@lemdev.com. A person reads it.

## License

LemFan is paid software under the license in `LICENSE.txt` in this repository. The trial is free to try; keeping and using the full app past the trial takes a license at the prices above.
