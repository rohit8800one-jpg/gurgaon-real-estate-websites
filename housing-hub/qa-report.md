# QA report — Housing Hub · S05 The Daughter's Promise (C06, wave 1)

Client: Housing Hub, Gurgaon, Haryana · phone +91 98712 80244 ·
story S05, cast north, style soft_morning_pastel, headline H2, group S05-north-soft_morning_pastel-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Your Story Begins / with Housing Hub", loader-sub
  "THE DAUGHTER'S PROMISE". Nameboard "Housing / Hub" composited on the s6
  tan cork board hanging top-left (Liberation Sans Bold, LIGHT, 44 px, rect
  74,164,202,162 — light text chosen because the board is mid-tone,
  luminance 0.468); verified clean at full size and readable at 390 px phone
  check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same people recognisable in s1/s2; shared scenes drift.**
  Daughter (maroon salwar kameez) and mother (teal saree, grey-streaked bun)
  match the per-client character sheet in s1/s2. The shared s3–s6 show the
  daughter in pink with a slightly different look — pre-existing shared-group
  character drift, inherent to the shared-scenes model; the faces are
  recognisably the same people. Hands and faces clean; no extra fingers or
  distorted hands visible. NOTE: the character sheet itself came back as a
  1920×1280 triptych with vertical panels, so the centre-crop to square cuts
  the outer panels' faces at the sheet's edges; the centre panel
  (daughter + mother) is intact and s1/s2 match the sheet. The sheet is a
  workdir reference only and never ships to the site.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The s1 framed photo is a plain
  portrait with no words.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S05 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S05 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919871280244 and wa.me/919871280244 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919871280244, displayPhone
  +91 98712 80244).
- [x] **PASS — Hero weight within target.** 437 KB total (s1 53 KB, s2 48 KB,
  s3 66 KB, s4 103 KB, s5 89 KB, s6 90 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 photo frame → window: clean — the paste sits inside the framed photo.
- 2→3 window → laptop: clean — the paste sits inside the window; the window
  is right-of-centre in s2, so the paste extends left of the window onto the
  wall, but the wall is plain and the frame reads around it.
- 3→4 laptop → key box: clean — the paste sits inside the laptop screen.
- 4→5 key box → front door: clean — the paste sits inside the key-box lid.
- 5→6 front door → mother's kitchen: clean — the paste sits inside the
  doorway; nameboard visible inside the nested scene.

## Images

Generated 3 total, used 3 (character sheet + s1 + s2). Wasted 0.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S05 / north / soft_morning_pastel) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Your Story Begins / with Housing Hub /
  Scroll to begin your story.); Next card = scene 2 (The Sewing Machine /
  A flashback in lamplight); loader-sub = THE DAUGHTER'S PROMISE.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  s5 shawl/hands below the paste bottom; s6 tiny gold brand plate on the
  sewing machine; s3 paste centre-right of the laptop.
