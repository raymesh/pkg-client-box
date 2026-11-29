---
name: pkg-client-box
short: The small-jobs and photos box from Sandra's hub, as a package any site mounts.
icon: check
what: The "Small jobs" + "Add & update" + photos box from Sandra's hub on raymesh.com, as one package any site can mount. A client ticks, edits and writes into it from a phone, in English or Spanish.
status: live
group: saves_time
started: 2026-10-20
last_worked: 2026-10-20
url:
git: github, public
stack: JavaScript · Astro component · Cloudflare Pages Functions and KV · Claude API (Opus 5.5) for Tidy up
runs_on: Inside each site that mounts it as a git submodule at `vendor/client-box` (site-raymesh, app-cookbook), on that site's Cloudflare Pages
data: Nothing here. Each site's own KV (`CLIENT_STATE`) keeps the jobs, notes and photos, keyed by the box's scope (`todos:sandra`). Photos are shrunk to 1600 px on the phone, which drops location data. Tidy up sends the text to Claude.
cost_per_month: $0 here; Tidy up runs on the host site's Claude key
income: none
next_step: Decide whether its CSS moves onto the Raymesh Style Guide tokens (open in `pkg-raymesh-style/HANDOFF.md`); nothing else is planned
open_for_me:
open_for_claude:
milestones:
  - [x] 2026-10-20 · 1.0.0: server library, page script and styles, HTML renderer, Astro component, English and Spanish
plan: README.md
manage:
---

One server library (`server/index.js`, `createClientBox`) answers the box's endpoints behind the
host site's own access check; `server/tidy.js` is the Claude call. The page side has no build step:
`html/render.js` for a page a Function writes, `astro/ClientBox.astro` for an Astro page. A site takes
an improvement with `git submodule update --remote vendor/client-box`. Content never lives here.

**2026-10-20.** 1.0.0, then a CSS fix the same day: the host's tokens are read under `cb-` names (a
token defined as var() of itself was emptying every style).
**2026-11-27.** This card made from the README and git.
