# QA report — J.P. Associates · S01 The Happy Family (C06, wave 1)

Client: J.P. Associates, Gurgaon, Haryana · phone +91 98111 24202 ·
story S01, cast north, style festive_lights, headline H2, group S01-north-festive_lights-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Your Story Begins / with J.P. Associates", loader-sub
  "THE HAPPY FAMILY". Nameboard "J.P. / Associates" composited on the s6
  beige board (Liberation Sans Bold, dark, 36 px, rect 744,146,222,268);
  verified clean at full size and readable at 390 px phone check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable in s1/s2; shared scenes drift.**
  Father (olive-green shirt), mother (mustard-yellow kurta) and daughter
  (coral dress, two braids) match the per-client character sheet in s1/s2. The
  shared s3–s6 show a different, larger family (extra children, maroon kurta)
  — pre-existing shared-group character drift, inherent to the shared-scenes
  model; the faces are not the same people as the client scenes. Hands and
  faces clean; no extra fingers or distorted hands visible. NOTE: the
  character sheet itself came back as a 1920×1280 triptych with vertical
  panels, so the centre-crop to square cuts the outer panels' faces at the
  sheet's edges; the centre panel (the mother) is intact and s1/s2 match the
  sheet. The sheet is a workdir reference only and never ships to the site.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The s1 brochure shows a plain house
  illustration with no words.
- [x] **PASS — Ritual neutral.** Sweets + a lit lamp only; no religious
  iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (S01 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919811124202 and wa.me/919811124202 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919811124202, displayPhone
  +91 98111 24202).
- [x] **PASS — Hero weight within target.** 535 KB total (s1 99 KB, s2 80 KB,
  s3 70 KB, s4 107 KB, s5 106 KB, s6 88 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 brochure → model gate: clean — the paste sits inside the open brochure.
- 2→3 model gate → laptop: clean — the paste sits inside the model's main
  gate arch; the model is right-of-centre in s2, so the paste extends left of
  the model onto the table, but the table is plain and the arch reads around
  it.
- 3→4 laptop → front door: clean — the paste sits inside the laptop screen.
- 4→5 front door → living-room window: clean — the paste sits inside the
  doorway.
- 5→6 living-room window → living room: clean — the paste sits inside the
  window; nameboard visible inside the nested scene.

## Images

Generated 3 total, used 3 (character sheet + s1 + s2). Wasted 0.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S01 / north / festive_lights) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Your Story Begins / with J.P. Associates /
  Scroll to begin your story.); Next card = scene 2 (The Site Visit /
  A model of the dream); loader-sub = THE HAPPY FAMILY.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- No pre-existing shared-group defects logged for S01-festive_lights-g1
  beyond the character drift noted above.
