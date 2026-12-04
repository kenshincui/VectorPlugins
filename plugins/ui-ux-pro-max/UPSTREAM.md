# Upstream provenance and Vector packaging

- Repository: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Upstream version: `2.15.0`
- Reference revision: `eceaaca451febd5d6928f7edde90809ad20d7831`
- Imported path: `.claude/skills/ui-ux-pro-max`
- Packaged path: `skills/ui-ux-pro-max`
- License: MIT; Copyright (c) 2024 Next Level Builder
- Package version: `2.15.0-vector.1`

Vector preserves the upstream `ui-ux-pro-max` core skill (`SKILL.md`,
`references/`, `data/`, and runtime Python scripts under `scripts/`) verbatim.
Development-only test suites and fixtures (`scripts/tests/`) are omitted from
the distributed plugin package to keep the bundle compact. Vector adds only the
plugin manifest, marketplace entry, README, license copy and provenance
metadata.
