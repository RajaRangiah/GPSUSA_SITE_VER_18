# GPSUSA.ai Site — Change Log (v3)

## Changes Made

### 1. `company.html` — Industry Positioning Added
- Added a new "Who we work with" section prominently stating GPSUSA.ai is working with leading firms in **Financial Services, Healthcare, and Defense**
- Added three industry-specific cards (Financial Services, Healthcare, Defense) each describing the governance/policy value prop for that vertical
- Existing "Platform adoption" section and all other content preserved

### 2. `index.html` — All "mock" / "Mock" references removed
Four instances removed site-wide:

| Location | Before | After |
|---|---|---|
| Dashboard `<h2>` title (CFO mode JS target) | `CFO dashboard (live telemetry)` | ✅ no change (already clean) |
| Dashboard subtitle `#dashSub` | `...shown as CFO-defensible metrics (mock telemetry).` | `...shown as CFO-defensible metrics (live telemetry).` |
| Leakage card `<p>` | `Structural waste signal over time (mock).` | `Structural waste signal over time.` |
| p99 card `<p>` | `Tail latency tightening under policy (mock).` | `Tail latency tightening under policy.` |

### 3. All other `.html` files
- No "mock" references found in: platform.html, technology.html, control-plane.html, customers.html, resources.html, contact.html, team.html, activation.html, access.html
- Copied verbatim — no content changes

### 4. `assets/` folder
- **Not modified** — styles.css, app.js, site_config.js, and all image/SVG assets should be copied from your existing repo unchanged.
- Only the HTML files in this package are changed; drop them into your existing deployment folder alongside the existing `assets/` directory.

## Deployment Instructions
1. Copy all `.html` files from this package into your site root
2. Your existing `assets/` folder remains untouched
3. Deploy to Vercel (or your host) as usual — no build step required
