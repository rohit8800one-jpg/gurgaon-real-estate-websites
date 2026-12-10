# QA report — Deerwood Chase Nirvana Country · S04 A Gift for Parents

Client: Deerwood Chase Nirvana Country, Gurgaon, Haryana · phone +91 92112 11100 ·
story S04, cast north, style documentary_natural, headline H1, accent #C9A35C.
Built 2026-12-10 by Phase 3 worker C05 (wave 1). No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact.** Headline "Find Your Dream Home / with Deerwood Chase Nirvana Country",
  loader-name "DEERWOOD CHASE NIRVANA COUNTRY", loader-sub "A GIFT FOR PARENTS".
  Nameboard on s6 reads "Deerwood Chase / Nirvana Country" (nameboard.py, rect [304, 55, 292, 180], 31 px Liberation Sans Bold, dark text, reads as painted on).
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
  Brand colours defaulted to primary #101A35 / accent #C9A35C (samples default).
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [x] **PASS — Same family recognisable.** Per-client character sheet matches the
  shared group's family description; s1/s2 faces match the sheet. Shared s3–s6
  family matches the group sheet. Hands and faces clean; no extra fingers or
  distorted hands visible. Children only in wholesome everyday settings,
  fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere
  except the composited nameboard itself. Portals (laptop/tablet/window/drawing/
  plan sheet) are blank.
- [x] **PASS — Ritual neutral.** Sweets + a lit lamp only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (S04 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919211211100 and wa.me/919211211100 links present in the call card,
  footer and SITE_CONFIG (wa/tel 919211211100, displayPhone +91 92112 11100).
- [x] **PASS — Hero weight within target.** 557 KB total
  (s1 75 KB, s2 100 KB, s3 93 KB, s4 96 KB, s5 94 KB, s6 97 KB — all ≤150 KB);
  6 × 1024×1024 webp. `node --check story-ring.js` OK. All 5 PIL composites
  pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the fixed copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

- 1→2 laptop → window: nested comp2 sits inside the laptop screen; outer faces clear.
- 2→3 window → site-office model: nested comp3 sits inside the window; outer faces clear.
- 3→5 shared chain (model → car windshield → doorway → dinner): reads cleanly; 'Deerwood Chase Nirvana Country' nameboard visible in the nested dinner scene in comp4/comp5.

## Generation log

- character-sheet.webp: 1 gen, used.
- s1/s2: see defects below; total 5 generated,
  3 used, 2 wasted.
- Defects: FLAG — VERIFY BEFORE PITCHING: this business shares phone +91 92112 11100 with fully-furnished-apartments (deduped out of the build list), and its Google Maps listing says TEMPORARILY CLOSED. Site built exactly as assigned; do not pitch until verified.; sheet v1 wasted: returned LANDSCAPE 1920x1280, centre-crop cut daughter's and mother's faces; v2 square used; s1 v1 wasted: laptop screen showed the whole character sheet (daughter included) and daughter's face half out of frame; v2 used (screen shows parents only); comp2: nested comp3 daughter's face partially clipped at the paste's left edge — accepted edge-crossing class; inherited: comp5 father's face right cheek slightly cut by paste edge (minor, group.json)
