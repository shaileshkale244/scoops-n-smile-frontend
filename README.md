# scoops-n-smile-frontend

## Project Overview

Scoops n Smile is a frontend application built with React 19, MUI v6, Redux Toolkit, and Vite.

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Starts the development server at `http://localhost:5173` |
| `npm run build` | Builds the application for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Runs ESLint to check for code quality issues |

## ESLint Configuration

This project uses ESLint v9 with the flat config format (`eslint.config.js`). The configuration includes:

- React plugin with version 19.0.0
- React hooks plugin
- Browser globals for React development (`window`, `document`, `localStorage`, `fetch`, `console`, etc.)
- Linting configured for `src/` directory only

### Configuration File

- `eslint.config.js` - ESLint v9 flat config

### Lint Command

```bash
npm run lint
```

Exit code 1 indicates the config is working and ESLint is reporting code issues. Exit code 2 would indicate the configuration file is missing.

## Project Structure

- `src/` - Source code
- `build/` - Production build output
- `public/` - Public assets
- `node_modules/` - Dependencies
