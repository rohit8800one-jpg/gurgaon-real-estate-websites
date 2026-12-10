# QA report — Global Realtors · S08 The Weekend Escape (C06, wave 1)

Client: Global Realtors, Gurgaon, Haryana · phone +91 99115 75488 ·
story S08, cast north, style soft_morning_pastel, headline H1, group S08-north-soft_morning_pastel-g1.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.**
  Headline "Find Your Dream Home / with Global Realtors", loader-sub
  "THE WEEKEND ESCAPE". Nameboard "Global / Realtors" composited on the s6
  wooden board (Liberation Sans Bold, dark, 25 px, rect 826,306,116,120);
  verified clean at full size and readable at 390 px phone check.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path,
  so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** s1/s2 family
  matches the per-client character sheet (father cream sweater, mother lavender
  salwar-kurta, son sky-blue sweater, daughter peach frock); shared s3–s6 use
  the same group family. Faces vary slightly scene to scene, as in every
  sample. Hands and faces clean in all used images. Children only in wholesome
  everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible AI text anywhere; the only text in
  the scenes is the composited nameboard. The paper the father holds in s6 is
  blank; the s1/s2 road and mirror contain no readable words.
- [x] **PASS — Ritual neutral.** No ritual/iconography in S08 scenes.
- [x] **PASS — No returns/appreciation claims anywhere** (S08 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+919911575488 and wa.me/919911575488 links present in the call card,
  visit card, footer and SITE_CONFIG (wa/tel 919911575488, displayPhone
  +91 99115 75488).
- [x] **PASS — Hero weight within target.** 690 KB total (s1 82 KB, s2 99 KB,
  s3 122 KB, s4 132 KB, s5 127 KB, s6 144 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js parses (`node --check` OK). All 5 PIL composites pixel-diff 0
  in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (honest) — still-image review only, no live render

- 1→2 windshield → mirror: reads as a dive through the windshield; paste sits
  on the road view. All four faces clear of the paste in the final composite
  (verified by side-by-side comparison of the two s1 versions).
- 2→3 mirror → gate: **VISIBLE RECTANGLE.** Both s2 versions put the mirror
  off-centre (glass ~58–94% of frame width), so the paste extends left of the
  mirror onto the car interior. One regen used; second version kept as the
  better of the two. The engine feather/crossfade may hide it in motion — live
  scroll check needed.
- 3→4 gate → marker board: clean — the paste sits inside the wooden gate.
- 4→5 marker board → bonfire/telescope: clean — the paste sits inside the
  arched telescope frame; family at the edges, faces clear.
- 5→6 telescope → tree: clean — the paste sits inside the frame; nameboard
  visible with the client name.

## Images

Generated 5 total, used 3 (character sheet + s1 + s2). Wasted 2, kept in
`~/workspace/dive-story-rollout/rollout/phase3/C06/global-realtors/raw/`:
- s1-v1 — side-window portal instead of the windshield; father's face
  half-cropped at the left frame edge. Superseded by s1-v2 (true windshield,
  father whole). Side-by-side composite comparison done before choosing v2.
- s2-v1 — mirror rendered at the far right edge; paste would have floated over
  the interior. Superseded by s2-v2 (larger centred-ish mirror, still
  off-centre — see defect above).

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S08 / north / soft_morning_pastel) and 6 scenes
  added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Global Realtors /
  Scroll to begin your story.); Next card = scene 2 (The Highway Opens /
  Green fields ahead); loader-sub = THE WEEKEND ESCAPE.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical with its comment.
- Shared files untouched: story-engine.js / story-style.css already present in
  the Gurgaon repo root with md5 matching the dive-story-samples copies.
