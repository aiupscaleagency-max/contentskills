# AI Upscale ContentSkills — architecture audit (2026-12-12)

Status: **technical analysis and proposed architecture**, not a claim that the features below have been implemented. Existing `main`, Mac installation, ContentSkills data and OpenMausBot are left unchanged.

## Verified baseline in this fork

- `packages/local/src/index.ts` runs API, MCP, preview and worker in one process with PGlite and object storage under `CONTENTSKILLS_DATA` (default `.data`). Four ports are configurable through `WEB_PORT`, `API_PORT`, `MCP_PORT`, `PREVIEW_PORT`.
- `packages/db/src/schema.ts`, `packages/api/src/services/settings.service.ts` and `packages/api/src/services/studio.service.ts` scope brand brief, style profiles, settings and brand files by **user**. `projects` are individual videos; there is no studio/team/organization entity or `studio_id` in the checked schema.
- `packages/api/src/services/project.service.ts` and `packages/mcp-server/src/tools/` provide project review, approval, pieces, themes and rendering via existing tools.
- `pipeline/combine.mjs`, `pipeline/browser.mjs`, `library/themes/futuristic/three/`, `packages/engine/vendor/timeline.js` implement an existing browser/Three.js/FFmpeg cinema-capable pipeline, including shaders and transitions. Do not fork it for each brand.
- `skills/reverse-engineer/SKILL.md`, `skills/make-video/SKILL.md`, `skills/quality-check/SKILL.md` already implement reference analysis, making, review and QA. This branch adds a lightweight cinematic-launch orchestration skill over those components.
- The documented default output is 1080x1920 vertical. 16:9 / 1:1 / 4K require focused format/quality tests and likely per-theme layout and safe-zone work before being advertised.
- `pipeline/voice.py` currently hardcodes English US phonemization for the free Kokoro path. Do **not** label Swedish Kokoro as working without adding and testing a Swedish-capable TTS backend. Recorded human audio is supported; ElevenLabs is an external paid option with an approved original voice and appropriate language support.

## Main architectural gap: multiple studios

A studio is **not** a video project. Proposed data model:

- `organizations` / `organization_memberships`: identity, roles, authorized collaborators.
- `studios`: owner organization, slug, display name, language default, type, content policy, brand brief and status.
- `studio_memberships`: permissions per studio (owner, editor, viewer, agent).
- `studio_brand_profiles`: palette, typography, logos, channels, content pillars, CTA and platform configurations.
- `studio_assets`: immutable media objects scoped to studio, with version and licence metadata.
- `shared_assets` + `studio_asset_grants`: explicitly authorized shared assets such as the Max character, master animation templates and safe generic effects.
- `studio_voices`: voice reference/voice-provider identifier, consent/licence, locale and per-studio configuration. Store secrets separately using the existing secure secret facilities.
- `projects.studio_id`, `brand_files.studio_id`, `themes.studio_id`, `jobs.studio_id` where applicable. Add indexes, unique constraints and tenant-scoped authorization at every API/MCP/read/write path, not just UI filters.

Maintain the existing `user_id` or `owner_id` for accountable actors; a separate `studio_id` resolves content ownership. Migration: make a default studio for every existing user, backfill the old projects/files/styles, add foreign keys, verify counts and hashes, then switch reads/writes. Preserve approvals, history, URLs and downloaded videos. Test cross-studio isolation with actual database requests and MCP calls. No destructive migration without a verified backup and rollback.

## One engine, many isolated studios

**Target**: one local/server installation, one render engine and one MCP gateway with explicit `studioId` per request; studio selector in UI; job queue partitions by studio; separate storage prefixes for every studio. Keep engine-level catalog, default effects and generic skills centrally maintained. Asset sharing requires grants. Never rely on naming conventions or post-render folders as a security boundary.

**Interim**: distinct instances can provide strict local separation, but require distinct `CONTENTSKILLS_DATA`, all four ports and independent run/pipeline scratch directories. Merely specifying distinct ports and data directories is **not sufficient**: `packages/local/src/index.ts` otherwise defaults `PIPELINE_DIR` to the same checkout's `.pipeline`, and setting a custom pipeline path disables automatic `syncPipeline`; the alternate must be properly populated with the pipeline and `.tools` dependencies. Best interim option: distinct checked-out directories or carefully managed independent pipeline roots. Do not run two PGlite processes against the same directory.

## Shared character, independent brands

A shared `character:max:v1` asset belongs in an approved shared library with references, model/rig settings, look bible, consent and licence. It should have **no implicit global voice**.

- `estateai`: `character=max:v1`, Swedish language `sv-SE`, Swedish-created/authorized voice profile, EstateAI messaging and identity.
- `ceo-with-adhd`: `character=max:v1`, English `en`, English-created/authorized voice profile, educational brand messaging and identity.

Lock identity images, distinguishing features, colors and overall character performance across both; locale-specific lip-sync, timing, captions, vocabulary, voice and onscreen branding are independently configured. Do not imitate Dr Lagom's identity or clone his voice. The reported `/workspace/marketing/avatar-max/` folder and `ROSTANALYS.md` are NOT in the inspected repository and have not been independently verified. Do not publish those private reference assets or secret API keys to this public fork.

## Cinematic Engine integration

Use `skills/cinematic-launch/SKILL.md` as a compositional director. Supported stages: brand scope -> reference inspection -> storyboard -> 3D/UI scene selection -> user approval -> rendering -> QA -> derived deliverables. Reuse existing shader, Three.js, effects, templates, preview and voice pipelines. Add missing technical capabilities only after reproducible gap tests.

Potential additional adapters (only after comparing output, performance and maintenance):
1. Scriptable software-demo capture (Playwright or similar) tied to authorized test environments.
2. 16:9 / 1:1 / 4K compositions with explicit resolution, layout rules, font scaling and QA.
3. Blender or Remotion export/asset adapter for a shot that the existing renderer cannot make.
4. Avatar character rig and locale-specific lip-sync adapter.
5. Studio-based publishing and permissions.

## TREG and OpenMausBot

TREG is primarily a tool/credential/call gateway, **not an LLM inference provider**. According to the project's published README and usage guide, team-owned keys/tools are not metered against TREG credits, while hosted catalog calls using TREG's provider credentials consume balance; a new team receives an initial $1 credit, which is not an unlimited free tier. Provider bills or server hosting costs may still apply.

Test TREG through an optional isolated adapter, beginning with read-only operations and a spend cap. Do not automatically upload environment files or credentials; do not install a global TLS interception/proxy without user consent. OpenMausBot can discover ContentSkills through its existing loopback MCP endpoint **if** its host environment can reach the same localhost; check transport, tool enumeration, authorization and read-only workflow before enabling writes. Leave the reported running OpenMausBot service on port 8799 and its existing config untouched.

## Release gates before production merge

1. Confirm backup and check that Grok's latest local changes are committed and cleanly reconciled against this branch.
2. Regenerate catalog: `npm run library:build`; check that `contentskills_get_skill {id:"cinematic-launch"}` is actually exposed.
3. Run `npm run typecheck`, `npm test`, `npm run build` on a clean checkout.
4. Run local `npm run smoke` using an isolated data directory with fresh ports. Verify existing MCP connections and tools still work.
5. Produce one approved EstateAI Swedish test video and one CEO with ADHD English test video **using the same authorized Max visual identity**; verify the voices, character consistency and isolation. Do not claim this is complete before the assets and voice rights are confirmed.
6. Verify all new features before enabling automatic jobs, multi-format exports and paid third-party connectors.

## Planning decisions to make later

Choose the multi-studio rollout path (native tenant model vs interim isolated instances), the Max voice provider and language coverage, the initial three brand studios to migrate, the first cinematic demo brief, and whether TREG should be integrated at all given existing global MCP connections.
