# QA report — eHouzer · S06 The NRI Returns

Client: eHouzer, Gurgaon, Haryana · phone +91 91170 01122 ·
story S06, cast north, style soft_morning_pastel, headline H5, accent #C9A35C.
Built 2026-12-10 by Phase 3 worker C05 (wave 1). No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact.** Headline "Step Into Your Future / with eHouzer",
  loader-name "EHOUZER", loader-sub "THE NRI RETURNS".
  Nameboard on s6 reads "Ehouzer" (nameboard.py, rect [126, 182, 163, 126], 36 px Liberation Sans Bold, light text, reads as painted on).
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
- [x] **PASS — No returns/appreciation claims anywhere** (S06 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919117001122 and wa.me/919117001122 links present in the call card,
  footer and SITE_CONFIG (wa/tel 919117001122, displayPhone +91 91170 01122).
- [x] **PASS — Hero weight within target.** 598 KB total
  (s1 70 KB, s2 81 KB, s3 117 KB, s4 146 KB, s5 87 KB, s6 94 KB — all ≤150 KB);
  6 × 1024×1024 webp. `node --check story-ring.js` OK. All 5 PIL composites
  pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the fixed copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

- 1→2 tablet → window: nested comp2 sits inside the tablet; outer faces clear.
- 2→3 window → moving truck: nested comp3 sits inside the window; outer faces clear.
- 3→5 shared chain (truck → gate → handover → balcony): reads cleanly; 'Ehouzer' nameboard visible in the nested s6 in comp4/comp5.

## Generation log

- character-sheet.webp: 1 gen, used.
- s1/s2: see defects below; total 4 generated,
  3 used, 1 wasted.
- Defects: sheet v1: returned LANDSCAPE 1920x1280, centre-crop cut husband's and baby's faces at the edges — v2 square used; comp1/comp2: nested s2/s3 faces partially clipped at the paste's edges — accepted edge-crossing class; inherited: s6 shows a large joint family of six, not the S06 couple+baby (accepted in group.json)
