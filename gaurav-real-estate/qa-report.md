# QA report — Gaurav Real Estate · S11 First Salary, First Flat

Client: Gaurav Real Estate, Gurgaon, Haryana · phone +91 99103 26697 ·
story S11, cast north, style fresh_monsoon, headline H1, accent #C9A35C.
Built 2026-12-10 by Phase 3 worker C05 (wave 1). No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact.** Headline "Find Your Dream Home / with Gaurav Real Estate",
  loader-name "GAURAV REAL ESTATE", loader-sub "FIRST SALARY, FIRST FLAT".
  Nameboard on s6 reads "Gaurav / Real Estate" (nameboard.py, rect [152, 98, 236, 139], 38 px Liberation Sans Bold, dark text, reads as painted on).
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
- [x] **PASS — No returns/appreciation claims anywhere** (S11 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919910326697 and wa.me/919910326697 links present in the call card,
  footer and SITE_CONFIG (wa/tel 919910326697, displayPhone +91 99103 26697).
- [x] **PASS — Hero weight within target.** 614 KB total
  (s1 84 KB, s2 100 KB, s3 105 KB, s4 97 KB, s5 120 KB, s6 105 KB — all ≤150 KB);
  6 × 1024×1024 webp. `node --check story-ring.js` OK. All 5 PIL composites
  pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the fixed copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

- 1→2 laptop → window: nested comp2 sits inside the laptop screen; outer faces clear.
- 2→3 window → mirror: nested comp3 sits inside the window; outer faces clear.
- 3→5 shared chain (mirror → laptop → doorway → sofa): reads cleanly; 'Gaurav Real Estate' nameboard visible in the nested s6 in comp4/comp5.

## Generation log

- character-sheet.webp: 1 gen, used.
- s1/s2: see defects below; total 4 generated,
  3 used, 1 wasted.
- Defects: sheet v1: landscape return, centre-crop cut protagonist's and second friend's faces at the edges — v2 used; comp1/comp2: nested s2/s3 faces partially clipped at the paste's edges — accepted edge-crossing class; inherited: s6 shows three friends on a sofa, not the S11 trio (accepted in group.json); moving boxes carry illegible scribbles (shared s6)
