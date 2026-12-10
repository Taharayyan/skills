# Source and review notes

Installed 2026-12-09 by manual copy after SkillSpector scans and reading each SKILL.md. No third-party installer was executed.

## Website design packs

- `ui-ux-pro-max/` — https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (MIT), commit `9ea32ac`. Full skill: data CSVs, references, Python search scripts. Needs Python 3; on this machine `python` is absent, so call `py -3 scripts/search.py ...` instead of the `python` shown in the docs.
- `impeccable/` — https://github.com/pbakaus/impeccable (Apache-2.0), commit `446a8aa`. Skill files and launcher copied. The self-contained engine binary is not installed; the launcher downloads it on first use, so it was not run. Without it the skill falls back to reading PRODUCT.md and DESIGN.md directly.
- `mengto-web/` — https://github.com/MengTo/Skills (MIT), commit `6f5ed48`. Curated web-design subset only: landing-page, pricing-page, build-awwwards-quality-sites, image-to-code, animation-systems, gsap, threejs, tailwindcss, html-demo, editorial-tech, light-mode-paper-technical. The repository has 277 skills and about 200 MB of design-demo assets; those were not installed.

## Root skills

- `design-taste-frontend/` — https://github.com/Leonxlnx/taste-skill (MIT), commit `952435f`. Installed SKILL.md, 22 references, 12 scripts and the palette/type library. Removed the Claude Code `Stop` hook from the frontmatter so no browser gate runs unprompted. The 33 MB demo asset gallery was left out; the writing and review guidance is intact, but asset-library paths referenced by the references are absent.
- `grilling/` — https://github.com/mattpocock/skills (MIT), commit `1fffdf0`. Verbatim copy.
- `i-have-adhd/` — https://github.com/ayghri/i-have-adhd (MIT), commit `e32d020`. Verbatim copy.

## Already installed, not duplicated

`handoff` (mattpocock), `frontend-design` (anthropics), `humanizer` (blader). Their installed files were byte-identical to the reviewed sources.

`MengTo/threeui` is the npm package `@designcodeio/threeui`, not an agent skill; nothing was installed for it.
