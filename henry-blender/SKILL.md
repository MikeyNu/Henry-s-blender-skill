---
name: henry-blender
description: Art-direct, build, improve, or review Blender environment shots and cinematic 3D stills. Use for camera and composition matching, silhouette-first blockouts, weathered architecture, reflective water, motivated lighting, bounded atmosphere, and efficient render iteration. Prioritizes visible evidence and creative decisions over object counts and effects.
---

# Henry Blender: direct the shot before building it

Treat the frame as the product. For a **match**, the reference is an acceptance test; for **inspiration**, state what you are borrowing and what you are deliberately changing. Don't turn a fidelity request into a loose reinterpretation. The detailed recipes are optional; the gates below are not.

## 1. Write the shot brief

Before editing, state:

- **Intent:** What should the viewer feel, and what should they notice first, second, and last?
- **Contract:** Match, adapt, or originate? Record the governing reference, aspect ratio, output, source file, and what's off-limits.
- **Visual design:** Sketch the big light and dark shapes and the negative space. Choose one dominant shape, a few supporting shapes, and a quiet region. Name where you will use contrast and where you'll withhold it.
- **Proof:** Pick five frame landmarks for a match, or three testable composition goals for an original. Capture a baseline. If Blender, the source, or the reference is unavailable, say which checks you could not run; don't invent outcomes.

For a revision, inspect the actual active camera, render engine, collections, relevant meshes, and materials. Preserve unrelated work. Use a checkpoint or a separate version when changing foundations.

## 2. Prove composition with a cheap render

1. Match the crop. Set camera position and height for perspective and parallax; set focal length and shift to frame it. Moving the camera changes near/far scale, changing focal length alone does not. Wide-angle exaggeration comes from moving close enough to a foreground anchor.
2. Build only the major masses: foreground frame, main subject, and depth planes. Where architecture is the subject, block out the actual stairs, arches, platforms, and their negative space, not generic substitutes.
3. Compare a clay or low-sample render at the final aspect ratio. Overlay at equal size for a match. Check landmarks at multiple depths; normalize coordinates if the comparison uses another resolution. For an original, check that the focal hierarchy survives as a thumbnail and in grayscale.
4. If framing or silhouette fails, stop. Solve perspective before textures, fog, lighting polish, or geometry density. Keep at least one independent landmark out of the camera fit and check it afterward.

## 3. Make light do a job

Start with the light that tells the story. Add fill only to recover specific important shadow detail, not to make every surface visible. Give background highlights less emphasis than the focal subject unless the brief says otherwise. Decide whether contrast comes from value, color temperature, edge sharpness, or scale before adding effects.

Check the subject and its reflection in the **same** preview, at fixed exposure. Compare with and without bounce and atmosphere. If haze erases the depth or if reflections pull attention from the subject, fix their source rather than grading the whole frame brighter. See [lighting, water, and surfaces](references/lighting-and-surfaces.md).

## 4. Spend detail where it changes the frame

- Refine silhouettes, profiles, contact points, and edge wear before surface noise. Chip exposed edges more than protected recesses. Where a feature reads at full size, model it; use bump or roughness for sub-pixel detail.
- Make one convincing repeated piece, then link or instance it. Use Geometry Nodes when distribution or variation actually benefits; preserve editable hero geometry. Let the closest leaves, figures, and rubble earn their detail, and simplify or hide what the camera cannot read.
- Separate broad material variation from microstructure. Inspect both a beauty crop and an alternate angle so shading doesn't hide bad contact, broken normals, or missing faces.
- Treat geometry count, render time, and memory as budgets, not proof of quality. Keep repeated render settings fixed for comparisons; benchmark changes on the actual machine when performance matters.

## 5. Verify what you deliver

Pass at thumbnail **and** final resolution. Check focal hierarchy, silhouettes, contact and scale, reflections, atmosphere boundaries, texture stretches, clipped highlights, and noise. Triage failures in order: intent → camera → shape and depth → light and reflection → materials → microdetail. Iterate on the biggest visible fault and keep the strongest verified revision, not automatically the latest one.

Reopen the deliverable. Check cameras, render size, output paths, and packed or bundled dependencies as applicable. Send the editable source and render when requested; state what was verified and disclose approximations or substitutes. Never describe a preview as final or a close match as exact.

## Read only what fits the task

- [Lighting, water, and surfaces](references/lighting-and-surfaces.md) for atmospheric architecture, worn materials, or a flooded shot.
- [Golden Ring Temple](references/golden-ring-temple.md) for an example of this workflow applied end to end.
