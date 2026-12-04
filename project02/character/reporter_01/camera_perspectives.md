# REPORTER_01 — Camera Perspective Specification

**Version:** 2.0

## Purpose

Define camera viewpoints and framing independently from character identity. Camera changes must not become identity changes.

## Head and character direction

| View | Target direction | Guidance |
|---|---:|---|
| Front | 0° | Face directed toward camera |
| Three-quarter left | Approx. 45° left | Face turned partially left |
| Three-quarter right | Approx. 45° right | Face turned partially right |
| Left profile | Approx. 90° left | Left-facing profile |
| Right profile | Approx. 90° right | Right-facing profile |
| Rear three-quarter | Approx. 135° | Back/side of head visible |
| Back | Approx. 180° | Back of head and outfit visible |

These are approximate direction labels. Do not assume that all angles have approved reference coverage.

## Camera elevation

- Eye-level: camera near the subject's eye height.
- High-angle: camera looks downward toward the subject.
- Low-angle: camera looks upward toward the subject.
- Overhead / bird's-eye: camera looks down from above.
- Low viewpoint / worm's-eye: camera looks upward from a very low position.

## Camera relation

- Frontal view.
- Side view.
- Over-the-shoulder (OTS).
- Point-of-view (POV), where the scene is framed from a participant's perspective.

## Shot size and framing

- Extreme close-up (ECU).
- Close-up (CU).
- Medium close-up (MCU).
- Medium shot (MS).
- Medium full shot.
- Full-body shot.
- Wide shot / environmental shot.

Keep the requested subject and action legible. For identity validation, prefer a sufficiently clear face view when the face is intended to be visible.

## Prompt assembly

Specify separately:
1. Character head/body direction.
2. Camera position and elevation.
3. Camera relation.
4. Shot size and composition.

Do not conflate a character's head turn with the camera's position.

## Identity safeguards

- Use the approved reference as the identity anchor.
- Avoid extreme perspective if it prevents identity verification.
- Do not invent unseen facial features for profile, rear, or back views.
- Preserve hijab silhouette and outfit continuity in rear views.
- Perspective distortion must not be treated as a canonical change in body proportions.

## Validation

Check that the generated image follows the requested viewpoint and framing while preserving all visible locked identity attributes.
