# Dependency Overview

This repository contains three independently-packaged components, each with their own `package.json` and dependencies.

---

## 1. Root Package — `@anthropic-ai/claude-code`

**File:** `package.json`  
**Runtime:** Bun >= 1.1.0  
**Type:** ESM (`"type": "module"`)

### Production Dependencies

| Package | Version | Purpose |
|---------|---------|--------|
| `@anthropic-ai/sdk` | ^0.39.0 | Official Anthropic API client — streaming, tool calls |
| `@commander-js/extra-typings` | ^13.1.0 | CLI argument parsing with full TypeScript types |
| `@growthbook/growthbook` | ^1.4.0 | Feature flags (GrowthBook) |
| `@modelcontextprotocol/sdk` | ^1.12.1 | Model Context Protocol client/server SDK |
| `@opentelemetry/api` | ^1.9.0 | OpenTelemetry tracing API |
| `@opentelemetry/api-logs` | ^0.57.0 | OpenTelemetry logs API |
| `@opentelemetry/core` | ^1.30.0 | OpenTelemetry core utilities |
| `@opentelemetry/sdk-logs` | ^0.57.0 | OpenTelemetry logs SDK |
| `@opentelemetry/sdk-metrics` | ^1.30.0 | OpenTelemetry metrics SDK |
| `@opentelemetry/sdk-trace-base` | ^1.30.0 | OpenTelemetry tracing SDK |
| `@xterm/addon-fit` | ^0.10.0 | xterm.js terminal fit addon |
| `@xterm/addon-search` | ^0.15.0 | xterm.js search addon |
| `@xterm/addon-unicode11` | ^0.8.0 | xterm.js Unicode 11 addon |
| `@xterm/addon-web-links` | ^0.11.0 | xterm.js web links addon |
| `@xterm/addon-webgl` | ^0.18.0 | xterm.js WebGL renderer addon |
| `@xterm/xterm` | ^5.5.0 | xterm.js terminal emulator |
| `auto-bind` | ^5.0.1 | Auto-bind class methods |
| `axios` | ^1.7.0 | HTTP client for service calls |
| `chalk` | ^5.4.0 | Terminal string styling |
| `chokidar` | ^4.0.0 | File system watcher |
| `cli-boxes` | ^3.0.0 | ASCII box drawing for terminal UI |
| `code-excerpt` | ^4.0.0 | Extract code excerpts for display |
| `diff` | ^7.0.0 | Text diff utilities |
| `execa` | ^9.5.0 | Cross-platform child process execution |
| `figures` | ^6.1.0 | Unicode symbols for terminals |
| `fuse.js` | ^7.0.0 | Fuzzy search library |
| `highlight.js` | ^11.11.0 | Syntax highlighting |
| `ignore` | ^6.0.0 | .gitignore-style pattern matching |
| `lodash-es` | ^4.17.21 | Utility functions (ESM build) |
| `marked` | ^15.0.0 | Markdown parsing |
| `node-pty` | ^1.1.0 | Native pseudo-terminal (for BashTool) |
| `p-map` | ^7.0.0 | Promise concurrency control |
| `picomatch` | ^4.0.0 | Glob pattern matching |
| `proper-lockfile` | ^4.1.2 | File locking for concurrency safety |
| `qrcode` | ^1.5.0 | QR code generation (for auth flows) |
| `react` | ^19.0.0 | React 19 (used with Ink for terminal UI) |
| `react-reconciler` | ^0.31.0 | React reconciler (Ink custom renderer) |
| `semver` | ^7.6.0 | Semantic version parsing/comparison |
| `stack-utils` | ^2.0.6 | Stack trace parsing |
| `strip-ansi` | ^7.1.0 | Strip ANSI escape codes |
| `supports-hyperlinks` | ^3.1.0 | Detect terminal hyperlink support |
| `tree-kill` | ^1.2.2 | Kill process trees |
| `type-fest` | ^4.30.0 | TypeScript utility types |
| `undici` | ^7.3.0 | HTTP/1.1 and HTTP/2 client |
| `usehooks-ts` | ^3.1.0 | React hooks collection |
| `wrap-ansi` | ^9.0.0 | Word-wrap ANSI-escaped strings |
| `ws` | ^8.18.0 | WebSocket client/server (bridge mode) |
| `yaml` | ^2.6.0 | YAML parsing and serialization |
| `zod` | ^3.24.0 | Schema validation |

### Dev Dependencies

| Package | Version | Purpose |
|---------|---------|--------|
| `@biomejs/biome` | ^1.9.0 | Linter and formatter |
| `@types/diff` | ^7.0.0 | TypeScript types for `diff` |
| `@types/lodash-es` | ^4.17.12 | TypeScript types for `lodash-es` |
| `@types/node` | ^22.10.0 | Node.js type definitions |
| `@types/picomatch` | ^3.0.0 | TypeScript types for `picomatch` |
| `@types/proper-lockfile` | ^4.1.4 | TypeScript types for `proper-lockfile` |
| `@types/react` | ^19.0.0 | React type definitions |
| `@types/semver` | ^7.5.8 | TypeScript types for `semver` |
| `@types/stack-utils` | ^2.0.3 | TypeScript types for `stack-utils` |
| `@types/ws` | ^8.5.0 | TypeScript types for `ws` |
| `esbuild` | ^0.25.0 | Fast JavaScript bundler (used by build scripts) |
| `typescript` | ^5.7.0 | TypeScript compiler |

---

## 2. MCP Server — `warrioraashuu-codemaster`

**File:** `mcp-server/package.json`  
**Published:** [`warrioraashuu-codemaster`](https://www.npmjs.com/package/warrioraashuu-codemaster) on npm  
**Runtime:** Node.js (ESM)

A standalone MCP server that exposes tools for interactively exploring the leaked Claude Code source. Supports STDIO, HTTP, and SSE transports.

### Production Dependencies

| Package | Version | Purpose |
|---------|---------|--------|
| `@modelcontextprotocol/sdk` | ^1.12.1 | MCP protocol implementation |
| `express` | ^4.21.0 | HTTP server for SSE/HTTP transport |

### Dev Dependencies

| Package | Version | Purpose |
|---------|---------|--------|
| `@types/express` | ^5.0.0 | TypeScript types for Express |
| `@types/node` | ^22.0.0 | Node.js type definitions |
| `tsx` | ^4.19.0 | TypeScript execution for dev mode |
| `typescript` | ^5.7.0 | TypeScript compiler |

---

## 3. Web Frontend — `claude-code-web`

**File:** `web/package.json`  
**Framework:** Next.js 14 (App Router)  
**Runtime:** Node.js

A browser-based frontend for exploring the Claude Code source, built with Next.js, Tailwind CSS, and Radix UI.

### Production Dependencies

| Package | Version | Purpose |
|---------|---------|--------|
| `next` | ^14.2.0 | Next.js App Router framework |
| `react` | ^18.3.0 | React 18 |
| `react-dom` | ^18.3.0 | React DOM renderer |
| `zustand` | ^4.5.0 | Lightweight state management |
| `swr` | ^2.2.0 | Data fetching with stale-while-revalidate |
| `@radix-ui/react-collapsible` | ^1.1.0 | Accessible collapsible component |
| `@radix-ui/react-dialog` | ^1.1.0 | Accessible dialog/modal |
| `@radix-ui/react-dropdown-menu` | ^2.1.0 | Accessible dropdown menu |
| `@radix-ui/react-scroll-area` | ^1.1.0 | Custom scrollbar component |
| `@radix-ui/react-select` | ^2.1.0 | Accessible select component |
| `@radix-ui/react-separator` | ^1.1.0 | Visual separator |
| `@radix-ui/react-slot` | ^1.1.0 | Slot component for composition |
| `@radix-ui/react-switch` | ^1.1.0 | Accessible toggle switch |
| `@radix-ui/react-tabs` | ^1.1.0 | Accessible tabs |
| `@radix-ui/react-toast` | ^1.2.0 | Toast notification |
| `@radix-ui/react-tooltip` | ^1.1.0 | Accessible tooltip |
| `@tanstack/react-virtual` | ^3.8.0 | Virtual scrolling for large lists |
| `framer-motion` | ^11.0.0 | Animation library |
| `lucide-react` | ^0.400.0 | Icon library |
| `shiki` | ^1.10.0 | Syntax highlighting (VS Code-quality) |
| `react-markdown` | ^9.0.0 | Markdown rendering in React |
| `remark-gfm` | ^4.0.0 | GitHub Flavored Markdown plugin |
| `nanoid` | ^5.0.0 | Unique ID generation |
| `class-variance-authority` | ^0.7.0 | CSS class variant management |
| `clsx` | ^2.1.0 | Conditional className utility |
| `tailwind-merge` | ^2.3.0 | Tailwind class merging |

### Dev Dependencies

| Package | Version | Purpose |
|---------|---------|--------|
| `@next/bundle-analyzer` | ^14.2.0 | Bundle size analysis |
| `@types/node` | ^20 | Node.js type definitions |
| `@types/react` | ^18 | React type definitions |
| `@types/react-dom` | ^18 | React DOM type definitions |
| `eslint` | ^8 | JavaScript/TypeScript linter |
| `eslint-config-next` | ^14.2.0 | Next.js ESLint configuration |
| `postcss` | ^8 | CSS post-processor |
| `tailwindcss` | ^3.4.0 | Utility-first CSS framework |
| `autoprefixer` | ^10 | CSS vendor prefix automation |
| `typescript` | ^5 | TypeScript compiler |

---

## Lockfiles

| File | Package Manager |
|------|----------------|
| `bun.lock` | Bun (root package) |
| `package-lock.json` | npm (root, for npm compatibility) |
| `mcp-server/package-lock.json` | npm (MCP server) |
| `web/package-lock.json` | npm (web frontend) |
