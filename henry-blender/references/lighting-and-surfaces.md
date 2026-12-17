# Lighting, water, and surfaces

These are decision recipes for a cinematic Blender still, not scene-independent presets. Use Cycles when the shot depends on coupled transmission, reflections, and fog, unless your output target requires another renderer. Confirm version-sensitive node sockets in the installed build. If matching an existing render, hold the camera, exposure, view transform, resolution, and sampling constant across comparison renders.

## Key, fill, atmosphere, and reflection

1. Start with the motivated key and a deliberate world contribution. In an enclosed temple, an overhead spot can stand in for an opening. Adjust aim and spread before raising power.
2. Add broad, weaker fill only where readability is missing. Compare key-only to key-plus-fill in grayscale: if the key no longer leads the eye, back off the fill.
3. Use a local bounce where a plausible surface would return light. Compare bounce off/on in the water crop. If a helper light makes an obvious highlight, reduce its specular or volume contribution where supported, or change its size and placement. Keep the intended reflection of the subject, not the reflection of the cheat.
4. Add thin, bounded scattering only if it reveals a beam or separates distance planes. Shape or fade the edge of the volume where it could cross the frame. Compare no haze to haze and inspect the active crop for an abrupt band. Increase volume bounces only if a test shows they earn their cost. Measure time on the target hardware before claiming a speedup.

## Shallow water

- Start with a mesh representing the actual flooded depth, correctly oriented normals, and a surface worth reflecting. For a closed basin mesh, use a transmissive Principled BSDF with a water-like IOR (about 1.333) and low roughness as a baseline. Build a standard shader before deciding whether it needs a ray-path approximation.
- Feed Gabor texture **Value** through **Bump** into the Principled **Normal**. Use object or world-scaled coordinates. Stretch or distort the coordinates to break isotropy when the shot calls for long ripple bands. Tune ripple scale and strength at the final crop: the ring reflection should still be recognizable and should break into bands rather than become a smooth mirror or glitter.
- If the beauty pass needs extra light to reach the shallow bed, an optional **Light Path → Is Camera Ray → Mix Shader** can put **Transparent BSDF** in the first shader input (factor 0) and the transmissive Principled in the second (factor 1). This is an art-directed shortcut, not a physical default. Check side angles and mirror/refraction paths; use regular transmission or a narrower ray exception if the shortcut removes important secondary-ray behavior.
- Use a mild absorption volume only with a meaningful water depth. Compare it with absorption off. Shift the water color toward the bed and the light source instead of arbitrarily tinting it blue. Check water from the same viewpoint in all tests.

## Weathered carved stone and gilding

- Build a profile with distinct lips, fillets, recesses, and a broad face; bevel the real catchlights. For an open ring, make the missing span intentional, close the ends with fractured geometry, and localize larger chips instead of rippling the entire circumference.
- For cylindrical or curved profiles, place the principal seam behind the object and use a continuous strip or angle-based unwrap. Inspect mapping along the broad curved face and across material transitions. Use triplanar/box projection where it reads better on irregular non-hero stone.
- Mix a broad material mask with plausible stone maps and finer bump. Use color maps as color and height/roughness/normal maps as non-color data. Keep roughness variation independent enough that color alone does not control every highlight.
- A short-distance local **inside AO** can serve as a convex edge-wear mask in Cycles. Invert or remap as necessary: inspect the isolated mask first and confirm it's the outward rim, not the recesses, that will brighten. Ordinary AO can deepen recesses separately. Neither is a substitute for a correctly shaped bevel. If the solver or engine doesn't offer the same controls, use a baked or attribute-based mask instead.
- Test the surface in a stable specular-light crop and at thumbnail scale. If the profile gets lost in high-frequency contrast, pull back the noise rather than adding more geometry.
