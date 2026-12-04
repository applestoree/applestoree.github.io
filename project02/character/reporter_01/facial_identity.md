# REPORTER_01 — Facial Identity Specification

**Version:** 2.0  
**Authority:** User-approved Master Character Reference Image

## Purpose

Preserve the same facial identity across expressions, camera angles, framing, and lighting. The approved reference image—not an invented textual face description—is the authority for exact facial geometry.

## Locked facial attributes

- Same individual and recognizable facial identity.
- Preserve facial proportions and visible geometry from the approved reference.
- Preserve eye shape, nose structure, lip shape, eyebrows, jaw/cheek contours, and other visible distinguishing features as shown in the approved reference.
- Preserve natural warm skin tone, realistic skin texture, and approved age appearance.
- Do not apply beautification or stylization that changes the person's identity.

## Unverified detail policy

This specification intentionally does not assign numerical measurements, exact eye color, exact face shape labels, or other details that have not been explicitly verified from the approved reference. Record such details as `unknown / reference required`.

## Viewpoint coverage

Support the following requested views where the reference and generation process permit:

| View | Direction | Identity rule |
|---|---|---|
| Front | 0° | Match visible face directly to approved reference |
| Three-quarter left | Approx. 45° left | Preserve same facial structure; do not mirror-invent asymmetry |
| Three-quarter right | Approx. 45° right | Preserve same facial structure; do not assume perfect symmetry |
| Left profile | Approx. 90° left | Preserve only profile details supported by reference |
| Right profile | Approx. 90° right | Preserve only profile details supported by reference |
| Rear three-quarter | Approx. 135° | Preserve head and hijab silhouette; avoid invented facial details |
| Back | Approx. 180° | Face is not visible; preserve approved hijab/head silhouette |

Angles are descriptive targets, not guarantees of exact camera geometry.

## Expression invariants

Expressions may move facial muscles but must not change underlying identity, facial proportions, skin tone, or age appearance. See `expression_library.md`.

## Prompt guidance

Use the approved face reference whenever available. State the requested head direction and expression separately. Do not describe a new face from scratch if the reference is available.

## Failure conditions

Reject or flag:
- A different-looking individual.
- Altered facial proportions or distinctive features.
- Unapproved skin-tone or age-appearance changes.
- Excessive beauty filters or plastic skin.
- Facial distortion caused by an extreme angle or expression.
