# QA report — Guruji Properties · S08 The Weekend Escape (C06, wave 1)

Client: Guruji Properties, Gurgaon, Haryana · phone +91 88003 91191 ·
story S08, cast north, style soft_morning_pastel, headline H3, group S08-north-soft_morning_pastel-g2.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Every Dream Needs / a Home. Guruji Properties", loader-sub
  "THE WEEKEND ESCAPE". Nameboard "Guruji / Properties" composited on the s6
  wooden board on a stand (Liberation Sans Bold, dark, 21 px, rect
  850,324,120,122); verified clean at full size and readable at 390 px phone
  check, though 21 px is small — just above the 18 px floor.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable in s1/s2; shared scenes drift.**
  Father (beige linen shirt), mother (rust-orange kurta), son (navy t-shirt)
  and daughter (yellow dress, two braids) match the per-client character sheet
  in s1/s2. The shared s3–s6 show the same family in different clothes (grey
  cardigan / pink) and a slightly different look — pre-existing shared-group
  character drift, inherent to the shared-scenes model; the faces are
  recognisably the same people. Hands and faces clean; no extra fingers or
  distorted hands visible.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S08 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S08 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+918800391191 and wa.me/918800391191 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 918800391191, displayPhone
  +91 88003 91191).
- [x] **PASS — Hero weight within target.** 666 KB total (s1 79 KB, s2 88 KB,
  s3 124 KB, s4 129 KB, s5 114 KB, s6 149 KB — all ≤150 KB); 6 × 1024×1024
  webp; story-ring.js parses (`node --check` OK). All 5 PIL composites
  pixel-diff 0 in the inner paste region. NOTE: s6 is 149,460 bytes — just
  under the 150 KB cap; the ring builder auto-lowered s3/s4 to q76 and s6 to
  q70 to fit. s6 at q70 is visibly softer than the other scenes but still
  clean.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 windshield → side-view mirror: clean — the paste sits inside the rear
  window.
- 2→3 side-view mirror → plot gate: clean — the paste sits inside the mirror
  glass; the mirror is right-of-centre in s2, so the paste extends left of
  the mirror onto the car interior, but the interior is plain and the frame
  reads around it.
- 3→4 plot gate → marker board: clean — the paste sits inside the wooden
  gate.
- 4→5 marker board → telescope: clean — the paste sits inside the marker
  board.
- 5→6 telescope → bonfire: clean — the paste sits inside the telescope
  eyepiece; nameboard visible inside the nested scene.

## Images

Generated 3 total, used 3 (character sheet + s1 + s2). Wasted 0.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S08 / north / soft_morning_pastel) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Every Dream Needs / a Home. Guruji Properties
  / Scroll to begin your story.); Next card = scene 2 (The Highway Opens /
  Green fields ahead); loader-sub = THE WEEKEND ESCAPE.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- Pre-existing shared-group defects carried over (logged in the group file):
  s2 mirror off-centre (~58–94%) → 2→3 visible rectangle.
