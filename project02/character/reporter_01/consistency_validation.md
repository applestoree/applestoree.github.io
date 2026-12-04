# REPORTER_01 — Visual Consistency Validation

**Version:** 2.0

## Purpose
Evaluate whether a generated image preserves REPORTER_01's identity while satisfying the requested scene, viewpoint, expression, pose, and lighting.

## Validation priority
1. Identity match.
2. Locked appearance match.
3. Anatomy and physical plausibility.
4. Requested camera and performance match.
5. Rendering quality.

A high-quality image must still be rejected if identity is wrong.

## Validation checklist

### A. Identity
- [ ] Same individual as the approved Master Character Reference Image.
- [ ] Facial identity and visible facial proportions are consistent.
- [ ] Skin tone and age appearance are consistent.

### B. Locked appearance
- [ ] Beige/taupe hijab with approved wrapping and silhouette.
- [ ] Hair fully covered.
- [ ] Black professional blazer.
- [ ] Black inner top.
- [ ] Beige trousers.
- [ ] Body proportions remain consistent with available approved references.

### C. Anatomy and interaction
- [ ] Hands, fingers, limbs, and joints are plausible.
- [ ] Pose and balance are physically plausible.
- [ ] Prop or person interaction is coherent.

### D. Requested production direction
- [ ] Requested camera viewpoint and framing are achieved.
- [ ] Expression and gaze match the scene.
- [ ] Pose and gesture match the action.
- [ ] Lighting does not misrepresent identity or material colors.

## Failure classification

| Code | Failure | Severity |
|---|---|---|
| ID-01 | Different person or facial identity mismatch | Critical |
| ID-02 | Facial proportions or distinctive features changed | Critical |
| ID-03 | Skin tone or age appearance materially changed | Major |
| ID-04 | Hijab color, wrapping, or silhouette changed | Major |
| ID-05 | Outfit design or colors changed | Major |
| AN-01 | Major anatomy or body-proportion error | Major |
| AN-02 | Hand/finger or joint defect | Major |
| PV-01 | Requested viewpoint or framing not achieved | Moderate |
| EX-01 | Expression or gaze not achieved | Moderate |
| PO-01 | Pose or interaction not achieved | Moderate |
| LI-01 | Lighting/color cast obscures or misrepresents identity | Moderate |
| QL-01 | Rendering quality defect | Minor to major, depending on impact |

## Result statuses
- **PASS:** identity and locked attributes are preserved; requested scene direction is sufficiently achieved.
- **REVIEW:** identity appears consistent but one or more non-critical production requirements need human review.
- **FAIL:** any critical identity mismatch or material locked-attribute violation.
- **INSUFFICIENT_REFERENCE:** available approved references do not show enough information to verify the requested view or attribute.

## Decision rules
- Any ID-01 or ID-02 result is an automatic FAIL.
- A major locked hijab, outfit, skin, or anatomy violation is FAIL.
- A viewpoint that cannot be verified due to missing references should be marked INSUFFICIENT_REFERENCE, not guessed as PASS.
- Do not promote generated images to master references without explicit user approval.
- Record the failed attribute and the reference used for comparison.

## Human review
Automated or model-based checks are assistive. Final approval of new canonical reference images remains with the user.
