# Contributing to openclaw

Welcome — thank you for taking the time to contribute!

This project follows a collaborative, respectful workflow. Please read the guidelines below before opening issues or pull requests.

## Getting started
- Fork the repository and create a branch from `main`.
- Branch naming: use `dev/<type>/<short-description>`, for example `dev/bugfix/fix-typo` or `dev/feature/ai-prompt-cache`.
- Keep changes focused: one logical change per PR.

## Code style
- The project uses TypeScript. Run the linters and formatters before committing:
  - `npm ci`
  - `npm run lint`
  - `npm run format`
  - `npm test`

## Commit messages
- Use conventional commits where possible (e.g., `feat:`, `fix:`, `chore:`).

## Pull requests
- Target the `main` branch via a pull request from a feature branch.
- Provide a clear description of what the change does and why.
- Include related issue numbers when applicable.
- Ensure CI passes and add tests for new functionality.

## Reporting bugs
- Create an issue using the bug template and include reproduction steps, expected and actual behavior, and log snippets if available.

## Communication
- Be respectful and clear in comments.

Thank you for helping improve openclaw!
