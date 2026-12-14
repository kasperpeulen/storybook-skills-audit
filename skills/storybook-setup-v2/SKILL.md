---
name: storybook-setup-v2
description: Use this skill when Storybook is already installed and the user wants it set up for the project, with a working `preview` file and stories for its real components. To write or update the stories of a component, use `/write-stories` instead.
---

Prerequisites:

1. Storybook is installed when `package.json` lists a `storybook` dependency, of any version, or the project has a `.storybook/` directory (hidden: `ls -a` lists it, `rg --files` does not). Only when it has neither, switch to `/storybook-init`.
2. Storybook must be 11.0 or later. An 11.0 prerelease (`11.0.0-alpha.x`, `-beta.x` or `-rc.x`) or a canary build (`0.0.0-pr-*`) also counts. If an upgrade or repair is needed, explain why and ask for approval before using `/storybook-upgrade`. Resume setup afterwards.

From the package where Storybook is installed, run `npx storybook skills setup` on its own. Read the full project-specific guide for the installed version.

Use the guide to configure the preview, write stories for the project's components, and verify them. Check the result against the guide's "Done when" list, including passing story tests. Ask before making changes outside the requested setup.
