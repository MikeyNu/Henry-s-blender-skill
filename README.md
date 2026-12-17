# Henry's Blender Skill

An [Agent Skill](https://agentskills.io/specification) for art-directing and finishing Blender shots. The goal is to teach an agent what to look for and what to change next, not just which buttons to press.

## Give it to an agent

Copy the whole [`henry-blender/`](henry-blender/) folder into your agent's skills directory, or give it that folder as project context. Start at [`SKILL.md`](henry-blender/SKILL.md); keep the adjacent references with it. No add-on, subscription, or video access is required to use the written skill. Editing and rendering still require Blender and access to the scene.

Try: *“Use henry-blender on this environment. Match the supplied frame, preserve my source scene, and show the comparisons that changed your decisions.”*

## What's inside

- [Creative direction and shot workflow](henry-blender/SKILL.md)
- [Lighting, water, and surface workflows](henry-blender/references/lighting-and-surfaces.md)
- [Golden Ring Temple case study](henry-blender/references/golden-ring-temple.md)
- [How to turn a tutorial into a new lesson](CONTRIBUTING.md)
- [Scenario-based acceptance checks](evals/scenarios.md)

The current scope is static environment shots. This is a living skill, not a complete animation, character, or simulation handbook. The named case study credits its source; this repository does not redistribute the tutorial, the creator's assets, or Blender project files.
