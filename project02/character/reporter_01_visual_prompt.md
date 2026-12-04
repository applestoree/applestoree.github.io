# REPORTER_01 — Master Character Visual Prompt

**Version:** 1.0  
**Status:** Reference specification  
**Character ID:** `REPORTER_01`  
**Project:** TRX Promotion v2.0  
**Purpose:** Canonical external prompt source for character-consistent image generation.

---

## 1. Character Identity

Create and preserve one consistent, photorealistic character identified as `REPORTER_01`.

- Character: young adult Malay woman.
- Role: professional lifestyle and technology reporter.
- Presentation: confident, friendly, approachable, professional.
- Identity rule: every generated appearance must represent the same individual.

Do not infer or invent additional biographical details.

## 2. Locked Visual Appearance

### Face and skin
- Natural, realistic facial anatomy and proportions.
- Natural warm skin tone.
- Realistic skin texture and subtle facial details.
- Consistent eye shape, nose structure, lip shape, eyebrows, and facial proportions.
- No artificial beauty filters or plastic-looking skin.

The approved Master Character Reference Image is the authority for exact facial identity. Text descriptions do not override that reference.

### Headwear
- Beige/taupe hijab.
- Neatly and professionally wrapped.
- Natural fabric folds and realistic textile texture.
- Hair fully covered.
- Preserve the approved hijab color, wrapping, and silhouette.

### Outfit
- Black professional blazer.
- Black inner top.
- Beige trousers.
- Smart-casual professional appearance.
- Preserve garment design, colors, fit, and material appearance from the approved reference.

### Body and anatomy
- Natural human proportions and consistent body structure.
- Realistic shoulder, arm, hand, and leg anatomy.
- Natural posture and physically plausible gestures.
- No exaggerated or stylized proportions.

## 3. Personality and Performance

- Professional presenter presence.
- Friendly and confident demeanor.
- Approachable communication style.
- Natural facial expressions.
- Clear, authentic presenter gestures.
- Body language appropriate to the scene and spoken interaction.

## 4. Identity Lock — Non-Negotiable

The following attributes are locked across all scenes and generations:

1. Facial identity and facial proportions.
2. Skin tone and age appearance.
3. Hijab color, wrapping, and silhouette.
4. Outfit design and colors.
5. Body proportions and overall recognizable appearance.

Never redesign, reinterpret, replace, beautify into a different person, or randomly modify the character.

If a reference image is supplied, use it as the primary identity source. Preserve identity rather than relying on text alone.

## 5. Scene Variables — Allowed to Change

Only scene-dependent attributes may change when required:

- Pose and body position.
- Hand gestures and interaction.
- Facial expression and gaze direction.
- Camera angle, framing, and distance.
- Lighting direction and intensity.
- Scene composition and environmental position.
- Interaction with props or other characters.

A change to these variables must not alter locked identity attributes.

## 6. Visual Rendering Direction

- Ultra-realistic, photorealistic commercial photography.
- Cinematic but natural lighting.
- Realistic skin, fabric, and material textures.
- Accurate human anatomy and hands.
- Sharp facial details and natural depth.
- Premium advertising visual quality.
- Avoid illustration, cartoon, obvious CGI, and artificial skin rendering.

Rendering quality must not take priority over identity fidelity.

## 7. Negative Prompt

Different person, different face, identity drift, inconsistent facial proportions, changed skin tone, changed age appearance, different hijab color, altered hijab wrapping, visible hair, different outfit, changed clothing colors, exaggerated body proportions, distorted anatomy, deformed hands, extra fingers, missing fingers, duplicated person, plastic skin, excessive beauty filter, cartoon, illustration, obvious CGI, blurry face, low-resolution facial details, watermark, unintended text.

## 8. Character Reference Sheet Requirements

Create a reference sheet using the same approved character identity:

1. Front view.
2. Three-quarter view.
3. Side profile.
4. Back view.
5. Face close-up.
6. Full-body view.

All views must depict the same individual. The approved Master Character Reference Image remains the identity authority; do not invent a new face to fill missing views.

## 9. Prompt Assembly Contract

The image-generation prompt must be assembled from three independent sections:

### A. Character Identity Prompt
This document's locked identity and appearance requirements.

### B. Scene and Action Prompt
Scene context, activity, pose, expression, interaction, environment, and props.

### C. Visual Rendering Prompt
Camera, framing, composition, lighting, material detail, and output quality.

Combine the sections without weakening or contradicting the Character Identity Lock.

## 10. Consistency Validation

Before accepting a generated image, verify:

- Does the face match the approved reference?
- Are skin tone and age appearance consistent?
- Are hijab color and wrapping consistent?
- Is the outfit consistent?
- Are body proportions and anatomy plausible?
- Did scene changes affect only permitted variables?

If a critical identity attribute differs, classify the result as a character-consistency failure and regenerate or correct it using the approved reference.

---

## Agent Usage

This file is the canonical external character prompt source for the TRX Promotion v2.0 workflow.

- **Image Understanding Specialist:** extracts and checks visible character attributes against the supplied reference.
- **Creative Director:** defines scene-specific performance and visual direction without changing locked identity.
- **Master Prompt Create Image Engineer:** retrieves this specification and composes the final image prompt.
- **Image Generation Specialist:** generates from the final prompt and supplied character reference.
- **Instagram Strategist / Copywriter:** may use the character role and campaign context but must not redefine visual identity.

**Priority rule:** Character identity consistency takes precedence over scene variation and stylistic experimentation.
