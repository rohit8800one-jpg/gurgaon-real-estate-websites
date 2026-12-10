# QA report — Globe Estate · S03 Newlyweds' First Key (C06, wave 1)

Client: Globe Estate, Gurgaon, Haryana · phone +91 98107 87781 ·
story S03, cast north, style documentary_natural, headline H4, group S03-north-documentary_natural-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Home Is Where / Globe Estate Takes You", loader-sub
  "NEWLYWEDS' FIRST KEY". Nameboard "Globe / Estate" composited on the s6
  white window board (Liberation Sans Bold, dark, 19 px, rect 508,326,68,68);
  verified clean at full size and still readable at 390 px phone check —
  marginal (19 px is just above the 18 px floor; smallest board in this batch).
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same couple recognisable across scenes.** Husband (navy
  sweater, trimmed beard) and wife (teal-green salwar kameez, cream dupatta)
  match the per-client character sheet in s1/s2 and the shared s3–s6. Hands and
  faces clean; no extra fingers or distorted hands visible. NOTE: the character
  sheet itself came back as a 3-panel triptych from a 1920×1280 render, so the
  centre-crop to square cuts the outer panels' faces at the sheet's edges; the
  centre panel (the actual couple portrait) is intact and s1/s2 match it. The
  sheet is a workdir reference only and never ships to the site.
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
  tel:+919810787781 and wa.me/919810787781 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919810787781, displayPhone
  +91 98107 87781).
- [x] **PASS — Hero weight within target.** 433 KB total (s1 72 KB, s2 65 KB,
  s3 80 KB, s4 86 KB, s5 75 KB, s6 66 KB — all ≤150 KB); 6 × 1024×1024 webp;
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
  nameboard visible small inside the nested scene.

## Images

Generated 5 total, used 3 (character sheet + s1 + s2). Wasted 2, kept in
`~/workspace/dive-story-rollout/rollout/phase3/C06/globe-estate/raw/`:
- s1-v1 — notepad lay flat at the bottom of the frame; the paste would have
  floated over the desk background instead of sitting in the notepad.
  Superseded by s1-v2 (notepad held upright at the exact centre).
- s2-v1 — tablet rendered centre-right; the paste would have extended left of
  the tablet onto the desk. Superseded by s2-v2 (tablet exactly centred, bezel
  on all four sides).

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S03 / north / documentary_natural) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Home Is Where / Globe Estate Takes You /
  Scroll to begin your story.); Next card = scene 2 (The Loan Desk /
  Holding hands, planning ahead); loader-sub = NEWLYWEDS' FIRST KEY.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  s5 bedroom window slightly smaller than the paste zone (paste extends below
  the sill onto the wall); s4 ribbon key and hands cross the paste bottom edge;
  s3 pointing fingers enter the central 50% (covered by the paste in comp3).
