# QA report — Gurgaon Property Dealer · S06 The NRI Returns (C06, wave 1)

Client: Gurgaon Property Dealer, Gurgaon, Haryana · phone +91 98994 09300 ·
story S06, cast north, style documentary_natural, headline H2, group S06-north-documentary_natural-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Your Story Begins / with Gurgaon Property Dealer", loader-sub
  "THE NRI RETURNS". Nameboard "Gurgaon / Property / Dealer" composited on the
  s6 large white framed board (Liberation Sans Bold, dark, 35 px, rect
  816,190,168,350); verified clean at full size and readable at 390 px phone
  check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [x] **PASS — Same family recognisable across scenes.** Man (grey blazer),
  wife (teal-green kurta), father (white kurta, glasses) and mother (maroon
  saree) match the per-client character sheet in s1/s2 and the shared s3–s6.
  Hands and faces clean; no extra fingers or distorted hands visible. NOTE:
  the character sheet itself came back as a 1920×1280 triptych with vertical
  panels, so the centre-crop to square cuts the outer panels' faces at the
  sheet's edges; the centre panel (the wife) is intact and s1/s2 match the
  sheet. The sheet is a workdir reference only and never ships to the site.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The s1 laptop screen is blank.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S06 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S06 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919899409300 and wa.me/919899409300 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919899409300, displayPhone
  +91 98994 09300).
- [x] **PASS — Hero weight within target.** 502 KB total (s1 65 KB, s2 79 KB,
  s3 107 KB, s4 85 KB, s5 82 KB, s6 96 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 laptop → airplane window: clean — the paste sits inside the laptop
  screen.
- 2→3 airplane window → car windshield: clean — the paste sits inside the
  oval airplane window; the window is right-of-centre in s2, so the paste
  extends left of the window onto the cabin wall, but the wall is plain and
  the frame reads around it.
- 3→4 car windshield → project gate: clean — the paste sits inside the
  windshield.
- 4→5 project gate → laptop: clean — the paste sits inside the gate arch.
- 5→6 laptop → terrace: clean — the paste sits inside the laptop screen;
  nameboard visible inside the nested scene.

## Images

Generated 3 total, used 3 (character sheet + s1 + s2). Wasted 0.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S06 / north / documentary_natural) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Your Story Begins / with Gurgaon Property
  Dealer / Scroll to begin your story.); Next card = scene 2 (Descending Home
  / Sunrise over the city); loader-sub = THE NRI RETURNS.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- S06 scene 1 portal: the playbook's phone screen was substituted with a laptop
  screen per the task rule (never a phone for scene 1).
- Pre-existing shared-group defects carried over (logged in the group file):
  comp1 wife's face straddles the paste right edge (partly covered); mother's
  face half-cropped at the frame edge in comp1.
