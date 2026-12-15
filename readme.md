# Numeric version makes Renovate skip pnpm-workspace.yaml

This is the `numeric-version` branch. The `main` branch reproduces a different bug.

## Current behavior

The `react` version in the default catalog is the unquoted number `18`.
pnpm reads it as the version `18`, and `pnpm install` succeeds.

Renovate rejects the whole file and logs:

```
WARN: Failed to parse pnpm-workspace.yaml file
"err": {"message": "Schema error", "issues": {"catalog": {"react": "Invalid input: expected string, received number"}}}
```

The `react` dependency in the catalog is never extracted or updated, and the run still succeeds.
The same happens for a number in `catalogs:` or `overrides:`.

## Expected behavior

Renovate reads the number as the version `18`, as pnpm does, and proposes an update for `react` in the catalog.

## Link to the Renovate Issue or Discussion

Fixed by a pull request in renovatebot/renovate (link added once it is open).
