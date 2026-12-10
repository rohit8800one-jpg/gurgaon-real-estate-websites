# QA report — Global Realtors · S05 The Daughter's Promise (C06, wave 1)

Client: Global Realtors, Gurgaon, Haryana · phone +91 98110 91848 ·
story S05, cast north, style golden_hour_cinematic, headline H1, group S05-north-golden_hour_cinematic-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Find Your Dream Home / with Global Realtors", loader-sub
  "THE DAUGHTER'S PROMISE". Nameboard "Global / Realtors" composited on the s6
  hanging wooden board (Liberation Sans Bold, light cream, 34 px, rect
  68,122,156,146); verified clean at full size and readable at 390 px phone
  check. (Same display name as global-realtors, different phone/assignment.)
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [x] **PASS — Same people recognisable across scenes.** Daughter (mustard
  kurta, cream shawl, long wavy hair) and mother (silver-grey bun, olive-green
  salwar kameez) match the per-client character sheet in s1/s2 and the shared
  s3–s6. Hands and faces clean; no extra fingers or distorted hands visible.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The s6 sewing machine carries a tiny
  gold brand plate (pre-existing shared-group defect, illegible at site size).
- [x] **PASS — Ritual neutral.** Sweets + a lit lamp only in the shared scenes;
  no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (S05 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919811091848 and wa.me/919811091848 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919811091848, displayPhone
  +91 98110 91848).
- [x] **PASS — Hero weight within target.** 505 KB total (s1 86 KB, s2 78 KB,
  s3 74 KB, s4 98 KB, s5 90 KB, s6 92 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 photo frame → window: clean — the paste sits inside the wooden frame;
  daughter at far left and mother at far right, faces clear.
- 2→3 window → laptop: clean — the paste sits inside the window frame; only a
  small face sliver at the paste's left edge (daughter writing).
- 3→4 laptop → key box: clean — the paste sits inside the laptop screen.
- 4→5 key box → front door: clean — the paste sits inside the key-box lid;
  faces at the edges clear.
- 5→6 front door → kitchen: clean — the paste sits inside the doorway; the
  nameboard is visible small inside the nested scene.

## Images

Generated 4 total, used 3 (character sheet + s1 + s2). Wasted 1, kept in
`~/workspace/dive-story-rollout/rollout/phase3/C06/global-realtors-2/raw/`:
- s2-v1 — window rendered off-centre right; the paste would have extended left
  of the window onto the wall and covered the daughter's head. Superseded by
  s2-v2 (window centred, frame on all four sides; only a small face sliver at
  the paste's left edge remains).

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S05 / north / golden_hour_cinematic) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Global Realtors /
  Scroll to begin your story.); Next card = scene 2 (The Sewing Machine /
  A flashback in lamplight); loader-sub = THE DAUGHTER'S PROMISE.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  s5 daughter's shawl/hands below the paste bottom edge; s3 paste sits
  centre-right of the laptop screen.
