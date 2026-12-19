# LemFan — The Sales Path

How LemFan gets sold, in stages, in order. Every stage says what it earns and what blocks it. Anything that is an idea rather than a decision is labeled **PROPOSED**. Prices that are decided are LemDev's, set November 3, 2026.

**Where things stand today: $0 in sales, $0 in revenue, zero customers.** LemFan runs in this house and nowhere else so far.

The decided prices (all stages below sell these):

- **14-day free trial** — full app
- **$5 — 1 year, 1 Mac**
- **$15 — Lifetime, 2 Macs, 2 years of updates**

---

## Stage 1 — GitHub repo + release (the storefront window)

**What it is:** this repository, public, under LemDev's GitHub account (billrilea-lab). The README is the storefront; the Releases page carries the 0.4.0 package as the trial download. The tech video (11 min 20 s) and the 71-second short — both built, reviewed, and approved by LemDev on December 17, 2026 — point here when they go out.

**What it earns:** nothing directly. It is where every channel lands: a tech watches a video, comes here, downloads the trial. Without this page live, no other stage has anywhere to send people.

**What blocks it:**

- **Signing is not done.** The 0.4.0 build is ad-hoc signed; macOS warns on first open (the README says so, plainly, with the right-click → Open steps). The fix is one step of LemDev's: the Developer ID certificate request Muse prepared is waiting on the Mac mini (Desktop → LemFan-Signing-2026 → lemfan-devid.csr). LemDev uploads it at developer.apple.com, downloads the certificate, and says "downloaded" — then Muse pairs it, signs, notarizes, and rebuilds the package so it opens clean. Until then the trial download carries the warning, and that will cost some downloads.
- Nothing else. The repo content, the package, and both videos exist today.

## Stage 2 — The cash register (Paddle, and the claimstep.com shelf)

**What it is:** something has to take the money and handle sales tax. Two shelves:

- **Paddle** — the register. It acts as merchant of record and handles tax/VAT worldwide. LemDev opens the account itself (it is LemDev's business and LemDev's bank details); Muse sets up the products and prices once the account exists.
- **claimstep.com** — the store LemDev picked on December 16, 2026 (one store for the Lem line's digital goods). LemFan gets a shelf there that hands the buyer to the register.

**The counted fee math** (Paddle's published rate, 5% + 50¢ per sale, no monthly fee):

- $5 sale → fee $0.75 → **LemDev keeps $4.25**
- $15 sale → fee $1.25 → **LemDev keeps $13.75**
- (Gumroad, for comparison, would keep more: a $5 sale there leaves ≈ $3.56. Lemon Squeezy is not an option — it closed to new sellers November 16, 2026.)

**One catch, from Paddle's own pricing page:** products under $10 sit on **custom pricing**, so the $5 tier needs a direct ask to Paddle before launch. The $15 tier sits on the published rate either way.

**What it earns:** every license sale in Stages 3–4 flows through here. Per sale: $4.25 or $13.75 kept.

**What blocks it:** LemDev has not opened the Paddle account yet. That is LemDev's step — business identity and payout details are LemDev's to enter.

## Stage 3 — License keys (the lock on the door — not built)

**What it is:** today the app contains **no licensing, trial, or purchase machinery at all** — anyone with the folder has the whole app forever. Selling licenses means building the key system. In plain steps:

1. The app asks for a key before the fan helper will write fan speeds. Key in and valid → full app.
2. No key → the 14-day trial runs the full app. After 14 days, the app drops to **monitoring-only**: temperatures and Heat Witness keep working (the free tier is the ad — a free alarm that occasionally says "your Mac is cooking, and here's the program doing it" sells the paid tier better than a dead app does), but fan control needs a key.
3. Keys are issued at purchase: Paddle can generate and deliver them, or a small key service of our own checks them. Either way the buyer gets the key in the purchase email and pastes it in once.

**What it earns:** it is what turns downloads into sales. Without it, Stage 2 is a donation jar.

**What blocks it:**

- **The source code is missing.** The LemFan source folder is no longer on Studio 1 — only built apps remain. Keys cannot be added to an app we cannot rebuild. Finding and homing the source is a job already on the list, and it gates this stage and every future fix (including the two known defects in the release notes).
- Build time after that: it is the one real build job on this path. Cost is time only — no new paid services.

## Stage 4 — The channels (where buyers hear about it)

**What exists, ready:**

- **YouTube — the tech cut** (11 min 20 s): how LemFan works and how a tech licenses it. Built, reviewed, and approved by LemDev December 17, 2026; held, sent to no one, until signing and the source are sorted.
- **YouTube / short-form — the 71-second short:** cut from the long video's own verified footage; same approval, same hold.
- **TikTok — the short, once the account exists.** There is **no TikTok account yet** — the earlier web signup did not stick. The path is: LemDev finishes creating the account in the TikTok app on its phone, then Muse sets the name and bio and the short can post. Cost: $0. TikTok is free for this; only ads cost money, and none are planned.
- **Tech communities** — **PROPOSED:** take the same two videos and the GitHub link to where Mac techs and local-AI runners already gather (forums, Discords, subreddits for Mac and local-LLM crowds). LemFan's buyer is the person running a Studio or a mini hard all day; those rooms are full of them. No cost; the work is showing up with the proof, not a pitch.

**What it earns:** this stage fills the top of the funnel. The videos end at the GitHub page (Stage 1); the trial does the convincing; Stage 2 takes the money; Stage 3 makes sure the money was necessary.

**What blocks it:** the hold LemDev set — both videos stay unposted until the app is signed and the source folder is found, so the first strangers who arrive land on a clean-opening download. Plus the TikTok account, for that one channel.

---

## Proposals — labeled, not decided

- **Studio Pack — 5 Macs, $49. PROPOSED.** One license covering a small studio's fleet, sold on the fleet view: one screen shows every Mac's temps, fans, power, and witness state. Under $10 per Mac. LemDev's pick to make, not yet priced by LemDev.
- **LemFan Watch — a monthly per-Mac watch service. PROPOSED.** We install and license LemFan on a customer's machines; the fleet view and Heat Witness watch them; the customer gets heat alerts and a Health Passport (the app's heat-and-fan history PDF) for repair shops, Apple Support, or resale. The machinery it runs on — API, cluster view, Heat Witness — is built and proven; the Health Passport print itself is in the app but not yet generated once. Price per Mac per month is LemDev's to set. This is the bigger business: licenses are one-time small money; a watch is monthly money.

## The fixed cost of the whole path

- Apple Developer enrollment: **$99/year** (already paid, November 2026) — needed for signing.
- Everything else on the path is time, not money: GitHub is free, the videos are made, Paddle takes its cut per sale instead of a monthly fee.

## The honest order of operations

1. LemDev's certificate step → sign → notarize → clean package. *(Stage 1 unblocked for real)*
2. Find the source. *(Stage 3 unblocked)*
3. LemDev opens Paddle; Muse sets up the two products; the sub-$10 ask goes in. *(Stage 2 live)*
4. Build the key system into a signed 0.4.1. *(Selling becomes enforceable)*
5. Release the hold: videos out, GitHub release public, claimstep.com shelf up. *(Stage 4 running)*
