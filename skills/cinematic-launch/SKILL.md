---
name: cinematic-launch
description: Produce original cinematic product-launch videos, portfolio showcases and software demonstrations with the existing ContentSkills pipeline. Use for 3D-led launch films, cinematic teasers, app walkthroughs and reference-inspired visual styles, without replacing the renderer or duplicating existing functionality.
argument-hint: "[studio/brand] [product] [reference video or brief]"
---

# Cinematic launch — AI Upscale workflow

This is an orchestration playbook **over the existing ContentSkills engine**, not a second video renderer. Reuse `make-video`, `reverse-engineer`, `quality-check`, `reference`, existing themes/pieces/shaders, user approval, and the MCP tools. Never invent a render result, a supported resolution or an available voice.

## 0. Determine the studio context

Before writing or changing content, establish the **intended brand/studio** (for example AI Upscale Agency, EstateAI or CEO with ADHD), the product, audience, platform, language and call to action. If no studio is selected, keep the brief explicit in this project and do not silently reuse the current account's global brand profile.

**Important until native multi-studio support exists:** The current ContentSkills brand brief, settings, style profile and brand workspace are scoped by *user*, not by studio. Do not overwrite any global profile or use another brand's assets just because both are under the same user. A project slug is only a naming convention, **not data isolation**. For strict separation use different ContentSkills instances, each with its own `CONTENTSKILLS_DATA` and free WEB/API/MCP/PREVIEW ports; do not point two processes at one PGlite data directory. Never expose a local MCP endpoint to the public Internet without proper authentication and authorization.

For EstateAI and CEO with ADHD, the **same approved Max character identity** may be reused through explicitly shared, licensed reference assets, with distinct voice/language and studio-specific scripts:
- EstateAI: Swedish (`sv-SE`), housing/real-estate messaging and EstateAI brand kit.
- CEO with ADHD: English (`en` or specified locale), education/creator messaging and separate brand kit.
- Voice references are NOT voice-cloning permission. Do not clone or impersonate Dr Lagom or another person's voice. The new Max voice must be original or appropriately authorized. A language-specific voice must be auditioned and approved; verify actual provider support.

When/if native multi-studio storage is added, resolve the explicit `studioId` and membership for **every** read/write rather than relying on a global account default.

## 1. Assemble a cinematic creative brief

Collect or infer only what the user has supplied:
- brand/studio, intended viewers and CTA; product claims verified against the actual app;
- narrative (problem -> reveal -> value -> proof -> CTA), desired duration and distribution channels;
- language, narrator, captions, approved character assets and legal music/media rights;
- a visual reference (optional); preferred visual style and approved colors/fonts;
- budget ceiling: local rendering preferred; third-party video, voice or image API calls require permission and a clear price estimate.

Use `contentskills_get_settings` only to understand the current configuration; do not assume it applies to another brand. Use `contentskills_get_brand_brief` with the same caveat.

## 2. Analyze the reference before designing

If a reference video is available, follow `reverse-engineer`. Read actual frames, transitions, cuts and audio, not only the social post's title or text. For public URLs, use the existing `style` job with URL where supported; if a platform blocks retrieval, request the downloaded video instead of claiming it was analyzed. Measure pacing and transcribe if available.

Record: first-three-second hook, scene beat list, color/typography palette, audio structure, motion and camera notes, and what the existing library can/cannot reproduce. Reproduce **production principles**, not a third-party logo, identifiable voice or copyrighted assets.

## 3. Reuse the current engine

Before building a new effect, inspect:
1. `contentskills_list_themes` and `contentskills_list_library_items`, particularly `futuristic`, `minimal`, `glass`, `shared`, Three.js and scenes.
2. `contentskills_list_templates` and `contentskills_get_skill {id:"make-video"}`.
3. Built-in 3D and cinematic parts such as `plasma-orb`, `warp-tunnel`, `particle-morph`, `data-core` and `event-horizon` **only after validating their available catalog references**.

Reuse the existing frame-accurate browser/FFmpeg pipeline, effects, transitions and sound. Create a custom theme/piece/shader with the supported theme tools only for a demonstrated gap. A second renderer (Remotion/Blender/etc.) is **optional**, to be introduced through an adapter and automated tests only if a required scene is impossible or demonstrably worse in the current pipeline.

Capture real interfaces or use user-provided product screenshots; avoid fabricated feature demonstrations. Preserve readable UI, especially for sales and portfolio reference videos.

## 4. Storyboard and approval

Use `contentskills_create_project` / `contentskills_save_storyboard` with a clear, unique project name. Draft one scene per meaningful beat and specify:
- duration, narration, visual candidate(s), effects, typography, transition and SFX;
- an actual proof or UI shot when claims are made;
- brand-specific CTA, logo and rights-cleared ending;
- approved locale and voice assignment.

Keep scenes editable, and render preview frames via `contentskills_start_job` (`kind:"frames"`, `mode:"scenes"`). Send the review URL. **Only the human approves the storyboard**; do not approve through an agent or skip the existing gate.

## 5. Produce and quality-check

After human approval, run the existing `make` job, inspect its outputs, use `quality-check` (QA report + contact sheet) and correct defects by revision/patch rather than recreating the whole project. Verify: exact runtime, no black/frozen frames, correct captions and localization, intelligible legal voice, audio peaks/loudness, UI readability, brand consistency, legible CTA, accurate statements and complete deliverables.

The current documented default video output is **1080x1920 vertical**. Treat 16:9, 1:1, 4K and horizontal camera layouts as **capabilities to test and implement**, not guaranteed current exports. Derive alternate versions from a master composition only when the engine's behavior is verified; do not stretch a vertical result into a horizontal deliverable.

## 6. Reuse across content channels

For each approved film, keep the creative brief, script, source assets, voice consent, storyboard revision, visual references, reusable pieces, render settings and QA evidence together. Derive adaptations (social teasers, explainers, demo walkthroughs, portfolio reels, localization) without mixing brand-private content or credentials.

The AI Upscale Agency portfolio may reference approved work made for its own brands. Materials from a customer-specific studio require that customer's permission and appropriate commercial rights.

## 7. Definition of done

- An original film is **actually rendered** and reviewed in ContentSkills, not just planned.
- The intended brand, language and voice are correct.
- Output format/resolution is tested rather than assumed.
- Existing projects, themes, data and MCP connections remain intact.
- Paid calls were approved and their cost recorded.
- The final project remains editable and traceable to its source assets.
- Any missing capability is documented as a scoped engineering task, not hidden behind a placeholder.

Do not modify, restart or reconfigure OpenMausBot, its workspaces, the existing `localhost:8799` service, or local data folders while performing this creative workflow.
