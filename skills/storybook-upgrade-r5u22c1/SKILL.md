---
name: storybook-upgrade-r5u22c1
description: Use this skill when Storybook exists but needs an upgrade.
---

Read the upgrade guide in full: https://storybook.js.org/docs/releases/upgrading.md. It gives the upgrade command for each package manager, its options, monorepo setups and troubleshooting.

The upgrade goes one major version at a time and ends with `npx storybook@latest upgrade`: from Storybook 9, run `npx storybook@10 upgrade` first.

Never run `create storybook` here: it installs Storybook in a project without one, and on top of an installed Storybook it mixes versions.
