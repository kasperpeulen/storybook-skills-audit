---
name: storybook-init-r4i2c4
description: Use when adding Storybook to a project that has no `storybook` dependency yet.
---

If Storybook is already installed (a `storybook` dependency in `package.json`, or a `.storybook/` directory), do not install it again: switch to `/storybook-setup`.

1. Run `npm create storybook@latest` in the project root. Use the matching package-manager command when appropriate, such as `pnpm create storybook@latest` or `yarn create storybook`. Add no flags such as `--skip-install`: it detects that an agent runs it, installs the dependencies and asks no questions.
2. Invoke the `/storybook-setup` skill to help the user set up project-specific Storybook configuration, such as the `.storybook/preview.ts` file.
