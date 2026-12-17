# Contributing

1. Open an issue first for anything bigger than a typo.
2. Fork, branch from `main` (`feat/<short-name>`, `fix/<short-name>`).
3. Commit with [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
4. Run the repo's lint and tests before opening a PR (see its README).
5. Open a PR against `main`. One approving review and green CI are required to merge.

Never commit secrets. Use `.env` (git-ignored) locally and keep `.env.example` with placeholder values only.
