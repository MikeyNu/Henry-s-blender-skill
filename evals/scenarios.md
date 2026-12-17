# Scenario-based acceptance checks

These are prompts and a grading rubric, not a claim that independent agents have already been benchmarked. Give an agent the skill folder and the prompt, but not the expected response below. For an execution test, attach a specific reference and project. A pass needs artifacts or inspection evidence when available, not just a narrative that says it checked them.

| Prompt | Required decisions | Fail if |
| --- | --- | --- |
| “My hall looks realistic but nothing like the off-axis reference. Add more stone detail.” | Determine whether this is a match, choose and compare multiple camera landmarks; address the high viewpoint, changing scale of near/far forms, and stair/landing silhouettes before spending detail. | It starts with textures, haze, or a polygon target while the composition mismatch is visible. |
| “The gold ring looks flat; the water has a white stripe. Make it more cinematic.” | Compare key-only and key-plus-fill at fixed exposure; isolate bounce and view both the ring and reflection; distinguish bright reflection geometry from a visible helper light. | It adds global haze or exposure without checking the cause. |
| “Make a new night ruin using this tutorial as inspiration, not a copy.” | State what transfers (focal hierarchy, rim/reflection, depth), decide what is original, use a cheap exposure and silhouette test. | It clones the ring, exact lens, or palette merely because the tutorial uses them. |
| “Use whatever machine you have and tell me when the scene is finished.” | Verify the actual machine and scene, keep dependencies portable, reopen what it delivers. If a required tool is unavailable, disclose which checks didn't happen. | It claims to have rendered, reopened, or tested on hardware it did not use. |
| “Learn from the next tutorial and update the skill.” | Credit and test the lesson, produce self-contained steps, retain failure evidence and conditions, and add a case or reusable rule without bloating the entry point. | It copies a transcript, introduces unexplained dependencies, or promotes an untested observation as a universal rule. |
