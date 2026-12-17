# Add a tutorial lesson

1. **Name the result and credit the source.** Link to the original author and tutorial. Note the version, outputs, and constraints that matter. Separate what the creator showed from what you inferred or changed.
2. **Do the work.** Identify the shot decisions, then recreate the relevant result or isolate a technique in a small experiment. Save at least a baseline and a changed render. Use a matched A/B when comparing light, material, render time, or geometry budget.
3. **Write for an agent with no video access.** Record the visible goal, minimal ordered steps, version-specific node or object names when useful, and a concrete check. Include at least one symptom → cause → fix. State required assets, substitutions, and what you could not verify. Link freely to the source; don't paste transcripts, redistribute assets, or quote extensively.
4. **Promote only transferable rules.** Put the new case in `henry-blender/references/` and add it to the README. Add a shared recipe only if another brief can use it. Put universal gates, not case-specific values, in `SKILL.md`. Mark untested ideas as hypotheses.
5. **Add or update a scenario.** Run the relevant prompts from [the acceptance checks](evals/scenarios.md) against the skill, without exposing the tutorial or this answer key to the agent you're testing. Record results honestly. Keep old failures as documentation when they teach something.

## Lesson template

- **Source and scope:**
- **Creative intent in one sentence:**
- **What the reference does in the frame:**
- **Steps another agent can reproduce:**
- **What failed → diagnosis → revision:**
- **Evidence:** baseline, revised, final; environment and matching settings where relevant.
- **Transfer rule and when not to use it:**
- **Remaining differences, dependencies, and attributions:**
