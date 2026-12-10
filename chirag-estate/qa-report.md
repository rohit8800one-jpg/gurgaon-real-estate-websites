# QA report — Chirag Estate · S07 Three Generations, One Roof

Client: Chirag Estate, Gurgaon, Haryana · phone +91 97170 09994 ·
story S07, cast north, style golden_hour_cinematic, headline H1, accent #C9A35C.
Built 2026-12-10 by Phase 3 worker C05 (wave 1). No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact.** Headline "Find Your Dream Home / with Chirag Estate",
  loader-name "CHIRAG ESTATE", loader-sub "THREE GENERATIONS, ONE ROOF".
  Nameboard on s6 reads "Chirag / Estate" (nameboard.py, rect [132, 123, 391, 184], 70 px Liberation Sans Bold, light text, reads as painted on).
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
- [x] **PASS — No returns/appreciation claims anywhere** (S07 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919717009994 and wa.me/919717009994 links present in the call card,
  footer and SITE_CONFIG (wa/tel 919717009994, displayPhone +91 97170 09994).
- [x] **PASS — Hero weight within target.** 807 KB total
  (s1 142 KB, s2 141 KB, s3 138 KB, s4 135 KB, s5 127 KB, s6 121 KB — all ≤150 KB);
  6 × 1024×1024 webp. `node --check story-ring.js` OK. All 5 PIL composites
  pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the fixed copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

- 1→2 drawing → plan sheet: nested comp2 sits inside the held-up drawing; faces clear.
- 2→3 plan sheet → garden gate: nested comp3 sits inside the easel plan sheet; outer faces clear.
- 3→5 shared chain (gate → doorway → dinner → terrace): reads cleanly; 'Chirag Estate' nameboard visible in the nested terrace in comp4/comp5.

## Generation log

- character-sheet.webp: 1 gen, used.
- s1/s2: see defects below; total 3 generated,
  3 used, 0 wasted.
- Defects: comp2: nested comp3 grandfather's face partially clipped at the paste's left edge — accepted edge-crossing class; inherited: comp3 paste background is s4's plain wall (abrupt gate-to-interior transition, accepted in group.json)
