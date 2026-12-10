# QA report — Investors Group · S05 The Daughter's Promise (C06, wave 1)

Client: Investors Group, Gurgaon, Haryana · phone +91 98717 83999 ·
story S05, cast north, style festive_lights, headline H5, group S05-north-festive_lights-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Step Into Your Future / with Investors Group", loader-sub
  "THE DAUGHTER'S PROMISE". Nameboard "Investors / Group" composited on the s6
  tan board top-centre (Liberation Sans Bold, LIGHT, 30 px, rect 522,122,156,116
  — light text chosen because the board is dark, luminance 0.283); verified
  clean at full size and readable at 390 px phone check.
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
  1920×1280 triptych, so the centre-crop to square cuts the outer panels'
  faces at the sheet's edges; the centre panel (the actual daughter + mother
  portrait) is intact and s1/s2 match the sheet. The sheet is a workdir
  reference only and never ships to the site.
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
  tel:+919871783999 and wa.me/919871783999 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919871783999, displayPhone
  +91 98717 83999).
- [x] **PASS — Hero weight within target.** 514 KB total (s1 81 KB, s2 83 KB,
  s3 79 KB, s4 95 KB, s5 100 KB, s6 89 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 photo frame → window: clean — the paste sits inside the framed photo.
- 2→3 window → laptop: **VISIBLE RECTANGLE — pre-existing shared-group defect.**
  The s3 laptop portal FAILED twice in the shared group; in comp3 the paste
  floats above the laptop screen instead of sitting inside it. This is the
  known S05-festive defect, logged in the group file; it is NOT fixable at the
  client level.
- 3→4 laptop → key box: clean in stills — the paste sits inside the laptop
  screen.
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
  (#101A35 / #D9A7A0), story (S05 / north / festive_lights) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Step Into Your Future / with Investors Group /
  Scroll to begin your story.); Next card = scene 2 (The Sewing Machine /
  A flashback in lamplight); loader-sub = THE DAUGHTER'S PROMISE.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  s3 laptop portal FAILED twice (paste floats — 2→3 visible rectangle);
  s5 shawl/hands below the paste bottom; s6 tiny gold brand plate on the
  sewing machine.
