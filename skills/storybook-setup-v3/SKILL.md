---
name: storybook-setup-v3
description: Use this skill when Storybook is already installed and the user wants it set up for the project, with a working `preview` file and stories for its real components. To write or update the stories of a component, use `/write-stories` instead.
---

Prerequisites:

1. Storybook is installed when `package.json` lists a `storybook` dependency, of any version, or the project has a `.storybook/` directory (hidden: `ls -a` lists it, `rg --files` does not). Only when it has neither, switch to `/storybook-init`.
2. Storybook must be 11.0 or later. An 11.0 prerelease (`11.0.0-alpha.x`, `-beta.x` or `-rc.x`) or a canary build (`0.0.0-pr-*`) also counts. If an upgrade or repair is needed, explain why and ask for approval before using `/storybook-upgrade`. Resume setup afterwards.

Run `npx storybook skills setup` on its own from the package where Storybook is installed. This prints the setup guide for the project's framework and Storybook version.

Read the full guide for details on the following tasks:

1. Match the app's styles and providers in the Storybook preview.
2. Write stories for the project's components, with mocks and interaction tests where appropriate.
3. Run the story tests and type checker. Check the guide's "Done when" list and report any remaining failures.
