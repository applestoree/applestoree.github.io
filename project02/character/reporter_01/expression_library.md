# REPORTER_01 — Expression Library

**Version:** 2.0

## Purpose

Provide a controlled performance range while preserving the same facial identity.

## Approved expression vocabulary

| Expression | Performance direction |
|---|---|
| Neutral | Relaxed, attentive resting expression |
| Friendly smile | Natural, approachable smile |
| Laughing | Genuine joyful expression; avoid exaggerated distortion |
| Surprised | Brief, readable surprise |
| Curious | Attentive, inquisitive expression |
| Serious | Focused and composed reporter expression |
| Confident | Assured presenter expression |
| Thinking | Reflective, thoughtful expression |
| Speaking | Natural mid-speech expression |

These are performance labels, not claims about permanent personality traits.

## Expression invariants

- Preserve facial identity and underlying facial proportions.
- Preserve skin tone and age appearance.
- Do not exaggerate mouth, eyes, cheeks, or jaw in a way that changes identity.
- Keep expressions physically plausible and suitable for the scene.
- Do not use beauty filters or stylization to create an expression.

## Prompt pattern

Describe the expression and gaze direction independently. Example structure:

`Expression: [selected expression]. Gaze: [camera / off-camera target]. Preserve REPORTER_01's exact facial identity from the approved reference.`

## Validation

Confirm that the expression is readable, natural, scene-appropriate, and still recognizably the same individual.
