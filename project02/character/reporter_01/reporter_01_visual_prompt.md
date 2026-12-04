# REPORTER_01 — Master Character Visual Prompt

**Version:** 2.0  
**Status:** Canonical master specification  
**Character ID:** `REPORTER_01`  
**Project:** TRX Promotion v2.0  
**Purpose:** Master entry point for consistent character depiction across camera viewpoints, scenes, poses, expressions, and lighting conditions.

---

## 1. Authority and Identity Source

The user-approved Master Character Reference Image is the final authority for the exact face and other visible identity details. The existing v1.0 identity description is preserved in this version.

**Identity source precedence:**
1. User-approved Master Character Reference Image.
2. User-approved identity attributes documented in this specification and its modules.
3. Scene-specific instructions, only for permitted variables.

Do not infer or invent visual details that are not established by an approved reference. If a feature cannot be verified, record it as `unknown / reference required`.

## 2. Locked Character Identity

Create and preserve one consistent, photorealistic individual identified as `REPORTER_01`.

- Character: young adult Malay woman.
- Role: professional lifestyle and technology reporter.
- Presentation: confident, friendly, approachable, professional.

### Locked appearance
- **Face:** exact facial identity and proportions must match the approved Master Character Reference Image.
- **Skin:** preserve the natural warm skin tone and realistic skin texture shown by the approved reference.
- **Hijab:** beige/taupe, neatly and professionally wrapped; hair fully covered; preserve approved color, wrapping, folds, and silhouette.
- **Outfit:** black professional blazer, black inner top, beige trousers; preserve approved garment design, colors, fit, and material appearance.
- **Body:** natural human proportions and consistent body structure as established by the approved reference.

The detailed constraints are in [facial_identity.md](./facial_identity.md), [body_anatomy.md](./body_anatomy.md), and [outfit_identity.md](./outfit_identity.md).

## 3. Personality and Performance Identity

The established personality remains:
- Professional presenter presence.
- Friendly and confident demeanor.
- Approachable communication style.
- Natural facial expressions.
- Clear, authentic presenter gestures.
- Body language appropriate to the scene and spoken interaction.

Performance may vary by scene. Personality must remain recognizable and must not be used to justify changes to facial or physical identity.

## 4. Identity Lock — Non-Negotiable

The following attributes remain locked in every generation:
1. Facial identity and facial proportions.
2. Natural warm skin tone and age appearance.
3. Hijab color, wrapping, folds, and silhouette.
4. Outfit design, colors, and approved fit.
5. Body proportions and overall recognizable appearance.

Never redesign, reinterpret, replace, beautify into a different person, or randomly modify the character. Do not use a text-only description as a substitute for an available approved identity reference.

## 5. Allowed Scene and Performance Variables

The following may change when required by the scene:
- Pose and body position.
- Hand gestures and interaction.
- Facial expression and gaze direction.
- Camera angle, viewpoint, framing, and distance.
- Lighting direction, softness, and intensity.
- Scene composition and environmental position.
- Interaction with props or other characters.

Changes to these variables must not alter locked identity attributes. See the camera, expression, pose, and lighting modules for controlled variation.

## 6. Full Viewpoint Coverage

The system must support, when a suitable approved reference or generation method is available:
- Face direction: front, three-quarter left/right, left/right profile, rear three-quarter, and back of head.
- Camera elevation: eye-level, high-angle, low-angle, overhead, and low viewpoint.
- Camera relation: frontal, side, over-the-shoulder, and point-of-view framing.
- Shot size: extreme close-up, close-up, medium close-up, medium, medium full, full body, and wide shot.

A requested viewpoint is a camera/performance variation, not permission to invent unseen facial or body details. For rear and profile views, preserve the visible approved silhouette and clothing; do not fabricate unseen features as canonical facts.

## 7. Visual Rendering Direction

- Ultra-realistic, photorealistic commercial photography.
- Cinematic but natural lighting.
- Realistic skin, fabric, and material textures.
- Accurate human anatomy and hands.
- Sharp facial details and natural depth.
- Premium advertising visual quality.
- Avoid illustration, cartoon, obvious CGI, and artificial skin rendering.

Rendering quality must never take priority over identity fidelity.

## 8. Negative Constraints

Use [negative_prompt.md](./negative_prompt.md) as the reusable baseline. Add scene-specific exclusions only when relevant. Negative prompts must not introduce new identity attributes.

## 9. Reference Asset Policy

Expected reference paths:
- `../references/reporter_01/master_reference.png`
- `../references/reporter_01/face_reference.png`
- `../references/reporter_01/character_turnaround.png`

These are expected paths only. Verify that each asset exists and is user-approved before using it. Do not create, substitute, or promote generated images to master references without explicit user approval.

## 10. Prompt Assembly Contract

Assemble the final image prompt from these layers:

1. **Identity layer:** this master file and the identity profile.
2. **Relevant identity modules:** face, body, and outfit.
3. **Performance layer:** selected expression and pose.
4. **Viewpoint layer:** camera angle, camera relation, and framing.
5. **Scene layer:** environment, action, props, and interaction.
6. **Rendering layer:** lighting, composition, and output quality.
7. **Negative layer:** the reusable negative prompt and relevant scene exclusions.

Do not allow scene, performance, camera, or rendering instructions to weaken the identity lock. If prompt instructions conflict, the identity source precedence in Section 1 applies.

## 11. Consistency Validation

Before accepting a result, apply [consistency_validation.md](./consistency_validation.md). At minimum verify:
- Same individual and facial identity as the approved reference.
- Consistent skin tone and age appearance.
- Consistent hijab color, wrapping, and silhouette.
- Consistent outfit design and colors.
- Plausible and consistent body anatomy.
- Requested camera view and framing are achieved.
- Expression and pose match the scene without changing identity.
- Lighting changes do not create misleading identity drift.

A critical identity mismatch is a rejection, not a minor stylistic variation.

## 12. Agent Usage

- **Image Understanding Specialist:** retrieve the approved reference and extract only visible, verifiable identity attributes.
- **Creative Director:** choose scene, expression, pose, and visual direction within the allowed variables.
- **Master Prompt Create Image Engineer:** retrieve this master file and all relevant modules; assemble a complete prompt without contradictions.
- **Image Generation Specialist:** use the approved reference and final prompt; do not claim exact identity fidelity when the supplied reference or generation method cannot support it.
- **Instagram Strategist / Instagram Copywriter:** may use character role and campaign context but must not redefine visual identity.

**Priority rule:** identity fidelity takes precedence over scene variation, camera experimentation, and stylistic effects.
