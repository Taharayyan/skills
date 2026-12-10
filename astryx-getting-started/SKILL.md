---
name: "astryx-getting-started"
description: "Set up, configure, upgrade, and build UI with the Astryx React design system (@astryxdesign/core). Use whenever the user installs Astryx, wires its theme or base CSS, imports components like Button or VStack from @astryxdesign/core, runs the astryx CLI, upgrades @astryxdesign packages, or customizes Astryx with StyleX or Tailwind, even if they never say Astryx."
---

# Astryx getting started

Astryx is a React component library built on StyleX. This skill walks a project through the official setup path and the common follow-up tasks: upgrading, theming, importing components, and using the CLI as the source of truth for component APIs.

## Before you start

Check the project first, because most setup failures come from a wrong React version or a missing CSS import.

1. Read `package.json` and confirm `react` and `react-dom` are version 19.0.0 or later. If they are older, tell the user that Astryx needs React 19 and ask whether they want to upgrade React before continuing. Do not silently upgrade a production app.
2. Identify the package manager from the lockfile (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock`) and use the matching install command.
3. Identify the framework (Next.js, Vite, or other). The example apps differ mainly in framework and styling bridge, so this decides which example to mirror.

## Install

Install these four packages as dependencies:

- `@astryxdesign/core`
- `@stylexjs/stylex`
- `@astryxdesign/theme-neutral`
- `@astryxdesign/cli`

Then run the CLI init, which is non-interactive and writes AI agent docs (AGENTS.md and CLAUDE.md):

```bash
npx @astryxdesign/cli init
```

Add `--all` if the user also wants pointers for themes and page building. Keeping the CLI as a project dependency is the recommended setup. A global install (`npm install -g @astryxdesign/cli`) is optional, and the project's own version takes precedence inside the project.

## Base CSS and theme

These steps are required for components to render correctly:

1. In the global stylesheet, import `@astryxdesign/core/reset.css` and `@astryxdesign/core/astryx.css`.
2. Run `theme add neutral` through the CLI. Neutral is the default starting point. Other available themes are butter, chocolate, gothic (dark-only), matcha, stone, and y2k. If the user has no preference, use neutral.
3. Wrap the app root in `<Theme>` and pass `themes[defaultThemeSlug]` as its theme. Import the theme map from the theme package so the slug stays in sync.

### Cascade layers

Astryx places its reset in `@layer reset` and its components in `@layer astryx-base`. Unlayered styles and later layers beat `astryx-base` regardless of specificity. If the project already has custom CSS, a legacy reset, or Tailwind, declare the layer order explicitly at the top of the global stylesheet so the order is predictable. Explain to the user why: without it, existing styles can silently override components.

## First component

Import each component from its own entry path, not from the package root:

```tsx
import Button from '@astryxdesign/core/Button';
import VStack from '@astryxdesign/core/VStack';

export function Hello() {
  return (
    <VStack gap={2}>
      <Button>Hello Astryx</Button>
    </VStack>
  );
}
```

Before using a component's props, look them up instead of guessing. Run `npx astryx component <Name>` to inspect one component, or `npx astryx component` to list them. Guessed prop names are the most common source of errors.

## Customizing styles

Astryx accepts several styling approaches. Match the one the project already uses:

- Plain CSS and `className` for simple overrides.
- Tailwind, through the bridge pattern shown in the Tailwind example app.
- CSS-in-JS.
- StyleX, the native approach. Create styles with `stylex.create()` and pass the result to a component through the `xstyle` prop.

If the project has no styling convention, prefer StyleX because it is the library's native path, and say so.

## Example apps

When the user wants a working reference, point to the example repo (github.com/meta/astryx). Pick the app that matches their stack:

- `apps/example-nextjs`: Next.js with theme CSS
- `apps/example-nextjs-stylex`: Next.js with StyleX
- `apps/example-nextjs-tailwind`: Next.js with the Tailwind bridge
- `apps/example-vite-tailwind`: Vite with the Tailwind bridge

Run `npm install` and then `npm run dev` inside the chosen app.

## CLI

Add an `astryx` script to `package.json` that runs `node_modules/@astryxdesign/cli/clients/cli/bin/astryx.mjs`. Useful commands:

- `component`: list or inspect components
- `docs`: list documentation topics
- `template --list`: list page templates
- `docs tokens`: show design tokens

Use these commands as the source of truth for the installed version. Documentation pages on the web may be newer or older than the installed packages.

## Upgrading

1. Upgrade all `@astryxdesign/*` packages to the same release with `@latest`, so they stay in lockstep.
2. Run `npx @astryxdesign/cli upgrade --from <old Core version> --apply`. Find the old version in the lockfile or `package.json` first.
3. If the package manager delays new releases, exempt the whole `@astryxdesign/*` scope. For pnpm, use `minimumReleaseAgeExclude`.
4. Rebuild and check the app visually, because a theme or token change can shift layout.

## Verification checklist

Before telling the user setup is done, confirm each item and report any that fail:

- React and react-dom are at 19.0.0 or later.
- All four packages are installed, and the `astryx` script runs.
- Reset and base CSS are imported, and the layer order is declared if other CSS exists.
- The app root is wrapped in `<Theme>`.
- The project builds and the Hello example renders a styled button.

## Reference links

- Docs home: https://astryx.atmeta.com/docs/getting-started
- Changelog: https://astryx.atmeta.com/changelog
- Repository: https://github.com/meta/astryx
- Other topics on the docs site include /docs/theme, /docs/styling, /docs/layout, /docs/tokens, /docs/migration, and /docs/working-with-ai. Read the relevant page when the task goes beyond setup.