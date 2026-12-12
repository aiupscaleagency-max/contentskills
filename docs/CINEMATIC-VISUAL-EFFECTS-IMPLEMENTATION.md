# Cinematic Visual Effects — implementation requirements

Extend the existing cinematic-launch skill and renderer; audit existing effects before adding any. This specification is not a claim of implemented effects. P0 remains EstateAI and CEO with ADHD content production.

## Effect packs
- Architectural: blueprint line drawing, sectional reveal, wireframe-to-solid transition on the same geometry, material sweep, exploded floors, camera orbit, daylight-to-dusk, photorealistic lighting. Use actual model geometry when available; label conceptual approximations.
- Software: floating real UI panels, exploded dashboard, perspective/isometric camera, animated data curves, luminous agent connections, glass surfaces, cursor-guided feature reveal. Use authorized screenshots or actual components with synthetic demo data.
- Cinematic: selective bloom, depth of field, particles, light trails, smooth camera paths, typography, transitions and sound synchronization. Reuse existing Three.js effects and compatible postprocessing; reference https://threejs.org/manual/pages/how-to-use-post-processing.html.
- Character: Max visual consistency, locale-specific captions and voice, subtle camera and background motion; do not delay pilot production for new avatar tooling.

## Implementation
Inspect existing theme/piece/shader contracts and implement missing effects as registered reusable pieces with parameter schemas, previews, deterministic timeline timing and brand tokens. Keep shared scene definitions independent of renderer. Provide a video adapter and a separate live web adapter where appropriate; do not embed the entire video pipeline into production apps. For live UI prefer CSS transforms for panels and use WebGL only where beneficial. Respect reduced motion, accessibility, mobile layouts, resource disposal and adaptive quality. No new paid calls without approval. Use existing tools and CLI adapters first.

## Acceptance
Render short architectural and software demos in the existing pipeline; inspect actual frames and verify timing, readability and no regressions. Provide a live interactive demo for web effects with mobile fallback, benchmark frame times and memory against baseline, and test reduced motion. Register effects in the existing catalog and expose through MCP using its established conventions. Keep existing main and local production data untouched until tests and review. Document unavailable assets and hardware limitations. Do not mark any effect complete before runtime verification.
