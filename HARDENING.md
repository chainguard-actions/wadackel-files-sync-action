<!-- markdownlint-disable -->

# Hardening Report: wadackel--files-sync-action/v4.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wadackel--files-sync-action/v4.2.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The local composite action .github/actions/setup-node/action.yaml points to actions by mutable version tag, not a full 40-character commit SHA: `uses: pnpm/action-setup@v5.0.0` (line 6) and `uses: actions/setup-node@v5.0.0` (line 8). Pin each one to its commit SHA, with the tag kept as a trailing comment.

Locations:

- `.github/actions/setup-node/action.yaml:6`
- `.github/actions/setup-node/action.yaml:8`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned pnpm/action-setup@v5.0.0 to fc06bc1257f339d1d5d8b3a19a8cae5388b55320 and actions/setup-node@v5.0.0 to a0853c24544627f65ddf259abe73b1d18a591444 in .github/actions/setup-node/action.yaml, keeping tags as trailing comments.

