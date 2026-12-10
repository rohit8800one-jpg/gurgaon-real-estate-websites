# QA report — Gupta Associates · S11 First Salary, First Flat (C06, wave 1)

Client: Gupta Associates, Gurgaon, Haryana · phone +91 99969 92393 ·
story S11, cast north, style fresh_monsoon, headline H3, group S11-north-fresh_monsoon-g2.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Every Dream Needs / a Home. Gupta Associates", loader-sub
  "FIRST SALARY, FIRST FLAT". Nameboard "Gupta / Associates" composited on the
  s6 tan cork board (Liberation Sans Bold, dark, 27 px, rect 672,112,166,126);
  verified clean at full size and readable at 390 px phone check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [x] **PASS — Same people recognisable across scenes.** Protagonist (round
  glasses, navy rain jacket), woman friend (maroon top, long wavy hair) and man
  friend (short beard, brown jacket) match the per-client character sheet in
  s1/s2 and the shared s3–s6. Hands and faces clean; no extra fingers or
  distorted hands visible.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The s2 sticky notes are illegible
  coloured squares, not words.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S11 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S11 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919996992393 and wa.me/919996992393 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919996992393, displayPhone
  +91 99969 92393).
- [x] **PASS — Hero weight within target.** 497 KB total (s1 85 KB, s2 76 KB,
  s3 85 KB, s4 74 KB, s5 108 KB, s6 83 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 laptop → window: clean — the paste sits inside the laptop screen.
- 2→3 window → mirror: clean in stills — the paste sits inside the window;
  the window is right-of-centre in s2v2, so the paste extends left of the
  window onto the wall, but the wall is plain and the frame reads around it.
- 3→4 mirror → laptop: clean — the paste sits inside the show-flat mirror.
- 4→5 laptop → front door: clean — the paste sits inside the laptop screen.
- 5→6 front door → housewarming: clean — the paste sits inside the doorway;
  nameboard visible inside the nested scene.

## Images

Generated 4 total, used 3 (character sheet + s1 + s2). Wasted 1, kept in
`~/workspace/dive-story-rollout/rollout/phase3/C06/gupta-associates/raw/`:
- s2-v1 — window rendered right-of-centre with the friends crowded at the
  edges. Superseded by s2-v2 (window slightly more central, frame visible on
  all sides; the right-of-centre geometry persists but the composite reads
  clean).

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S11 / north / fresh_monsoon) and 6 scenes added.
  Parses cleanly.
- Hero initial text = chapter 1 (Every Dream Needs / a Home. Gupta Associates /
  Scroll to begin your story.); Next card = scene 2 (The Shared Room /
  Roommates, chaos, no space); loader-sub = FIRST SALARY, FIRST FLAT.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- S11 scene 1 portal: the playbook's phone screen was substituted with a laptop
  screen per the task rule (never a phone for scene 1).
- Pre-existing shared-group defects carried over (logged in the group file):
  comp4 desk looks wet/outdoor-ish and the portal reads as a framed picture,
  not a screen; comp5 keys not clearly visible.
