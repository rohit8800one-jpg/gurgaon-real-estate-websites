# QA report — Chandra Realty · S07 Three Generations, One Roof

Client: Chandra Realty, Gurgaon, Haryana · phone +91 98915 57999 ·
story S07, cast north, style documentary_natural, headline H1, accent #C9A35C.
Built 2026-12-10 by Phase 3 worker C05 (wave 1). No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact.** Headline "Find Your Dream Home / with Chandra
  Realty", loader-name "CHANDRA REALTY", loader-sub "THREE GENERATIONS, ONE ROOF",
  nameboard on s6 reads "Chandra / Realty" (nameboard.py, rect 148,66,429,203,
  77 px Liberation Sans Bold, light cream on the wooden board, reads as painted on).
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
  Brand colours defaulted to primary #101A35 / accent #C9A35C (samples default).
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [x] **PASS — Same family recognisable.** Per-client character sheet (six-portrait
  grid) matches the shared group's family; s1/s2 faces match the sheet. Shared
  s3–s6 family matches the group sheet. Hands and faces clean; no extra fingers
  or distorted hands visible. Children only in wholesome everyday settings,
  fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere
  except the composited nameboard ("Chandra Realty") itself. The plan sheet (s2),
  drawing (s1) and nameboard (s6, before compositing) are blank.
- [x] **PASS — Ritual neutral.** Sweets + a lit lamp only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (S07 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919891557999 and wa.me/919891557999 links present in the call card,
  footer and SITE_CONFIG (wa/tel 919891557999, displayPhone +91 98915 57999).
- [x] **PASS — Hero weight within target.** 747 KB total (s1 130 KB, s2 125 KB,
  s3 147 KB, s4 113 KB, s5 129 KB, s6 104 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js 1,021,094 bytes. `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the fixed copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

- 1→2 drawing → plan sheet: the nested comp2 sits inside the held-up drawing;
  the drawing's crayon border frames it. Faces all clear of the paste.
- 2→3 plan sheet → garden gate: nested comp3 sits inside the plan sheet; the
  pointing fingertips are covered by the paste (accepted, same class as the
  shared-group hand defects); all faces clear.
- 3→5 shared chain (gate → doorway → dinner → terrace): reads cleanly; the
  "Chandra Realty" nameboard is visible in the nested terrace in comp4/comp5
  at small scale, as expected.
- Inherited shared-group defects (group.json): comp5 sky-tone seam at the paste
  top edge; comp4 lamp slightly floating in the doorway. Both accepted there.

## Generation log

- character-sheet.webp: 1 gen, used (six-portrait grid, matches group family).
- s1: v1 wasted (drawing flat on floor, portal not centred); v2 used (drawing
  held up, fills central 50%).
- s2: 1 gen, used.
- Total: 4 generated, 3 used, 1 wasted.
