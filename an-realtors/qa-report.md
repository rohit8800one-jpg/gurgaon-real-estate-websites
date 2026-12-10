# QA report — An Realtors (pilot, story S03 · Newlyweds' First Key)

- Client: An Realtors, Gurgaon, Haryana — phone +91 99119 69899
- Story S03, cast north, style golden_hour_cinematic, headline H1
- Images: generated 10, used 6, wasted 4 (v1 of s1, s2, s4, s5 — regenerated once each;
  faces/hands crossed the central 50% paste zone and were sliced in the first composite pass)
- Hero weight: 489 KB total (s1 93.9, s2 88.2, s3 91.1, s4 79.6, s5 84.2, s6 52.0 KB),
  all 1024×1024 webp, each ≤ 150 KB
- Composite: `composite.py` pixel-diff = 0 in the inner paste region for all 5 composites
- `node --check story-ring.js`: OK; story-ring.js embeds s1–s6 at 1024px

## Playbook §10 QA gate

- [x] Client name spelled exactly as `client_display_name` in headline, loader, and on the nameboard — PASS.
  "An Realtors" 18× in index.html; headline "Find Your Dream Home / with An Realtors";
  loader "AN REALTORS / NEWLYWEDS' FIRST KEY". (No nameboard compositing: the s6 nameboard
  is blank by design, per the no-AI-text rule; no logo was supplied to composite.)
- [x] Real logo composited (or `NEEDS_LOGO` logged); correct aspect ratio; legible at mobile size — PASS WITH NOTE.
  `NEEDS_LOGO`: clients.csv has no logo_path for this client, so the site keeps its existing
  text wordmark (AN / REALTORS). No logo invented or composited.
- [ ] Seam test: scroll slowly through all 5 transitions on desktop and mobile, no visible rectangle, jump or colour pop — NOT VERIFIED LIVE.
  Static check PASS: all 5 composited scenes viewed; no face/hand slicing, no seam rectangle
  visible in the paste zone; paste is pixel-exact (diff 0). A live scroll/render check by the
  coordinator is still needed before this box can be ticked.
- [x] Same person recognisable across scenes; hands and faces clean — PASS.
  Same couple (pastel kurta / pink salwar kameez) in all 6 scenes. Minor note: in comp1 the
  husband's outer hand holding a pencil is slightly clipped where it meets the nested frame's
  bottom edge; it reads as resting on the portal edge.
- [x] No stray AI text anywhere in the images — PASS. No legible text, logos or watermarks in
  any scene. (s3's master-plan board is unlegible floor-plan linework; s1's wall calendar is illegible.)
- [x] Ritual/iconography matches `ritual` (neutral) — PASS. Only a lit lamp and sweets (s5);
  no religious iconography.
- [x] No returns/appreciation claims anywhere — PASS. None in text or images.
- [x] Footer disclaimer present; RERA shown only if provided — PASS. Footer contains
  "Visuals are representative."; no RERA number anywhere (none supplied).
- [x] Call and WhatsApp buttons work with the right number — PASS (markup verified:
  tel:+919911969899 and wa.me/919911969899 throughout; not live-dialled from this VM).
- [x] Hero asset weight within target — PASS. 489 KB total ≤ 1.2 MB; every scene ≤ 150 KB.
- [ ] Reduced-motion and no-WebGL fallbacks work — NOT VERIFIED LIVE. The shared
  `story-engine.js` / `story-style.css` are untouched (md5-verified identical to the samples),
  and the hero-fallback markup is present, but no live render was run in this session.
  Needs the coordinator's render check.

## Files

- Work dir: `~/workspace/dive-story-rollout/pilot/an-realtors/` (raw/ generations + comps,
  `index-backup.html`, `edit_site.py`)
- Deploy dir: `~/workspace/gh-deploy/gurgaon-real-estate-websites/an-realtors/`
  (`index.html`, `s1..s6.webp`, `story-ring.js`, `story.json`, this report)
- Shared files untouched: `story-engine.js`, `story-style.css` (md5 match the samples).
- NOT pushed — coordinator pushes.
