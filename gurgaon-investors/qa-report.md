# QA report — Gurgaon Investors · S02 From Struggle to Dream (C06, wave 1)

Client: Gurgaon Investors, Gurgaon, Haryana · phone +91 98105 60862 ·
story S02, cast north, style soft_morning_pastel, headline H4, group S02-north-soft_morning_pastel-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Home Is Where / Gurgaon Investors Takes You", loader-sub
  "FROM STRUGGLE TO DREAM". Nameboard "Gurgaon / Investors" composited on the
  s6 tan wooden board (Liberation Sans Bold, dark, 22 px, rect 864,356,112,178);
  verified clean at full size and readable at 390 px phone check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [x] **PASS — Same people recognisable across scenes.** The young man (navy
  hoodie), father (glasses, navy blazer) and mother (green saree) match the
  per-client character sheet in s1/s2 and the shared s3–s6; the boy in s1/s2
  is the same person at ages 9 and 16. Hands and faces clean; no extra fingers
  or distorted hands visible.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The s2 laptop screen is blank.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S02 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S02 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919810560862 and wa.me/919810560862 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919810560862, displayPhone
  +91 98105 60862).
- [x] **PASS — Hero weight within target.** 458 KB total (s1 62 KB, s2 64 KB,
  s3 83 KB, s4 124 KB, s5 67 KB, s6 69 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 window → laptop: clean — the paste sits inside the centred window;
  the best 1→2 transition in this batch.
- 2→3 laptop → laptop: clean — the paste sits inside the laptop screen.
- 3→4 laptop → gate arch: clean — the paste sits inside the laptop screen.
- 4→5 gate arch → palm: clean in stills — the paste sits inside the gate arch;
  the comp5 portal is a palm/forearm holding the nested scene (pre-existing
  shared-group defect, see below).
- 5→6 palm → doorway: clean — the paste sits inside the palm-held frame;
  nameboard visible inside the nested scene.

## Images

Generated 3 total, used 3 (character sheet + s1 + s2). Wasted 0.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S02 / north / soft_morning_pastel) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Home Is Where / Gurgaon Investors Takes You /
  Scroll to begin your story.); Next card = scene 2 (First Result /
  A message that changed everything); loader-sub = FROM STRUGGLE TO DREAM.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
- S02 scene 2 portal: the playbook's phone screen was substituted with a laptop
  screen per the task rule (never a phone for scene 1); the S02 s2 portal in
  the playbook is a phone — here it is a laptop, per the same rule.
- Pre-existing shared-group defects carried over (logged in the group file):
  s5 palm portal renders as a palm/forearm holding the nested scene.
