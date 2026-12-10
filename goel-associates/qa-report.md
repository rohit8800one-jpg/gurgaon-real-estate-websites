# QA report — Goel Associates · S06 The NRI Returns (C06, wave 1)

Client: Goel Associates, Gurgaon, Haryana · phone +91 86861 81890 ·
story S06, cast north, style documentary_natural, headline H1, group S06-north-documentary_natural-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Find Your Dream Home / with Goel Associates", loader-sub
  "THE NRI RETURNS". Nameboard "Goel / Associates" composited on the s6 white
  wall board (Liberation Sans Bold, dark, 27 px, rect 816,190,168,350);
  verified clean at full size and readable at 390 px phone check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** NRI man (navy
  sweater), wife (maroon shawl), father (grey hair, glasses), mother (teal
  shawl) match the per-client character sheet in s1/s2 and the shared s3–s6.
  Faces vary slightly scene to scene, as in every sample. NOTE: the character
  sheet itself came back as a 1920×1280 triptych, so the centre-crop to square
  cuts the outer panels' faces at the sheet's edges; the centre panel (wife +
  father) is intact and s1/s2 match it. The sheet is a workdir reference only
  and never ships to the site.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S06 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S06 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+918686181890 and wa.me/918686181890 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 918686181890, displayPhone
  +91 86861 81890).
- [x] **PASS — Hero weight within target.** 536 KB total (s1 85 KB, s2 96 KB,
  s3 107 KB, s4 85 KB, s5 82 KB, s6 94 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 laptop → airplane window: reads as a dive through the laptop screen.
  DEFECT: the wife's face straddles the paste's right edge (face ~66–78% vs
  paste edge 75%) and is partly covered; the mother's face is half-cropped at
  the right frame edge. Both s1 versions had the same right-cluster framing;
  one regen used, v2 kept (better laptop framing, NRI man whole at left).
- 2→3 airplane window → car windshield: clean in stills — the paste sits
  inside the window oval, the frame reads around it, despite the window being
  right-of-centre in s2v2.
- 3→4 windshield → project gate: clean — the paste sits inside the windshield.
- 4→5 gate → laptop: clean — the paste sits inside the gate arch.
- 5→6 laptop → balcony: clean — the paste sits inside the laptop screen;
  nameboard visible small inside the nested scene.

## Images

Generated 5 total, used 3 (character sheet + s1 + s2). Wasted 2, kept in
`~/workspace/dive-story-rollout/rollout/phase3/C06/goel-associates/raw/`:
- s1-v1 — wife's face straddled the paste edge and the mother's face was
  half-cropped at the frame edge. Superseded by s1-v2 (same right-cluster
  framing persisted, but laptop better centred and the NRI man whole).
- s2-v1 — airplane window rendered right-of-centre with the family crowded at
  the edges. Superseded by s2-v2 (window larger and more central; still
  right-of-centre ~57–92%, but the composite reads clean).

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S06 / north / documentary_natural) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Goel Associates /
  Scroll to begin your story.); Next card = scene 2 (Descending Home /
  Sunrise over the city); loader-sub = THE NRI RETURNS.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- S06 scene 1 portal: the playbook's phone screen was substituted with a laptop
  screen per the task rule (never a phone for scene 1).
