# MapTiler SDK JS - AI Agent & Automation Guidelines

This document provides instructions for AI agents and automated scheduled tasks (e.g., CI/CD pipelines) working with the MapTiler SDK JS repository.

## Overview
MapTiler SDK JS is a map SDK tailored for MapTiler Cloud, extending MapLibre GL JS.
- **Language**: TypeScript / JavaScript
- **Package Manager**: npm
- **Build Tool**: Vite, TypeScript (tsc)
- **Test Framework**: Vitest (unit tests), Playwright (e2e tests)
- **Linter**: ESLint, Prettier

## Commands & Scripts

Always run `npm ci` first when setting up the environment.

Available commands (found in `package.json`):
- **Linting**:
  - `npm run lint` (Checks for lint errors)
  - `npm run lint:fix` (Fixes lint errors)
- **Testing**:
  - `npm run test` (Runs unit tests using Vitest)
  - `npm run test:watch` (Runs unit tests in watch mode)
  - `npm run e2e:local` (Runs e2e tests using Playwright locally)
- **Building**:
  - `npm run build` (Builds the entire project - ES, UMD, and CSS)
  - `npm run build-css` (Builds just the CSS)
- **Documentation**:
  - `npm run doc` (Generates TypeDoc documentation)

## Instructions for AI Agents

1. **Modify Source Files, Not Build Artifacts**:
   - Source files are primarily located in the `src` directory.
   - **DO NOT** edit files in the `dist` or `build` directories. These are automatically generated.
   - Always edit the `.ts` source files.
   - For styles, edit `src/style/style_template.css` or other source CSS files, do not edit `dist/maptiler-sdk.css` directly.

2. **Verify Your Work**:
   - After making changes to a file, always verify the modifications by reading the file or using bash tools (e.g., `cat`, `grep`).
   - Run `npm run lint` to ensure no styling rules were broken.
   - Run `npm run test` to make sure existing functionality isn't broken. If you add new functionality, try to add corresponding tests in the `test` directory.
   - After editing source files, you may need to run `npm run build` to regenerate the artifacts before concluding your work, although tests usually run against source files.

3. **Dependencies**:
   - Make sure to review `package.json` if you encounter missing module errors. Use `npm install` for dependencies only when instructed to add new packages.

## Instructions for Automated Scheduled Tasks (CI/CD)

For any CI pipeline or scheduled task, the following steps are recommended:

1. **Setup & Install**:
   ```bash
   npm ci
   ```
2. **Lint & Typecheck**:
   ```bash
   npm run lint
   npm run ts-typecheck
   ```
3. **Unit Tests**:
   ```bash
   npm run test
   ```
4. **Build**:
   ```bash
   npm run build
   ```
5. **E2E Tests** (if applicable in CI environment):
   ```bash
   npm run e2e:ci
   ```
