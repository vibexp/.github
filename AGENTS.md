# AGENTS.md

Organization-wide default community health files for the [`vibexp`](https://github.com/vibexp) GitHub organization. Files committed here (such as `SECURITY.md`) are automatically inherited by any `vibexp` repository that does not define its own copy.

## Layout

- `SECURITY.md` — Organization-wide vulnerability disclosure policy (inherited by repos without their own `SECURITY.md`).
- `LICENSE` — MIT license.
- `.pre-commit-config.yaml` — Repository hygiene hooks.

## Development & Checks

This repository contains documentation and community health files only (no build step or CI workflows).

### Git hooks

Install hooks once after cloning:

```bash
pre-commit install --install-hooks
```

- **Commit stage (`pre-commit`)**: merge/case conflict checks, large-file guard, private-key detection, YAML syntax check, whitespace/EOF hygiene, `.env` file block, and direct-commit guard on `main`.
- **Push stage (`pre-push`)**: no additional push-stage hooks (no CI workflows to mirror).

Keep `.pre-commit-config.yaml` in sync if workflows or additional file formats are added in the future.

## Conventions

- Keep changes minimal and applicable across all `vibexp` repositories; repo-specific policies belong in their respective repositories.
- Open pull requests against `main` rather than committing directly.
