# QA report — Gurgaon Galaxy India Realtech · S10 The Growing Family (C06, wave 1)

Client: Gurgaon Galaxy India Realtech, Gurgaon, Haryana · phone +91 90903 85050 ·
story S10, cast north, style soft_morning_pastel, headline H3, group S10-north-soft_morning_pastel-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [~] **PARTIAL — Client name exact in headline and loader; nameboard BLANK
  BY DESIGN.** Headline "Every Dream Needs / a Home. Gurgaon Galaxy India
  Realtech", loader-sub "THE GROWING FAMILY". The s6 nameboard was LEFT BLANK:
  the shared s6 grey board through the window is ~100×100 px at 1024, far too
  small for the 29-character name at a legible font. Wordmark-only fallback,
  decided before generation (see manifest/nameboards.json). Logged in
  `rollout/phase3/C06/needs_review.csv`. The headline, loader and wordmark
  still carry the name exactly.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same couple recognisable in s1/s2; shared scenes drift.**
  Husband (navy hoodie) and wife (yellow dress, pregnant) match the
  per-client character sheet in s1/s2. The shared s3–s6 show the same couple
  in different clothes (light-blue sweater / pink sari) and a slightly
  different look — pre-existing shared-group character drift, inherent to the
  shared-scenes model; the faces are recognisably the same people. Hands and
  faces clean; no extra fingers or distorted hands visible. NOTE: the character
  sheet itself came back as a 1920×1280 triptych, so the centre-crop to square
  cuts the outer panels' faces at the sheet's edges; the centre panel (the
  actual couple portrait) is intact and s1/s2 match it. The sheet is a workdir
  reference only and never ships to the site.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the wordmark. The s1 ultrasound frame is a plain grey image
  with no numbers.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S10 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S10 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919090385050 and wa.me/919090385050 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919090385050, displayPhone
  +91 90903 85050).
- [x] **PASS — Hero weight within target.** 452 KB total (s1 67 KB, s2 67 KB,
  s3 71 KB, s4 88 KB, s5 74 KB, s6 95 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 ultrasound frame → window: clean — the paste sits inside the framed
  photo.
- 2→3 window → sample-flat door: clean in stills — the paste sits inside the
  window; the window is right-of-centre in s2, so the paste extends left of
  the window onto the wall, but the wall is plain and the frame reads around
  it.
- 3→4 door → tablet: clean — the paste sits inside the sample-flat doorway.
- 4→5 tablet → nursery doorway: clean — the paste sits inside the tablet
  screen.
- 5→6 nursery doorway → nursery: clean — the paste sits inside the doorway;
  the grey nameboard in the nested scene is blank (by design, see above).

## Images

Generated 3 total, used 3 (character sheet + s1 + s2). Wasted 0.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S10 / north / soft_morning_pastel) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Every Dream Needs / a Home. Gurgaon Galaxy
  India Realtech / Scroll to begin your story.); Next card = scene 2
  (The Squeezed Crib / No room to grow); loader-sub = THE GROWING FAMILY.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  portal door frames slightly narrower than the 50% paste (soft feathered
  rectangle edge in stills); S10 all groups.
