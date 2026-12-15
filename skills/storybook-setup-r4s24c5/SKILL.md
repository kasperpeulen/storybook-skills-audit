---
name: storybook-setup-r4s24c5
description: Use this skill when Storybook is already installed and the user wants it set up for the project, with a working `preview` file and stories for its real components. To write or update the stories of a component, use `/write-stories` instead.
---

Prerequisites:

1. Confirm Storybook is installed (a `storybook` dependency in `package.json`, or a `.storybook/` directory). If not, switch to `/storybook-init`.
2. If Storybook is older than 11.0, tell the user that it needs an upgrade first, switch to `/storybook-upgrade`, and come back here afterwards.

Run `npx storybook skills setup` from the project root (or the Storybook package in a monorepo). It prints the setup guide for this project, which ships with the installed `storybook` package. Do not skip a step of the guide.
