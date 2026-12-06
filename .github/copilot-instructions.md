# Copilot instructions

## Repository state

- This repository is currently minimal: the only tracked source file is `README.md`.
- Do not assume an application framework, package manager, language, build system, test runner, or deployment process until the relevant files exist.
- Preserve the current repository structure unless the task explicitly calls for introducing a project layout.

## Working on changes

- Before editing, inspect the repository for existing files and conventions.
- Make the smallest complete change that satisfies the request.
- Keep unrelated files and generated artifacts unchanged.
- Update directly related documentation when code or repository usage changes.
- Use relative Markdown links with `/` separators when referencing repository files.
- Do not add dependencies or tooling solely to introduce a convention.

## Validation

- Use the narrowest available validation for the change.
- If a recognized build, test, lint, or formatting command exists, run it and report the result.
- In the current repository, no build or test command is configured. Do not claim that tests pass if none were run.
- For documentation-only changes, verify links and Markdown formatting and note when no executable tests apply.

## Git and files

- Use the existing repository style; it is currently Markdown-only.
- Check `git diff` before finishing so the final summary reflects exactly what changed.
- Never modify or reveal secrets, credentials, environment-specific values, or private data.
