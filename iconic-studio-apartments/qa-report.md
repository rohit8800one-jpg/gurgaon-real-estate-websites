# QA report — Iconic Studio Apartments · S03 Newlyweds' First Key (C06, wave 1)

Client: Iconic Studio Apartments, Gurgaon, Haryana · phone +91 97111 17011 ·
story S03, cast north, style festive_lights, headline H1, group S03-north-festive_lights-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Find Your Dream Home / with Iconic Studio Apartments", loader-sub
  "NEWLYWEDS' FIRST KEY". Nameboard "Iconic / Studio / Apartments" composited
  on the s6 white board through the window (Liberation Sans Bold, LIGHT, 23 px,
  rect 782,262,146,126 — light text chosen because the board is mid-tone,
  luminance 0.439); verified at full size and readable at 390 px phone check,
  though the contrast is marginal against the grey translucent board.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [x] **PASS — Same couple recognisable across scenes.** Husband (navy sweater)
  and wife (teal-green salwar kameez, cream dupatta) match the per-client
  character sheet in s1/s2 and the shared s3–s6. Hands and faces clean; no
  extra fingers or distorted hands visible. NOTE: the character sheet itself
  came back as a 1920×1280 triptych, so the centre-crop to square cuts the
  outer panels' faces at the sheet's edges; the centre panel (the actual couple
  portrait) is intact and s1/s2 match it. The sheet is a workdir reference
  only and never ships to the site.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The s1 sketch is a plain house
  outline with no words.
- [x] **PASS — Ritual neutral.** Sweets + a lit lamp only; no religious
  iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (S03 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919711117011 and wa.me/919711117011 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919711117011, displayPhone
  +91 97111 17011).
- [x] **PASS — Hero weight within target.** 481 KB total (s1 80 KB, s2 76 KB,
  s3 79 KB, s4 97 KB, s5 89 KB, s6 73 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 notepad → tablet: clean — the paste sits inside the upright notepad.
- 2→3 tablet → master-plan board: clean — the paste sits inside the tablet
  screen; faces at the edges clear.
- 3→4 board → front door: clean — the paste sits inside the highlighted unit
  window on the board.
- 4→5 front door → bedroom window: clean — the paste sits inside the doorway;
  ribbon key and sweets visible at the edges.
- 5→6 bedroom window → living room: clean — the paste sits inside the window;
  nameboard visible inside the nested scene.

## Images

Generated 3 total, used 3 (character sheet + s1 + s2). Wasted 0.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S03 / north / festive_lights) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Iconic Studio
  Apartments / Scroll to begin your story.); Next card = scene 2 (The Loan
  Desk / Holding hands, planning ahead); loader-sub = NEWLYWEDS' FIRST KEY.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  s3 pointing fingers enter the central 50% (covered by the paste in comp3);
  faces fully in the outer 15% bands.
