# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common Development Commands

### Building and Testing

```bash
# Install dependencies
npm install

# Build all packages
npm run build

# Build everything including sandbox and vscode extension
npm run build:all

# Run from source (after building)
npm start

# Run in debug mode
npm run debug

# Run comprehensive checks before submitting (REQUIRED)
npm run preflight
```

### Testing

```bash
# Run unit tests
npm run test

# Run unit tests for CI (includes script tests)
npm run test:ci

# Run integration tests (e2e)
npm run test:e2e

# Run all integration tests (no sandbox, docker, podman)
npm run test:integration:all

# Run specific integration test files
npm run test:e2e list_directory write_file

# Run single test by name pattern
npm run test:e2e -- --test-name-pattern "reads a file"

# Deflake a new integration test (run at least 5 times before submitting)
npm run deflake -- --runs=5 --command="npm run test:e2e -- -- --test-name-pattern '<test-name>'"

# Keep test output for debugging
KEEP_OUTPUT=true npm run test:e2e

# Verbose test output
VERBOSE=true npm run test:e2e
```

### Linting and Formatting

```bash
# Run linter
npm run lint

# Auto-fix linting issues
npm run lint:fix

# Format code
npm run format

# Type check all packages
npm run typecheck
```

### Sandboxing

```bash
# Build sandbox container
npm run build:sandbox

# Enable sandboxing (set in ~/.env or project .env)
export GEMINI_SANDBOX=true  # or =docker or =podman

# Build bundle for integration tests
npm run bundle
```

## Repository Architecture

### Monorepo Structure

This is a **npm workspaces** monorepo with packages in `packages/`:

- **`packages/cli`**: Frontend terminal interface (UI layer)
  - Handles user input, rendering, history management
  - Built with Ink (React for CLIs)
  - Entry point: `packages/cli/src/gemini.tsx`

- **`packages/core`**: Backend orchestration engine
  - Manages Gemini API communication
  - Tool registration and execution
  - State management for conversations
  - Agent system implementation
  - Tool implementations in `packages/core/src/tools/`

- **`packages/vscode-ide-companion`**: VS Code companion extension

- **`packages/a2a-server`**: A2A server implementation (experimental)

- **`packages/test-utils`**: Shared testing utilities

### Key Architectural Patterns

**CLI ↔ Core Separation**: The CLI package (frontend) is cleanly separated from the Core package (backend). CLI handles display and user interaction; Core handles API calls, tool execution, and business logic.

**Tool System**: Tools are modular capabilities that extend the Gemini model's abilities:
- File operations: `read-file.ts`, `edit.ts`, `glob.ts`, `grep.ts`, `ls.ts`
- Shell execution: `shell.ts`
- Web capabilities: `web-fetch.ts`
- MCP integration: `mcp-tool.ts`, `mcp-client.ts`, `mcp-client-manager.ts`
- Smart editing: `smart-edit.ts`
- Tool registry: `tool-registry.ts`

**Agent System**: Located in `packages/core/src/agents/` - implements autonomous multi-step task handling.

**Configuration**: Settings managed via:
- `~/.gemini/settings.json` for global config
- `.gemini/` directory in projects for project-specific settings
- `GEMINI.md` files for context hierarchy (global, project root, subdirectories)

**Sandboxing**: Multiple sandboxing strategies:
- macOS Seatbelt profiles (`.sb` files in `packages/cli/src/utils/`)
- Docker/Podman container-based sandboxing
- Configurable via `GEMINI_SANDBOX` environment variable

## Development Workflow

### Before Starting Work

1. Ensure Node.js `~20.19.0` for development (`>=20` for production)
2. Fork and create a new branch
3. Check for existing issues or create one
4. Read `GEMINI.md` for coding conventions (React, TypeScript, testing)

### Making Changes

1. Build first: `npm run build`
2. Make changes in appropriate package under `packages/`
3. Write or update tests (Vitest framework)
4. For integration tests: `npm run bundle` then test
5. Run `npm run preflight` before committing

### Testing Strategy

- **Unit tests**: Co-located with source files (`*.test.ts`, `*.test.tsx`)
- **Integration tests**: In `integration-tests/` directory, test the bundled CLI end-to-end
- **Mocking**: Uses Vitest `vi` API extensively
- **React components**: Use `ink-testing-library`
- **New integration tests**: Must be deflaked (5+ runs) before submission

### Pull Request Guidelines

- Link to an existing issue (required)
- Keep PRs small and focused (single issue/feature)
- Run `npm run preflight` (must pass)
- Update documentation in `/docs` if user-facing changes
- Follow Conventional Commits for commit messages
- Frontend changes in `packages/cli`: Consider running `/review-frontend <PR_NUMBER>`

## Important Implementation Details

### Import Restrictions

ESLint enforces restrictions on relative imports between packages. Follow existing patterns for cross-package imports.

### Node.js Version

- **Development**: Requires `~20.19.0` due to upstream dependency constraints
- **Production**: Works with any `>=20.0.0`

### Bundle vs Build

- `npm run build`: Compiles TypeScript to JavaScript for all packages
- `npm run bundle`: Creates the final distributable bundle (required for integration tests)
- Always run `npm run bundle` before running integration tests if code changed

### Sandboxing Profiles

Six built-in macOS Seatbelt profiles:
- `{permissive,restrictive}-{open,closed,proxied}`
- Custom profiles can be added as `.gemini/sandbox-macos-<profile>.sb`

### MCP (Model Context Protocol)

MCP servers extend CLI capabilities. Configured in `~/.gemini/settings.json`. See `packages/core/src/mcp/` for implementation.

### Context Files (GEMINI.md)

Hierarchical context system loads from:
1. Global: `~/.gemini/GEMINI.md`
2. Project root and ancestors (up to `.git`)
3. Subdirectories (respects `.gitignore` and `.geminiignore`)

Supports imports with `@file.md` syntax.

### Development Tracing

Enable detailed OpenTelemetry traces for debugging:
```bash
GEMINI_DEV_TRACING=true gemini
```

View traces with Jaeger (`npm run telemetry -- --target=local`) or Genkit (`npm run telemetry -- --target=genkit`).

Use `runInDevTraceSpan()` from `@google/gemini-cli-core` to instrument code.

## Common Tasks

### Adding a New Tool

1. Create tool implementation in `packages/core/src/tools/`
2. Add tool schema and execution logic
3. Register in `tool-registry.ts`
4. Write unit tests (co-located `*.test.ts`)
5. Write integration tests in `integration-tests/`

### Modifying React UI

1. Components in `packages/cli/src/ui/`
2. Follow React guidelines in `GEMINI.md` (Hooks, functional components, no useEffect for state updates)
3. Test with `ink-testing-library`
4. Consider running `/review-frontend` for automated review

### Updating Documentation

1. Edit files in `/docs` directory
2. Update `docs/sidebar.json` if adding new pages
3. Follow Google Developer Documentation Style Guide
4. Run `npm run preflight` (includes doc linting)

### Debugging

**VS Code**: Press `F5` or use "Attach" configuration after `npm run debug`

**React DevTools**:
```bash
DEV=true npm start
npx react-devtools@4.28.5
```

**Sandbox debugging**:
```bash
DEBUG=1 gemini
```

### Working with Integration Tests

1. Build bundle: `npm run bundle`
2. Run tests: `npm run test:e2e`
3. For new tests: Deflake with 5+ runs
4. Keep output for debugging: `KEEP_OUTPUT=true npm run test:e2e`
5. Regenerate model responses: `REGENERATE_MODEL_GOLDENS=true npm run test:e2e` (review for sensitive info)

## Release and Publishing

- Preview releases: Tuesdays 23:59 UTC (tag: `@preview`)
- Stable releases: Tuesdays 20:00 UTC (tag: `@latest`)
- Nightly releases: Daily 00:00 UTC (tag: `@nightly`)
- Version script: `npm run release:version`
- Publish: `npm publish --workspaces` (after authentication)

## File Locations Reference

- ESLint config: `eslint.config.js`
- TypeScript configs: `tsconfig.json` in each package
- Vitest configs: `vitest.config.ts` in each package
- Git hooks: `.husky/` (installed via `npm run prepare`)
- Build scripts: `scripts/` directory
- Documentation: `docs/` directory
- Integration tests: `integration-tests/`
- Sandbox Dockerfile: Default or `.gemini/sandbox.Dockerfile` for custom
