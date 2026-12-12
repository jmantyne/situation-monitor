# Situation Monitor

Real-time environmental dashboard for 11 cities across the world.
Built as a single self-contained HTML file — no build step, no server required.

## Native Apple Watch development

The product now has a separate native path in the private [situation-monitor-watchOS](https://github.com/jmantyne/situation-monitor-watchOS) repository (access required). Its imported baseline is **4.0.0 build 34**, built with Swift/SwiftUI. This repository remains the **MIT web/browser product, v3.2.3**; the native version does not replace the browser release.

[ADR-008](docs/ADR-008.md) explains how the Watch work grew from this project through AI-Development-Platform, the repository boundaries and remaining validation. Native architecture, source, tests and diagrams live in the Watch repository. Future Watch changes should be made there; browser fixes stay here. No native macOS or iPhone target or App Store release is implied.

## Architecture Decision Records

Design rationale and trade-offs are documented in [`docs/`](docs/):

| ADR | Decision |
|-----|----------|
| [ADR-001](docs/ADR-001.md) | Single-file HTML on iOS / cloud-native dev stack |
| [ADR-002](docs/ADR-002.md) | API selection — free, key-free, real-time data |
| [ADR-003](docs/ADR-003.md) | Automated regression testing — pre-commit hook + semver |
| [ADR-004](docs/ADR-004.md) | Security release — SRI, CSP, XSS audit, HTTPS |
| [ADR-005](docs/ADR-005.md) | First end-to-end validation of multi-model AI governance delivery pipeline |
| [ADR-006](docs/ADR-006.md) | Governed repeatability and human decision authority — second validation of the multi-model AI pipeline |
| [ADR-007](docs/ADR-007.md) | First Conductor-coordinated sequential ATR correction loop — v3.2.3 |
| [ADR-008](docs/ADR-008.md) | Separate native watchOS product path and repository ownership |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Agentic workflow diagram + runtime data architecture (Mermaid) |
| [HARNESS](docs/HARNESS.md) | Show Me Your Harness — how the AI workflow harness was built |
| [BACKLOG](docs/BACKLOG.md) | Product roadmap — v3.0 harness, v3.1 temporary inspection, v3.2 configurable cities, v4.0+ native app |
| [SM-V3.2-INCREMENT-002-IMPLEMENTATION-RECORD](docs/SM-V3.2-INCREMENT-002-IMPLEMENTATION-RECORD.md) | Increment 002 delivery evidence — 0–6 configurable locations, v2 persistence, v1 migration, validation |
| [REFLECTION](docs/REFLECTION.md) | What I learned — from VIC-20 to Holodeck in 4 days |
| [STAKEHOLDER-SUMMARY](docs/STAKEHOLDER-SUMMARY.md) | Non-technical project summary |

## Documentation reconciliation — 2026-12-11T16:55:18Z

Document revision: v0.0.1 (documentation only; product release remains v3.2.3).
PROPOSED under WP-R03 correction preparation; no runtime, release or historical
ADR rewrite is included. Original acceptance dates remain unchanged.

ADP owns reusable factory governance; this repository owns the WEB product and
its eight preserved ADRs. ADR-001's original fixed 12-cell ceiling is partially
superseded by ADR-006's configurable maximum 18; read original records at their
dates. ADR-005/006/007 deliveries are bounded product evidence, not universal
multi-model superiority or complete factory qualification. ADR-008 owns the
native-product split. The Watch copy of WEB ADR-001–007 preserves import history;
it is not a second factory authority. ADP ADR-001/005 represent reusable lessons.

The tracked `.githooks/pre-commit` implementation exists, but the inspected
checkout had unset `core.hooksPath` and no default `.git/hooks/pre-commit`.
Hook enforcement is therefore not established in this checkout. Historical hook
claims below are dated implementation history, not current activation evidence.
No hook/configuration is installed or changed by this proposal.

Change log: v0.0.1 — 2026-12-11T16:55:18Z — Date validation claims, clarify ADR ownership and
partial supersession, and distinguish hook implementation from actual binding.


## AI Governance Validation

Situation Monitor has completed two governed multi-model AI delivery validations.

**Current release:** v3.2.3 — API compatibility and failure-state repair, delivered through the Human-approved sequential Conductor + ATR loop.

The CARTO basemap now requires an API key. This release uses key-free OpenStreetMap tiles when opened over HTTP/HTTPS. Direct file opening retains data and markers but shows a basemap notice; use the web version for the basemap. See [API audit](docs/API-AUDIT-3.2.3.md).

| Release | Validation Outcome |
|---------|-------------------|
| v3.1.0 | First end-to-end validation of the multi-model AI governance delivery pipeline (ADR-005) |
| v3.2.0 | Governed repeatability and human decision authority validation on a harder data-model migration (ADR-006) |

Latest retained accepted v3.2.3 result: 40/40 browser checks, with API compatibility
and failure-state scope recorded in [API audit](docs/API-AUDIT-3.2.3.md) and
[ADR-007](docs/ADR-007.md). These results are reused, not rerun here.

Historical v3.2.0 validation (retained; not the latest release result):
- Smoke tests: 29/29 passed
- Playwright tests: 24/24 passed
- Desktop Safari validated
- iPhone Portrait validated
- iPhone Landscape validated

## Tests

```bash
# Structural smoke test — no browser needed, always available
npm test

# End-to-end Playwright tests — requires Chromium
npm install
npx playwright install chromium
npm run test:e2e
```

## How to open

Download `situation-monitor.html` and open it in any modern browser (Safari, Chrome, Firefox).
Requires an internet connection for map tiles, weather data and fonts. For the basemap, open the [web version](https://jmantyne.github.io/situation-monitor/situation-monitor.html), or serve the file locally over HTTP. Direct file:// opening intentionally makes no OpenStreetMap tile requests because it cannot supply the required HTTP Referer.

## What it shows

Each city card displays:
- Local time (live clock, updates every second)
- UV index with colour-coded risk level
- Temperature °F / °C
- Relative humidity %
- Barometric pressure hPa with trend arrow ↑↓
- Wind direction, speed (mph · km/h · kts) and condition label (CALM / BREEZE / MOD / STRONG / GALE / STORM)
- Sunrise and sunset times (local)
- AQI (US), PM2.5 and NO₂

The world map shows a coloured pin per city based on avg(UV · AQI · Wind) score:

| Colour | Score | Meaning |
|--------|-------|---------|
| 🟢 Green | ≤ 0.4 | Good conditions |
| 🟡 Yellow | 0.5 – 1.4 | Moderate |
| 🟠 Orange | 1.5 – 2.4 | Elevated |
| 🔴 Red | ≥ 2.5 | Poor conditions |

The world map also supports temporary inspection: click or tap any point on the map to open a floating overlay with live weather and AQI for that location. Temporary inspections are runtime-only, visually separate from the curated city cards, and can be dismissed without changing the 11-city dashboard.

Temporary inspections can also be saved as configurable monitoring locations. The curated 11 cities remain primary and fixed; saved locations are stored separately, can be removed individually, and can be cleared with Reset to restore the default dashboard.

## Cities (west → east)

| # | City | Time zone | UTC offset |
|---|------|-----------|-----------|
| 1 | 🇺🇸 Honolulu | Pacific/Honolulu | UTC−10 |
| 2 | 🇺🇸 San Jose | America/Los_Angeles | UTC−7/−8 |
| 3 | 🇺🇸 Tahoe City | America/Los_Angeles | UTC−7/−8 |
| 4 | 🇺🇸 New York | America/New_York | UTC−4/−5 |
| 5 | 🇬🇧 London | Europe/London | UTC+0/+1 |
| 6 | 🇫🇮 Tampere | Europe/Helsinki | UTC+2/+3 |
| 7 | 🇫🇮 Helsinki | Europe/Helsinki | UTC+2/+3 |
| 8 | 🇹🇷 Istanbul | Europe/Istanbul | UTC+3 |
| 9 | 🇰🇪 Nairobi | Africa/Nairobi | UTC+3 (no DST) |
| 10 | 🇦🇪 Dubai | Asia/Dubai | UTC+4 (no DST) |
| 11 | 🇦🇺 Sydney | Australia/Sydney | UTC+10/+11 |

## Data sources (key-free personal-use configuration; provider limits apply)

| Data | Source |
|------|--------|
| Weather, UV, pressure, wind | [Open-Meteo](https://open-meteo.com) |
| Air quality (AQI, PM2.5, NO₂) | [Open-Meteo AQI](https://air-quality-api.open-meteo.com) |
| Sunrise / sunset | [Sunrise-Sunset.org](https://sunrise-sunset.org) |
| Home city detection | [ipapi.co](https://ipapi.co) |
| Map tiles | [OpenStreetMap Standard](https://www.openstreetmap.org) — HTTP/HTTPS viewing, visible attribution and provider caching/usage policy |

## Security (v2.1.0)

| Feature | Status | Detail |
|---------|--------|--------|
| Subresource Integrity (SRI) | ✅ | Leaflet CSS + JS integrity-verified via SHA-256 |
| Content Security Policy (CSP) | ✅ | `connect-src` limits API calls to known domains. Meta CSP cannot enforce frame-ancestors; framing protection requires an HTTP response header and is not claimed here |
| XSS audit | ✅ | Dynamic values are rendered from API numbers, coordinates, or hardcoded labels; no free-form user text is inserted |
| Secret scanning | ✅ | GitHub automatic scanning active (public repo); no API keys in codebase |
| HTTPS | ✅ | GitHub Pages enforces HTTPS |

### Privacy note

Home city detection uses [ipapi.co](https://ipapi.co) — your IP address is sent to this service once on page load to determine the nearest city. All network providers also see the connecting IP address and request metadata. Environmental APIs receive queried coordinates; the tile service receives tile coordinates and, in the web version, the browser Referer. IP lookup can be rate-limited; the app then falls back to browser timezone or its default city.

### SRI hash verification

To verify the Leaflet SRI hashes locally (run on Mac/Linux):

```bash
curl -s https://unpkg.com/leaflet@1.9.4/dist/leaflet.css | openssl dgst -sha256 -binary | openssl base64 -A
curl -s https://unpkg.com/leaflet@1.9.4/dist/leaflet.js  | openssl dgst -sha256 -binary | openssl base64 -A
```

Expected (from official Leaflet 1.9.4 release):
- CSS: `p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=`
- JS: `20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=`

## Known Limitations

| Limitation | Detail |
|------------|--------|
| Curated city set | 11 curated cities remain fixed; users can add 0–6 configurable monitoring locations |
| Saved points use UTC clocks | Configurable map-saved points use UTC display; no reverse geocoding or timezone lookup is performed |
| No historical data | Shows current conditions only; trend charts planned for a later roadmap release |
| Free API rate limits | Open-Meteo allows ~10 000 calls/day — sufficient for personal use |
| No offline mode | Requires internet connection for map tiles, weather data, and fonts |
| IP geolocation accuracy | Home city detection uses IP location; imprecise behind VPN |

## Layouts

| Device | Orientation | Layout |
|--------|-------------|--------|
| Mac / desktop | — | 6-column grid, map top-left; default 12 cells, maximum 18 cells |
| iPhone | Landscape | 4-column responsive grid, scrolls vertically |
| iPhone | Portrait | Map full width top, cards 2-column, scrolls down |

## Version history

| Version | Date | Change |
|---------|------|--------|
| v0.1 | 2026-05-21 | Initial world clock |
| v0.2 | 2026-05-21 | Real-time clock, GPS, dark Orbitron theme |
| v0.3 | 2026-05-23 | Add Honolulu (UTC−10) |
| v0.4 | 2026-05-24 | README updated |
| v0.5 | 2026-05-24 | Blue Zulu bar, flags, amber UTC offset |
| v0.6 | 2026-05-26 | Situation Monitor: 11 cities, Leaflet map, APIs |
| v0.7 | 2026-05-27 | Polish: tooltips, pressure+wind, legend 3 rows, responsive layouts |
| **v1.0** | **2026-05-27** | **First production release — regression tested, no findings** |
| v1.01 | 2026-05-27 | Turku → Nairobi (Kenya), HUM dry colour #88ccff |
| v1.02 | 2026-05-27 | Pre-commit hook: file size + duplicate city ID checks |
| v1.0.3 | 2026-05-27 | Wind condition label after speed value (CALM/BREEZE/MOD/STRONG/GALE/STORM) |
| v1.0.4 | 2026-05-27 | Wind condition label coloured: CALM=#88ccff, BREEZE=green, MOD=yellow, STRONG=orange, GALE=red, STORM=purple |
| v2.0.0 | 2026-05-27 | API 5 min refresh; RISE/SET grey; landscape 4-col grid+legend; semver VERSION file; English-only codebase; Finnish regression check |
| v2.0.3 | 2026-05-27 | Hotfix: SET ☽ icon still orange — emoji CSS colour override impossible; replaced 🌙→☽ (text char) |
| v2.0.5 | 2026-05-27 | RISE/SET icon ☀☽ and label RISE/SET amber #ffd54f; time values remain grey |
| v2.0.6 | 2026-05-27 | Fix: sun-time reverted to grey #c0cfe8; CLAUDE.md version table missing from v2.0.5 |
| v2.1.1 | 2026-05-27 | Hotfix: JS SRI hash corrected — wrong hash broke Leaflet load; correct hash verified via curl |
| v2.2.0 | 2026-05-27 | Documentation: 4 Architecture Decision Records (ADR-001–004) added to docs/ |
| v2.3.2 | 2026-05-27 | Product backlog added to docs/BACKLOG.md — roadmap v2.4 through v3.0+ |
| v2.3.4 | 2026-05-27 | Project reflection added to docs/REFLECTION.md |
| v2.4.4 | 2026-05-27 | Smoke test 13/13 verified on physical Mac hardware (Node.js v18.20.8) |
| v2.4.5 | 2026-05-27 | CLAUDE.md renamed to AI-WORKFLOW.md for clarity |
| v2.4.6 | 2026-05-27 | Pre-commit hook updated for AI-WORKFLOW.md filename |
| **v2.5.0** | **2026-05-28** | **Fix: r.ok check before r.json(); npm test wired to real tests; package.json version synced** |
| v2.5.1 | 2026-05-28 | Fix: vendor name removed from REGRESSION.md heading |
| **v2.6.0** | **2026-05-29** | **Fix: Playwright config, package.json sync in hook, ip-api.com → ipapi.co; docs: HARNESS.md, STAKEHOLDER-SUMMARY.md, Known Limitations** |
| v2.7.0 | 2026-05-29 | Style: author name standardized to "Jussi Mantynen (jmantyne)" in package.json and STAKEHOLDER-SUMMARY.md |
| v2.8.0 | 2026-05-29 | Style: (jmantyne) handle removed from internal docs BACKLOG.md and REFLECTION.md |
| v2.8.1 | 2026-05-29 | Docs: HARNESS.md references upgraded — Martin Fowler primary, isoratas.fi secondary |
| **v2.9.0** | **2026-05-29** | **Docs: backlog reversion — v3.0 interactive map, v3.1 configurable cities, v4.0+ native app** |
| v2.9.1 | 2026-05-29 | Docs: version history synced across README and AI-WORKFLOW.md (v2.7.0–v2.9.0) |
| **v2.10.0** | **2026-05-29** | **Feat: GitHub Actions CI (smoke test on every push/PR) + docs/ARCHITECTURE.md (3 Mermaid diagrams)** |
| v2.10.1 | 2026-05-29 | Docs: Security section added to STAKEHOLDER-SUMMARY.md — no API keys, CSP, SRI, XSS, HTTPS |
| v2.10.2 | 2026-05-29 | Docs: version history synced across README and AI-WORKFLOW.md (v2.9.1–v2.10.1) |
| v2.10.3 | 2026-05-29 | Docs: full version audit — v2.10.2 entries added to all history files; BACKLOG.md current version corrected; REGRESSION.md catches up v2.7.0–v2.10.3 |
| **v2.11.0** | **2026-05-29** | **Milestone: 3rd party code review complete — 7 people (5 USA, 2 EU) + 4 AI analyzers incl. Sulo; all findings fixed or documented; Gemini hallucinations recorded in fail log** |
| **v3.0.0** | **2026-05-29** | **Major release: harness example version — CI, branch protection, full documentation, roadmap v3.1/v3.2/v4.0+ established** |
| v2.11.1 | 2026-05-29 | Fix: Mermaid diagram colors — near-black fills replaced with GitHub-readable colors in agentic workflow and harness components map |
| v2.12.0 | 2026-05-29 | Docs: version headers (Date · Added in · Author) added to HARNESS.md, STAKEHOLDER-SUMMARY.md, ARCHITECTURE.md |
| v2.13.0 | 2026-05-29 | Docs: version header label corrected in all three docs |
| v2.14.0 | 2026-05-29 | Docs: "Added in" replaces "Current version" in doc headers — stable reference, won't change on every version bump |
| v2.14.1 | 2026-05-29 | Docs: version audit — v2.11.1–v2.14.0 entries added to all history files; BACKLOG.md current version corrected |
| v3.0.1 | 2026-05-30 | License: MIT License added |
| v3.0.2 | 2026-05-30 | Fix: VERSION corrected after dev branch sync issue |
| v3.0.3 | 2026-05-30 | Docs: VERSION loop documented in fail log and lessons learned |
| **v3.1.0** | **2026-06-05** | **Feat: temporary inspection overlay — click/tap any map location for live weather and AQI; ADR-005 governance validation; smoke tests 21/21; Desktop Safari, iPhone Portrait, and iPhone Landscape validated** |
| **v3.2.0** | **2026-06-23** | **Feat: configurable monitoring locations — map inspection Save, 0–6 configurable locations, v2 persistence, legacy v1 migration, duplicate prevention, Reset restore-default; ADR-006 governed repeatability validation; smoke tests 29/29; Playwright 24/24; Desktop Safari, iPhone Portrait, and iPhone Landscape validated** |
| v3.2.1 | 2026-08-24 | Governance baseline synchronization — ADR-006, README, Increment 002 closure artifacts, OD-001 boundary and regression guidance aligned; no runtime change from v3.2.0 |
| **v3.2.2** | **2026-08-25** | **Release-coherence correction — tag/version/history/status truth aligned; four-model post-release review and synthesis preserved; role-based governance documentation updated; no runtime change from v3.2.0** |

## v3.2.3 — accepted API compatibility repair

The Human verified the local preview, reported that the correction works well and approved it. Sequential Codex diagnosis, Claude review, Grok challenge and final Claude recheck are complete. The final recheck confirmed all three Grok corrections with no actionable findings. Reviewed runtime commit: `bcd24818ac79c63c1610789f04fa1594dd3ad558`. This delivery update changes documentation only. GitHub publication and release tagging are separate from this acceptance record.

Verification: 29/29 structural checks and 40/40 Chromium tests (24 existing plus 16 new failure/recovery tests). Tests cover missing and malformed data, partial/failed refresh, request timeouts, Leaflet loss, overlapping requests, location fallback, map tile recovery and existing configurable-location behavior. Bounded live observations are separate from mocked tests. No physical-device or Safari certification is claimed.

The map now uses OSM Standard over HTTP/HTTPS with attribution and origin Referer. Direct file opening shows a basemap limitation notice. Missing data no longer implies healthy status or successful refresh. Named Helsinki fallback, stale-response protection and bounded IP lookup are included. Home-location provenance remains a deferred UI enhancement; external provider availability remains a dependency. See [ATR closure evidence](docs/ATR-3.2.3-CLOSURE.json).

### Development milestone: Conductor + ATR

v3.2.3 was delivered through sequential **Codex → Claude → Grok** contributions, with implementation/correction between reviews and a final Claude recheck before Human acceptance. Later reviewers found defects that were corrected and regression-tested. [ADR-007](docs/ADR-007.md) records the decision, evidence and limitations in English and Finnish. This is an observed improvement-loop pilot, not a controlled proof that multiple models always outperform one model. Product release identity remains v3.2.3; Human authorized main integration and the v3.2.3 release on 2026-09-16 UTC.

### v3.2.3 release authorization — 2026-09-16 UTC

Human approved main integration and release through [PR #23](https://github.com/jmantyne/situation-monitor/pull/23). Release tag: `v3.2.3`; VERSION and package.json: `3.2.3`. Final release preparation changes documentation only; the reviewed runtime and tests remain identical to bcd2481. Earlier publication-pending notes record the historical acceptance stage.

## Suomeksi

Situation Monitor jatkuu kahdella tuotepolulla: tämä repositorio säilyy MIT-lisensoituna selainversiona, ja Apple Watchin natiivi sovellus kehittyy erillisessä yksityisessä situation-monitor-watchOS-repositoriossa. AI Development Platform sisältää kehitysmenetelmän ja orkestroinnin. Uusi ADR-008 kuvaa siirtymän; kellon lähtöversio on 4.0.0 build 34. Tuotteiden testitulokset ja julkaisut pidetään erillään.
