# Changelog

## 1.0.0

- Moved to the `cohesivity-org` organization.
- Normalized the manifest version to semver, matching the Cursor plugin and Gemini CLI extension. Previously the manifest carried the embedded skill SHA.
- Cursor plugin moved to its own repository, `cohesivity-org/cohesivity-cursor-plugin`.
- Gemini CLI extension moved to its own repository, `cohesivity-org/cohesivity-gemini-extension`. This repository now ships Claude Code and Codex only.

Embeds Cohesivity skill version `01f65efd7816`:

- Synced with the live Cohesivity skill.
- Added explicit consent gates for claiming, paid resources, upgrades, and managed agents.
- Added current inbox, Railway hosting, and Steel Browser guidance.
- Kept credentials and tenant files out of the plugin package.
- Updated Inbox provisioning guidance for the shared tenant Neon project.
