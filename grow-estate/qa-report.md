# QA report — Grow Estate · S06 The NRI Returns (C06, wave 1)

Client: Grow Estate, Gurgaon, Haryana · phone +91 83838 53246 ·
story S06, cast north, style fresh_monsoon, headline H2, group S06-north-fresh_monsoon-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Your Story Begins / with Grow Estate", loader-sub
  "THE NRI RETURNS". Nameboard "Grow / Estate" composited on the s6 beige wall
  board (Liberation Sans Bold, dark, 58 px, rect 796,130,200,360); verified
  clean at full size and very readable at 390 px phone check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** NRI man (olive
  jacket), wife (blue shawl, braid), father (white moustache, glasses), mother
  (brown shawl, grey bun) match the per-client character sheet in s1/s2 and the
  shared s3–s6. Faces vary slightly scene to scene, as in every sample.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S06 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S06 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+918383853246 and wa.me/918383853246 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 918383853246, displayPhone
  +91 83838 53246).
- [x] **PASS — Hero weight within target.** 646 KB total (s1 94 KB, s2 120 KB,
  s3 138 KB, s4 114 KB, s5 88 KB, s6 108 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 laptop → airplane window: reads as a dive through the laptop screen.
  DEFECT: the father's face straddles the paste's right edge (face ~68–78% vs
  paste edge 75%) and is partly covered; the wife's face has a small sliver at
  the paste's left edge. One regen used; the retry was worse (laptop
  left-of-centre, mother's face inside the paste zone), so the first version
  was restored after a side-by-side comparison.
- 2→3 airplane window → car windshield: clean in stills — the paste sits
  inside the window; the frame reads around it, despite the window being
  right-of-centre in s2.
- 3→4 windshield → project gate: clean — the paste sits inside the windshield.
- 4→5 gate → laptop: clean — the paste sits inside the gate arch.
- 5→6 laptop → balcony: clean — the paste sits inside the laptop screen;
  nameboard visible inside the nested scene.

## Images

Generated 4 total, used 3 (character sheet + s1 + s2). Wasted 1, kept in
`~/workspace/dive-story-rollout/rollout/phase3/C06/grow-estate/raw/`:
- s1-v2 — retry with faces pressed to the far edges: the laptop rendered
  left-of-centre and the mother's face landed inside the paste zone. Worse than
  v1; v1 restored as the used s1.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S06 / north / fresh_monsoon) and 6 scenes added.
  Parses cleanly.
- Hero initial text = chapter 1 (Your Story Begins / with Grow Estate /
  Scroll to begin your story.); Next card = scene 2 (Descending Home /
  Sunrise over the city); loader-sub = THE NRI RETURNS.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- S06 scene 1 portal: the playbook's phone screen was substituted with a laptop
  screen per the task rule (never a phone for scene 1).
