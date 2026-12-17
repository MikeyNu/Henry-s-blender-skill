# Case 001 · Golden Ring Temple

**Source:** Max Hay, [Creating A Golden Ring Temple in Blender](https://youtu.be/5JQYmv99qAI). This is a distilled production walkthrough based on the public tutorial and a separate recreation. Nothing in it requires opening the tutorial. Times below locate the original demonstrations if you want to study them.

## What the shot needs to do

Create the feeling of standing just above a flooded temple aisle looking at a ruin of impossible scale. Your eye should hit the warm lower arc, read its reflection beneath it, then discover the softer arch through the opening. The dark side galleries and lone guardians set the scale. Keep the center loosely open: plants should interrupt the silhouette but not fill every gap.

For a close study, use the final **widescreen** shot, not the intermediate portrait preview. At roughly 16:9, anchor the hero opening near center, the lower rim near four-fifths down, and the guardians toward the outer sides. Let the open ring arms run out of the upper frame. Keep the low waterline visible and position a second arch so it reads through, rather than tangential to, the hero ring. Start around the 24 mm class; the recreation used 25 mm, but the viewport match matters more than the number.

## Rebuild without the tutorial

| Pass | Execute | Check before moving on |
| --- | --- | --- |
| Shape (0:08–4:41) | Start from a radial cylinder-derived profile facing the camera. Extrude concentric lips and grooves with modest bevels. Add repeated recessed face panels. Develop a turned column with mirrored moulding, then link copies and use framed plinths, upper rails, and a far vault to frame the aisle. Remove a span to create the open U. | At thumbnail scale you can read the open mouth, the lower arc, the foreground water and the independent far arch. |
| Wear and surface (4:41–8:43; later texturing) | Concentrate chips at exposed edges and fracture ends, using local sculpting or mesh deformation. Mix plaster and cobble character, then add roughness and smaller bump. Replace awkward cube-projected mapping on the ring with a usable curved unwrap. Add local edge wear only when the mask shows the intended corners. | Chips vary in scale and don't repeat evenly. The ring reads as carved material even without haze. |
| Water (8:43–11:02) | Add a shallow reflecting basin, rubble that breaks the edges, and a Gabor-driven bump. Follow the ray-path option in the surface recipe if the bed needs more illumination. | Reflections break into long ripples but still connect visually to the bright lower curve. |
| Light and depth (11:02 onward) | Start with the overhead key, add restrained fill and thin local scatter, then layer darker receding rings and a rear arch. Add bounce just where the rim and nearby vegetation need it. | Key reads as light motivated from above. Columns retain dark relief; the rear arch reads at a lower contrast than the hero ring. |
| Dressing and final | Group trees and vines at the corners and edges of the opening. Use only a few clearly silhouetted scale references. Render a cheap shot first, then inspect a full-res render. | The foreground has a reason to be there; no near plant hides a guardian or turns the ring opening into a wall. |

## What actually changed in the recreation

- **First preview:** the broad fill flattened the stone and the bright reflection competed with the ring. Reducing fill and bounce, thinning the fog, and restoring the directed key improved the hierarchy. Diagnose these together; the reflection is part of the lighting composition.
- **Later previews:** the broad ring face still looked too smooth and one guardian got lost behind foliage. A middle-scale corrosion mask made the face read better, and moving the foreground plant recovered the silhouette. At full size a straight edge showed near the top of the chamber; raising the backing geometry and fading the volume removed it from the shot.
- **Result and limits:** The editable Cycles scene reopened with four packed image maps and was checked at 2560 × 1440. The look was a recreation, not a pixel match. Procedural chips replaced hand-sculpting, and original trees and guardians substituted for the tutorial assets. The guardians and leaves remain more stylized, and the rim highlight and ripples differ from the reference.

**Transfer lesson:** Use the tutorial to learn why an operation improved the shot. On another project, use the same decision and test, not the temple's camera numbers or look.
