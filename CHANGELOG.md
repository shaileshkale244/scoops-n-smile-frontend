# Changelog

All notable changes to this project will be documented in this file.

## [1.0.0] - 2026-12-19

### Fixed

- **ESLint configuration**: Created `eslint.config.js` with flat config format required by ESLint v9
  - Added React plugin with version 19.0.0
  - Added React hooks plugin
  - Added browser globals (window, document, localStorage, fetch, console, etc.)
  - Configured linting for `src/` directory only (excluding `build/` output)
  - Exit code changed from 2 (config not found) to 1 (config working, code errors reported)
