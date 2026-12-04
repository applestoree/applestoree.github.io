# Character Visual System

**System:** TRX Promotion v2.0  
**Version:** 2.0  
**Primary character:** `REPORTER_01`

## Purpose

This directory contains the canonical, modular visual identity specifications used by the TRX Promotion agents. The specifications preserve character identity while allowing controlled variation in scene, camera, expression, pose, and lighting.

## Character entry points

- [REPORTER_01 master visual prompt](./reporter_01/reporter_01_visual_prompt.md)
- [REPORTER_01 identity profile](./reporter_01/identity_profile.json)
- [REPORTER_01 reference assets](./references/reporter_01/)

## Authority and precedence

1. The user-approved Master Character Reference Image is the authority for exact visual identity.
2. The locked identity requirements in the character modules preserve the approved description.
3. Scene-specific instructions may vary only permitted performance and production variables.
4. Generated images are not new identity references unless explicitly reviewed and approved by the user.
5. If a detail cannot be verified from an approved reference, mark it as unknown. Do not invent it.

## Module map

| Module | Responsibility |
|---|---|
| `reporter_01_visual_prompt.md` | Master entry point and prompt assembly contract |
| `identity_profile.json` | Machine-readable identity locks and allowed variables |
| `facial_identity.md` | Face identity preservation and angle coverage |
| `body_anatomy.md` | Body proportions and anatomy consistency |
| `outfit_identity.md` | Hijab and clothing locks |
| `camera_perspectives.md` | Camera angle, framing, and viewpoint definitions |
| `expression_library.md` | Controlled facial-expression range |
| `pose_library.md` | Controlled pose and gesture range |
| `lighting_library.md` | Lighting variation without identity drift |
| `negative_prompt.md` | Reusable negative constraints |
| `consistency_validation.md` | Image acceptance and failure classification |

## Reference assets

Expected reference asset names are documented below. Their presence must be verified before use:

- `references/reporter_01/master_reference.png`
- `references/reporter_01/face_reference.png`
- `references/reporter_01/character_turnaround.png`

**Asset status:** These paths are reserved references, not claims that image files currently exist. Never replace them with generated or illustrative images without explicit approval.

## Agent responsibilities

- **Image Understanding Specialist:** inspect supplied reference images and extract only visible, verifiable attributes.
- **Creative Director:** define scene, emotional performance, and art direction without changing identity locks.
- **Master Prompt Create Image Engineer:** retrieve this master specification and the relevant modules, then assemble the final prompt.
- **Image Generation Specialist:** generate using the approved identity reference and final prompt; report any limitation that prevents reliable identity preservation.
- **Instagram Strategist / Instagram Copywriter:** use the approved character role and campaign context without redefining visual appearance.

## Raw source URL pattern

Use the repository's raw GitHub URL for agent retrieval:

`https://raw.githubusercontent.com/applestoree/applestoree.github.io/main/project02/character/reporter_01/<filename>`

The README is the directory-level index. The master prompt is the character-level entry point.
