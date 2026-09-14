# Upstream provenance and Vector packaging

- Repository: https://github.com/obra/superpowers
- Release: `v6.3.0`
- Reference revision: `b36e0829c6d0140e93cfef2ca599b1b07d4a7797`
- Imported paths: all 14 directories under `skills/`, `assets/`, and `LICENSE`.
- Package version: `6.3.0`; this is a Vector community adaptation of that release.
- License: MIT; the original copyright and permission notice are retained verbatim.

## Adaptation inventory

The upstream plugin manifest supplies authorship and icon metadata. Vector changes
catalog descriptions and repository metadata, omits the empty hook declaration
and unrelated platform terms links, and adds the marketplace entry.

The platform-specific tool reference is replaced with `vector-tools.md`; skill
links and platform examples now point to the current host's advertised tools.
The guide preserves host permission boundaries, inherited model defaults and a
sequential fallback when delegation is unavailable. Other platform references
remain as upstream reference material, not installed host integrations.

The visual companion uses an explicit `--foreground` option in managed hosts
instead of detecting another host's private environment variable. Windows
detection, explicit background selection, server implementation and authentication
remain intact. No startup hooks or external-host extensions are included.

Public wording is normalized to neutral Vector terminology, including replacing
the standalone English word for a process sequence required by the catalog text
gate. Trailing whitespace is normalized. Workflow documents and their support
scripts otherwise retain the upstream structure. Upstream tests, CI, release
automation and root development instructions are not shipped in the plugin.

This package does not claim that installation automatically runs the bootstrap
skill or enables independent agents; see README.md for compatibility limits.
