# Visual Annotation QA & Edge-Case Resolution Guide

Standard operating rules applied during quality assurance audits to prevent label drift and maintain dataset consistency:

1. **Partial Occlusion (< 50% Visible):**
   * **Rule:** Draw the bounding box to encompass the estimated full extent of the object, not just the visible fragment, and tag `"occlusion": "partial"`.
   * **Threshold:** Omit objects that are >85% occluded unless they are critical safety classes (e.g., pedestrians near moving vehicles).

2. **Motion Blur in Fast Video Frames:**
   * **Rule:** Anchor the bounding box around the core solid mass of the object, excluding translucent motion trails, and flag `"blur": true`.

3. **Tight Bounding Box Tolerance:**
   * **Rule:** Maintain a maximum padding margin of 2–4 pixels around outermost object extremities (e.g., extended limbs, side mirrors, backpacks).

4. **Temporal Boundary Precision:**
   * **Rule:** Action start timestamps begin on the exact frame where intentional limb movement toward the target object initiates; end timestamps conclude on the frame physical contact ceases.
