# Source and review notes

Installed to OpenCode global skills on 2026-12-08 from https://github.com/wondelai/skills/tree/436074a61568d7805e94607bdedec4a73784a6da (MIT), commit 436074a61568d7805e94607bdedec4a73784a6da.

Website-focused set: improve-website and its eight core phase skills, plus microinteractions. Reference Markdown files are included. No repository scripts, plugins, installers, npm packages, or MCP servers were installed or executed; the selected skill folders contain Markdown only. The improve-website skill is a guided workflow: it requires visitor evidence before recommending changes and asks for phase/plan approval before writing its docs artifacts. Its CLI-install fallback was adapted to OpenCode-safe wording.

A later static SkillSpector scan of the entire upstream repository (not just this subset) returned **100/100 · CRITICAL · DO NOT INSTALL**, with 326 findings across 1,669 components. The report includes sensitive-worktree-file matching and MCP-config audit instructions, as well as many duplicated text-pattern matches; several high findings were reviewed in context as ordinary UX/editorial guidance. The scan also reported analyzer runtime limits and some text it could not fully evaluate. Treat the all-in-one repository as unapproved; this curated subset was not separately scanned by SkillSpector.
