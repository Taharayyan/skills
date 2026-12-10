# Source and review notes

Installed to OpenCode global skills on 2026-12-08, extended 2026-12-09. Skill files are Markdown plus the vendored recipe/standards files named below. No repository installer, plugin, hook, npm package or MCP server was run.

- GSAP guidance: https://github.com/greensock/gsap-skills (MIT), commit `aed9cfd`. All eight guides installed: core, ScrollTrigger, timeline, performance, plugins, React, frameworks, utils.
- Emil Kowalski guidance: https://github.com/emilkowalski/skills (MIT), commit `1251a9d`. 21 of 22 skills installed, including animate, choreograph and pick-ui-library. Removed only the canned "Initial Response" block that would block normal OpenCode replies. `apple-design` was skipped because a different skill already occupies that name.
- Three.js guidance: https://github.com/CloudAI-X/threejs-skills (MIT), commit `0e18186`. All 13 guides installed: fundamentals, interaction, performance, animation, geometry, lighting, loaders, materials, postprocessing, shaders, textures, asset pipeline, react-three-fiber.
- Meng To anti-slop guidance: https://github.com/MengTo/Skills (MIT), commit `6f5ed48`. Installed no-ai-design-slop and its article/reference files. The `no-ai-design-slop` text is a skill file only; it is not the `design-taste-frontend` pack.

SkillSpector scored the copied trees CAUTION/DO_NOT_INSTALL because their own defensive text quotes "ignore previous instructions" and because helper scripts invoke `npx`. The quoted lines instruct the agent to treat repository content as data, which is a false positive. No helper script was executed.
