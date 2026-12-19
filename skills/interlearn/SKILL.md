---
name: interlearn
description: Deprecated compatibility shim redirecting to intermem:aleph-memory (index/search/audit mode) — cross-repo docs/solutions indexing and reflect coverage audits.
user-invocable: true
---

# interlearn (Compatibility Shim)

> **Deprecated:** `interlearn:interlearn` has been consolidated into **`intermem:aleph-memory`** (`index`, `search`, and `audit` modes). Load and follow `intermem:aleph-memory` instead. `scripts/index-solutions.sh` and session hooks remain active in this plugin.

## Canonical Target

- **Primary skill:** `intermem:aleph-memory` (`index` / `audit` / `recall` modes)

## Minimal Inline Fallback

1. Run `bash "${CLAUDE_PLUGIN_ROOT}/scripts/index-solutions.sh" "$MONOREPO_ROOT"` to refresh `docs/solutions/index.json` (never auto-commit).
2. Search `docs/solutions/index.json` (tag > title > path), falling back to grep over `*/docs/solutions/*.md`.
3. Audit closed-bead reflect coverage from the workspace Beads tracker root via `bd list --status=closed` and `bd state "<bead-id>" sprint_artifacts`.
