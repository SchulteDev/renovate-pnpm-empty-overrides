# Empty `overrides:` key makes Renovate skip pnpm-workspace.yaml

## Current behavior

The `overrides:` key in `pnpm-workspace.yaml` holds only a comment, so it parses as `null`.
pnpm accepts this file, and `pnpm install` succeeds.

Renovate rejects the whole file and logs:

```
WARN: Failed to parse pnpm-workspace.yaml file
"err": {"message": "Schema error", "issues": {"overrides": "Invalid input: expected record, received null"}}
```

The `react` dependency in the default catalog is never extracted or updated, and the run still succeeds.

## Expected behavior

Renovate treats an empty `overrides:` key as absent, as pnpm does, and proposes an update for `react` in the catalog.

## Link to the Renovate Issue or Discussion

Fixed by a pull request in renovatebot/renovate (link added once it is open).
