---
id: AI-01
title: AI Video Prompting and Character/Brand Consistency
domain: AI Video and Image Production
used_by: [Video Editor, Designer, Studio Producer, Script Writer]
tags: [ai video, veo, kling, runway, seedance, prompting, image to video, consistency, ai ads]
volatility: high
last_verified: 2026-12-01
---

# AI Video Prompting and Consistency

> **Volatility: VERY HIGH.** AI video models change monthly. Tool rankings and prices below are a snapshot as of 2026-12-01. The prompting craft lasts longer than any tool.

## Overview
AI video tools turn text, images or reference clips into short video shots (usually 5–15 seconds each). Professional results come from treating the AI as a camera crew: plan shots, control the first frame, describe camera and light precisely, and assemble many short clips in an editor. The biggest challenge is consistency (same character, product and look across shots).

## Tool landscape (snapshot, 2026-12-01)
| Tool | Reputation in 2026 comparisons | Notes |
|---|---|---|
| Google Veo 3.1 | Strong cinematic realism, native audio, considered the safe enterprise choice | Available via Gemini, Flow and API |
| Kling 3.0 (Kuaishou) | Best value, high leaderboard scores, free tier | Turbo variant (mid-2026) |
| Runway Gen-4.5 | Strong control tools (references, motion), good with people | Good for ad workflows and video-to-video |
| Seedance 2.0 (ByteDance) | Strong multimodal control, native audio | "Direct" a scene with references |
| Luma Ray 3 / Hailuo / Wan | Alternatives; Wan is open-source | Wan can run locally with a GPU |
| OpenAI Sora 2 | Multiple 2026 sources report it was discontinued/deprecated during 2026 | Do not build workflows on it. Verify status |
| HeyGen, Synthesia | Avatar / talking-presenter tools (different category) | See AI-03 (planned) |
No single model wins everything. Many teams test the same prompt across 2–3 models.

## Core principles
1. **Start from an image when identity matters.** If the shot features a specific person, product or brand, generate or design the first frame first, then animate it (image-to-video). Text-only prompts drift.
2. **One shot = one action.** Ask for one clear movement per clip. Complex multi-action prompts fail.
3. **Describe like a director.** Subject, action, setting, camera, lens, light, mood, style.
4. **Short clips, edited together.** Generate 5–8 second shots and cut them in an editor. Long generations drift.
5. **Iterate on purpose.** Change one thing at a time between generations so you learn what works.
6. **Disclose and comply.** Label AI content where platforms require it (Meta, TikTok and YouTube have AI-content labels). Never create misleading content about real people.

## Beginner fundamentals: the prompt formula
```
[Shot type + camera movement], [subject with key details], [action], [setting], [lighting], [mood/style], [technical: lens, fps feel, colour grade]
```
**Example**
> Medium close-up, slow dolly-in. A Sri Lankan man in his 30s wearing a navy work uniform and yellow hard hat smiles and gives a thumbs up. Dubai construction site at golden hour, cranes in the background. Warm natural sunlight, soft lens flare. Hopeful, cinematic, realistic. 35mm lens, shallow depth of field, natural colour grade.

## Camera vocabulary that works
- Shots: extreme close-up, close-up, medium, wide, establishing, over-the-shoulder, POV, top-down.
- Moves: static, slow push-in / dolly-in, pull-back, pan left/right, tilt up, orbit, tracking shot, handheld, crane up, drone fly-over.
- Light: golden hour, soft window light, overcast, neon, rim light, high-key studio, low-key dramatic.
- Style: photorealistic, documentary, commercial, Pixar-style 3D animation, anime, claymation, film grain.

## Intermediate techniques
- **Character sheet:** create one reference image of the character (front, side, three-quarter, expressions) and reuse it as reference for every shot. Keep the same text description word for word.
- **Product consistency:** use a clean product photo as the start frame or reference. Avoid prompts that make the product rotate fully (models invent the back side).
- **Start and end frames:** many tools allow first and last frame. Use it for controlled transitions and product reveals.
- **Negative instructions:** some tools support negative prompts. Otherwise phrase positively ("hands resting still on the table" rather than "no weird hands").
- **Audio:** Veo, Seedance and some others generate native audio and dialogue. For brand work, usually replace with a controlled VO and music in the edit.

## Advanced techniques
- **Shot list first:** write the script (CW-03), break it into shots, write one prompt per shot, generate 2–4 takes per shot, select the best.
- **Style lock:** keep a "style suffix" identical across all prompts (lighting + grade + lens + style words).
- **Upscale and finish:** upscale selected clips, add grain, colour-match in the editor so clips from different models feel like one film.
- **Lip-sync:** generate the talking shot, then use a lip-sync tool with the final VO, or use avatar tools for presenter content.
- **Cost control:** iterate at lower resolution or a cheaper/turbo model, then render the final at high quality.

## Professional workflow: AI ad production
1. Script and shot list approved.
2. Character and product reference images created and approved.
3. Prompt sheet: one prompt per shot plus the style suffix.
4. Generate 2–4 takes per shot.
5. Select, upscale, colour-match.
6. Edit with VO, music, captions, SFX (VE-01).
7. QC: hands, faces, text, logos, physics errors, brand accuracy.
8. Label as AI where required. Export (VE-02).

## Template: prompt sheet
| Shot | Duration | Start frame | Prompt | Style suffix | Model | Take chosen |
|---|---|---|---|---|---|---|

## Checklist
- [ ] Reference images for every recurring character and product
- [ ] One action per prompt
- [ ] Camera, light and style specified
- [ ] Same style suffix on every shot
- [ ] QC'd for hands, faces, text and logos
- [ ] AI label applied where required
- [ ] No real person's likeness used without consent

## Common mistakes
- Long, vague prompts asking for a whole story in one clip.
- Expecting readable text or exact logos from video models (add text and logos in the edit).
- Different description wording for the same character between shots.
- Mixing styles (one shot realistic, next one animated) unintentionally.
- Publishing AI clips with obvious errors (extra fingers, melting objects).

## Troubleshooting
| Problem | Fix |
|---|---|
| Character face changes | Use image reference, same seed or same character feature, keep description identical |
| Motion too wild | Ask for "slow", "subtle", "gentle" movement, shorter duration |
| Product looks wrong | Start from real product image, limit rotation |
| Scene ignores instructions | Simplify the prompt, put the most important element first |
| Looks "AI" and cheap | Add realistic lighting terms, film grain, natural grade, cut shorter |

## Professional recommendations
- Keep a prompt library of winning prompts per client and style.
- Re-test your main 2–3 tools every quarter; the leaderboard changes fast.
- For client work, keep a record of tool, prompt and date for each shot (useful for revisions and compliance).

## Tools and resources
- Google Veo / Flow, Kling, Runway, Seedance, Luma, Hailuo; image tools (Midjourney, Gemini/Imagen, GPT image, Flux) for start frames; Topaz or built-in upscalers; ElevenLabs for VO.

## Sources and references
- 2026 tool comparisons: Tech-Insider (Artificial Analysis leaderboard references), DEV Community comparisons, Picsart, Pixflow, eWeek, Analytics Insight, Massive.io (March 2026).
- Sora 2 deprecation reported by DEV Community, Tech-Insider and PixVerse (2026). Verify current status before relying on it.
- "Start from an image for specific people/products" rule: Pixflow 2026 guide and common practice.

## Last verified
2026-12-01
