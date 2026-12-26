# RIFT DRAFT: Tactical Arena

**100% original-IP, offline-first 90-second esports arena minigame with live Draft Telemetry, Counter-Pick Matrix, Win-Probability Curve, and exportable Coaching Reports.**

Built for **Cloud9 × JetBrains: Sky's The Limit Hackathon** (*Category 3: Event Minigame* & *Best AI-Powered Workflow Story*).

- **Live Browser Demo (HTTPS, Strict CSP):** https://emavema-tools.pages.dev/play/riftdraft/
- **Broadcast Demo Video (1080p, 1:46, Unlisted):** https://youtu.be/o0Ep71N4mOY
- **Release Bundle:** `RIFTDRAFT_TacticalArena_v1.0.0.zip` (`242.1 KB`, 21 bundled MP3 files, MIT `LICENSE`)

## 60-Second Judge Quick-Verify

1. Open **https://emavema-tools.pages.dev/play/riftdraft/** (desktop or mobile; zero login, zero external calls).
2. Pick a unit, toggle **DAILY SEED**, and hit **PLAY** — press **`T`** during combat to inspect the live SVG **Win-Probability Curve** and **3×6 Counter-Pick Matrix**.
3. Clear Wave 1 to inspect **FIT** scores, **`WIN +X%`** deltas, and the **BEST PICK** recommendation badge.
4. At end-of-run, export offline **`riftdraft.telemetry.v1` JSON** or **Markdown Coaching Brief** via local Blob download, and verify bundle integrity with `sha256sum -c SHA256SUMS.txt`.

```mermaid
flowchart LR
  Seed["Mulberry32 Daily Seed (YYYY-MM-DD)"] --> Loop["60 FPS Canvas2D Arena Loop"]
  Loop --> Analytics["Pure draftAnalytics.js<br/>3x6 Counter Matrix + Synergy Engine"]
  Analytics --> UI["Strict-CSP SVG Telemetry Drawer (T key)"]
  Analytics --> Export["Offline Blob Exporter<br/>JSON (riftdraft.telemetry.v1) + Markdown"]
```

## Key Features
- **Instant Arena Gameplay:** 3 original units (`Vanguard`, `Pulse Striker`, `Arc Weaver`), symmetric 3-lane hex arena (`ALPHA`, `MID RIFT`, `OMEGA`), cover pylons, telegraphed snipers, 2 bosses (`Iron Arbitrator`, `Apex Warden`), and Endless Overtime.
- **Deterministic Daily Seed (`YYYY-MM-DD`):** Mulberry32 PRNG delivers identical wave schedules and draft pools globally for fair booth competitions.
- **Tactical Draft Assistant:** Every draft module displays real-time **FIT** score (42% upcoming wave counters / 28% unit affinity / 30% synergy), **Win% Delta**, active synergy tags, and a **BEST PICK** recommendation badge.
- **Live Telemetry Overlay (`T` key):** Non-blocking SVG **Win-Probability Curve** + **3×6 Counter-Pick Matrix** + active pairwise build synergies.
- **Post-Match Coaching Breakdown:** Data-backed recommendations + one-click offline **JSON (`riftdraft.telemetry.v1`)** and **Markdown** exports via local `Blob` URLs.
- **Broadcast Polish & Security:** `EN / SK / DE / ES` localization, 21 bundled MP3 audio files (`0` runtime oscillators), strict CSP (`0` `innerHTML`, `0` inline scripts/styles, `0` external network requests), and responsive Desktop (`1280×720`) + Mobile (`390×844`).

## Controls
- **Desktop:** `WASD` / Arrows move | Mouse aim | `Space` Dash | `E` / `Q` / `RMB` Ultimate | `T` Telemetry Overlay | `F` Auto-Fire | `M` Mute | `P` / `Esc` Pause
- **Mobile / Tablet:** Virtual left joystick | Auto-aim | `DASH` / `ULT` touch buttons

## Run Tests, Build & QA
```bash
# 1. Zero-dependency unit tests (Node.js 20+)
node --test tests/draftAnalytics.test.mjs

# 2. Production bundle + static hygiene gate + MIT release ZIP
python scripts/build_dist.py

# 3. 18-point strict-CSP Playwright QA suite (Desktop 1280x720 + Mobile 390x844)
python scripts/qa_verify_riftdraft.py
```

## Documentation & JetBrains Workflow
- [`.junie/guidelines.md`](./.junie/guidelines.md) — Agent rules, architecture boundaries, and CSP invariants.
- [`JETBRAINS_JUNIE_WORKFLOW.md`](./JETBRAINS_JUNIE_WORKFLOW.md) — AI-powered workflow case study & verification guide.
- [`DEVPOST_SUBMISSION_PACK_CLOUD9_2027.md`](./DEVPOST_SUBMISSION_PACK_CLOUD9_2027.md) — Full hackathon write-up, 2-minute demo script, and checklist.

## License
Released under the [MIT License](./LICENSE). All unit names, enemy archetypes, visuals, code, and audio are original assets with zero third-party trademarks.
