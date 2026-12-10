# QA report — Chetak Estate · S02 From Struggle to Dream

Client: Chetak Estate, Gurgaon, Haryana · phone +91 99109 08000 ·
story S02, cast north, style festive_lights, headline H5, accent #C9A35C.
Built 2026-12-10 by Phase 3 worker C05 (wave 1). No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact.** Headline "Step Into Your Future / with Chetak Estate",
  loader-name "CHETAK ESTATE", loader-sub "FROM STRUGGLE TO DREAM".
  Nameboard on s6 reads "Chetak / Estate" (nameboard.py, rect [888, 232, 100, 170], 26 px Liberation Sans Bold, light text, reads as painted on).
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
- [x] **PASS — No returns/appreciation claims anywhere** (S02 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919910908000 and wa.me/919910908000 links present in the call card,
  footer and SITE_CONFIG (wa/tel 919910908000, displayPhone +91 99109 08000).
- [x] **PASS — Hero weight within target.** 585 KB total
  (s1 123 KB, s2 85 KB, s3 94 KB, s4 142 KB, s5 69 KB, s6 69 KB — all ≤150 KB);
  6 × 1024×1024 webp. `node --check story-ring.js` OK. All 5 PIL composites
  pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the fixed copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

- 1→2 window → tablet: nested comp2 sits inside the window; outer faces (boy, mother) fully clear; nested faces at paste edges partially clipped (logged).
- 2→3 tablet → laptop: nested comp3 sits inside the tablet screen; outer faces clear.
- 3→5 shared chain (laptop → gate arch → signing → door): reads cleanly; 'Chetak Estate' plaque visible in nested s6 in comp5.

## Generation log

- character-sheet.webp: 1 gen, used.
- s1/s2: see defects below; total 4 generated,
  3 used, 1 wasted.
- Defects: s2 v1 wasted: teen rendered as adult ~28 and his face straddled the paste right edge; v2 used (teen reads 16, faces clear); comp1/comp2: nested s2/s3 faces at the paste's left/right edges are partially clipped by the feather (father in comp1, teen+mother in comp2) — accepted edge-crossing class, same as shared-group defects; comp5: parents' faces at the paste's right edge partially clipped — accepted edge-crossing class
