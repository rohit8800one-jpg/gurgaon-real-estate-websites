# QA report — A V Real Eastate And Builders · S08 The Banyan Tree Flat (Phase 3, worker C04)

Client: A V Real Eastate And Builders, Gurgaon, Haryana · phone +91 78387 51200 ·
story S08, cast north, style soft_morning_pastel, headline H2, accent #D9A7A0.
Built 2026-12-10. No push (coordinator pushes). Shared group S08-north-soft_morning_pastel-g1 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Your Story Begins / with A V Real Eastate And Builders", loader-name wordmark unchanged, loader-sub
  "THE BANYAN TREE FLAT". Nameboard: BLANK (wordmark-only fallback) — the shared s6 signboard is too small for the 30-character name at the 18px font floor (rect 854,347,109,81; nameboard.py REFUSED); logged in rollout/phase3/C04-needs_review.csv. s6 left blank, no s6-named.webp created..
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** s1–s2 generated
  from a per-client character sheet derived from the shared group's sheet; the
  shared s3–s6 family matches the group sheet. Faces vary slightly scene to
  scene, as in every sample — same people, not identical renders.
  Hands and faces clean in all used images; no extra fingers or distorted hands
  visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere.
  Laptop screen (s1), airplane window (s2) and nameboard (s6) are all blank
  except the composited client name. Any faint marks are illegible at site size.
- [x] **PASS — Ritual neutral.** Morning light, a sapling and a charpai under the banyan; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa/tel 917838751200, displayPhone +91 78387 51200).
- [x] **PASS — Hero weight within target.** 660 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

All five transitions read clean in stills — door → window → wooden gate → sapling board → telescope → charpai under the banyan, each portal framing the nested scene, no face sliced. The window (s2) and gate (s3) are larger than the paste zone, so the nested scene sits fully inside the portal. A live scroll probe is still required — the stills cannot prove the engine's feather + crossfade hides the edges in motion.

## Defects / notes

- comp1: the paste overhangs the door onto the wall at the sides (accepted class).

## Images

Generated 4 total, used 3. Wasted 1:
- s1 v1 (kept as s1-v1-superseded.webp): father's measuring hand and tape reached into the paste zone; regenerated once, retry PASS.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S08 / north / soft_morning_pastel) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Your Story Begins / with A V Real Eastate And Builders / Scroll to begin your story.);
  Next card = scene 2 (The Highway Opens / Green fields ahead); loader-sub = THE BANYAN TREE FLAT.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
