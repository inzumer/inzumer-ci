# CLAUDE.md

`inzumer-ci`: reusable GitHub Actions workflows (`workflow_call`) and their scripts, used by every
Inzumer repository. Shared repositories follow `inzumer-<name>`; see README.md for each workflow.

- A change that breaks an input, output or behavior needs a new major tag. After merging a compatible
  one, move the current major tag to the new commit.
- Scripts and tools run from a checkout of this repository in `.inzumer-ci/` (the `ci-ref` input).
  Scripts: dependency-free Node (`.mjs`) or Bash, with `node:test` tests.
- Never `npx -y`: tools go in `tools/package.json` with an exact version, and its audit stays at 0.
- Every job has `timeout-minutes`.
- Every workflow and template must pass the GitHub Actions schema (CI runs `@action-validator/cli`).
- Update `templates/` and the README with any input change.
- Conventional Commits; branches and PRs to `main`. Never commit or push unless asked.

## Avoid

- **Circular dependencies**: a file never imports something that ends up importing it.
- **Repeated packages**: one version of each package.
- **Private copies**: what the project already installs (React, TypeScript, tokens) is a peer
  dependency. Only what nobody else uses is a normal dependency.
- **Loading more than you use**: import one by one, never a whole registry or package for one piece.
- **Own lint or format setup**: import `@inzumer/eslint` and `@inzumer/prettier` as they are. A
  missing rule goes in their repository.
