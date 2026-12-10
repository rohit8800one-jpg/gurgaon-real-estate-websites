# QA report — Gupta & Gupta · S03 Newlyweds' First Key (C06, wave 1)

Client: Gupta & Gupta, Gurgaon, Haryana · phone +91 98719 19691 ·
story S03, cast north, style documentary_natural, headline H5, group S03-north-documentary_natural-g2.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [~] **PARTIAL — Client name exact in headline and loader; nameboard BLANK.**
  Headline "Step Into Your Future / with Gupta & Gupta", loader-sub
  "NEWLYWEDS' FIRST KEY". The s6 nameboard was LEFT BLANK (wordmark-only
  fallback): the shared s6 white window board is occluded by the wife's
  head/hair, which covers the board's lower-right; the first compositing
  attempt put line 2 ("Gupta") half behind her hair, so the blank was restored
  (`raw/s6-blank.webp` → `raw/s6.webp`), the client re-composited (pixel-diff
  0) and re-ringed. Logged in `rollout/phase3/C06/needs_review.csv`. The
  headline, loader and wordmark still carry the name exactly.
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
  sheet itself came back as a 1920×1280 triptych, so the centre-crop to square
  cuts the outer panels' faces at the sheet's edges; the centre panel (the
  actual couple portrait) is intact and s1/s2 match it. The sheet is a workdir
  reference only and never ships to the site.
- [x] **PASS — No stray AI text.** No legible AI text anywhere. The s1 sketch is
  a plain floor plan with no words.
- [x] **PASS — Ritual neutral.** Sweets + a lit lamp only; no religious
  iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (S03 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919871919691 and wa.me/919871919691 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919871919691, displayPhone
  +91 98719 19691).
- [x] **PASS — Hero weight within target.** 418 KB total (s1 84 KB, s2 66 KB,
  s3 67 KB, s4 72 KB, s5 74 KB, s6 65 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region (re-run after the blank restore).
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
  the nameboard in the nested scene is blank (see above).

## Images

Generated 4 total, used 3 (character sheet + s1 + s2). Wasted 1, kept in
`~/workspace/dive-story-rollout/rollout/phase3/C06/gupta-gupta-property-dealer/raw/`:
- s2-v1 — tablet rendered centre-right; the paste would have extended left of
  the tablet onto the desk. Superseded by s2-v2 (tablet more central, bezel on
  all four sides).
- Plus the superseded NAMED s6 (nameboard attempt "Gupta & / Gupta" at 66 px,
  line 2 half-hidden behind the wife's hair) — removed; the blank s6 is the
  used one. The nameboard attempt is documented here, not kept as a file.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S03 / north / documentary_natural) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Step Into Your Future / with Gupta & Gupta /
  Scroll to begin your story.); Next card = scene 2 (The Loan Desk /
  Holding hands, planning ahead); loader-sub = NEWLYWEDS' FIRST KEY.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  s3 pointing fingers enter the central 50% (covered by the paste in comp3);
  faces fully in the outer 15% bands.
