# Filesystem Overview

- Date: 2026/06/07
- Summary: This repo (`@anthropic-ai/claude-code`, version `0.0.0-leaked`) is the leaked source of Anthropic's Claude Code CLI — a TypeScript (strict) terminal agent built on the Bun runtime with a React + Ink terminal UI, comprising ~1,900 files and 512K+ lines. The agent edits files, runs commands, searches codebases, manages git workflows, and orchestrates tools/sub-agents via the Anthropic API. Around the leaked `src/` core the repo adds: an MCP server (`mcp-server/`) for interactively exploring the source, a Next.js web UI (`web/`), Docker packaging, build/dev scripts, narrative docs, and a set of reconstruction prompts.

## Structure

```
codeaashu/
├── .DS_Store                — macOS Finder metadata artifact
├── CONTRIBUTING.md          — contribution guidelines for the repo
├── Dockerfile               — root container image build for the CLI
├── LICENSE                  — license file (UNLICENSED leaked source)
├── README.md                — project intro: leak story, architecture, MCP setup
├── Skill.md                 — skill definition/documentation markdown
├── agent.md                 — agent definition/documentation markdown
├── biome.json               — Biome lint/format configuration
├── bun.lock                 — Bun dependency lockfile for root package.json
├── bunfig.toml              — Bun runtime/registry configuration
├── gitpretty-apply.sh       — bash script applying GitPretty git-log formatting
├── package-lock.json        — npm lockfile (alongside Bun lock)
├── package.json             — root manifest: CLI deps, build/lint/typecheck scripts
├── server.json              — MCP server registry descriptor for the explorer server
├── tsconfig.json            — root TypeScript compiler configuration
├── vercel.json              — Vercel deployment configuration
├── .git/                    — Git version-control metadata   (dot-folder leaf, not expanded)
├── .github/                 — GitHub repo config (funding metadata)   (dot-folder leaf, not expanded)
├── docker/                  — Docker Compose packaging for the CLI   (expanded)
│   ├── .dockerignore        — files excluded from the docker build context
│   ├── Dockerfile           — container image build definition
│   ├── docker-compose.yml   — multi-service compose stack for running the CLI
│   └── entrypoint.sh        — container entrypoint validating env vars and launching
├── docs/                    — narrative architecture/reference documentation   (expanded)
│   ├── architecture.md      — core pipeline, startup, state, rendering, data flow
│   ├── bridge.md            — Bridge/IDE remote-control subsystem deep dive
│   ├── commands.md          — reference for all ~85 slash commands by category
│   ├── exploration-guide.md — how to navigate the codebase (study paths, greps)
│   ├── subsystems.md        — deep dives: MCP, permissions, plugins, skills, tasks
│   └── tools.md             — catalog of all ~40 agent tools and permission model
├── mcp-server/              — standalone MCP server for exploring this source   (expanded)
│   ├── .gitignore           — ignore rules for the MCP server package
│   ├── .npmignore           — files excluded from the published npm package
│   ├── Dockerfile           — container image for the MCP server
│   ├── README.md            — MCP server install/usage documentation
│   ├── package-lock.json    — npm lockfile for the MCP server
│   ├── package.json         — MCP server manifest (warrioraashuu-codemaster)
│   ├── railway.json         — Railway deployment config for the HTTP server
│   ├── server.json          — MCP registry descriptor for the server
│   ├── tsconfig.json        — TypeScript config for the MCP server build
│   ├── api/                 — serverless HTTP entry adapters   (expanded)
│   │   ├── index.ts         — serverless function entrypoint
│   │   └── vercelApp.ts     — Vercel app wiring for the HTTP/SSE server
│   └── src/                 — MCP server implementation   (expanded)
│       ├── http.ts          — HTTP + SSE transport server
│       ├── index.ts         — STDIO transport entrypoint
│       ├── index.ts.new     — work-in-progress revised entrypoint
│       └── server.ts        — core MCP server: tools to browse/search the source
├── prompts/                 — numbered reconstruction/build prompt guides   (expanded)
│   ├── 00-overview.md       — overview of the rebuild prompt sequence
│   ├── 01-install-bun-and-deps.md — install Bun and dependencies
│   ├── 02-runtime-shims.md  — runtime shim setup
│   ├── 03-build-config.md   — build configuration
│   ├── 04-fix-mcp-server.md — MCP server fixes
│   ├── 05-env-and-auth.md   — environment and authentication setup
│   ├── 06-ink-react-terminal-ui.md — Ink/React terminal UI
│   ├── 07-tool-system.md    — tool system reconstruction
│   ├── 08-command-system.md — command system reconstruction
│   ├── 09-query-engine.md   — query engine reconstruction
│   ├── 10-context-and-prompts.md — context and prompt building
│   ├── 11-mcp-integration.md — MCP integration
│   ├── 12-services-layer.md — services layer
│   ├── 13-bridge-ide.md     — Bridge/IDE integration
│   ├── 14-dev-runner.md     — dev runner setup
│   ├── 15-production-bundle.md — production bundling
│   └── 16-testing.md        — testing setup
├── scripts/                 — build, dev, and test-harness scripts   (expanded)
│   ├── build-bundle.ts      — bundles the CLI entrypoint (Bun build)
│   ├── build-web.ts         — builds the web UI bundle
│   ├── build.sh             — shell wrapper around the build
│   ├── bun-plugin-shims.ts  — Bun build plugin injecting runtime shims
│   ├── ci-build.sh          — CI build script
│   ├── dev.ts               — dev runner launching the CLI with defines
│   ├── package-npm.ts       — packages the CLI for npm publishing
│   ├── test-auth.ts         — manual test harness for auth
│   ├── test-commands.ts     — manual test harness for commands
│   ├── test-mcp.ts          — manual test harness for MCP
│   ├── test-services.ts     — manual test harness for services
│   ├── tsconfig.json        — TypeScript config for the scripts
│   └── types.d.ts           — ambient type declarations for scripts
├── src/                     — leaked Claude Code CLI source core   (expanded; large — annotated by subtree)
│   ├── QueryEngine.ts       — high-level conversation orchestrator over query()
│   ├── Task.ts              — task type/model definitions
│   ├── Tool.ts              — Tool interface + tool lookup utilities
│   ├── commands.ts          — slash-command registry assembly
│   ├── context.ts           — builds system/user context (git, date, CLAUDE.md)
│   ├── cost-tracker.ts      — tracks token/cost usage per session
│   ├── costHook.ts          — cost-tracking hook wiring
│   ├── dialogLaunchers.tsx  — launchers for interactive Ink dialogs
│   ├── history.ts           — conversation/session history management
│   ├── ink.ts               — Ink render wrapper with theme injection
│   ├── interactiveHelpers.tsx — shared interactive REPL helper logic
│   ├── main.tsx             — Commander.js CLI definition (~800KB; all subcommands)
│   ├── projectOnboardingState.ts — first-run project onboarding state
│   ├── query.ts             — core API query loop and tool-call processing
│   ├── replLauncher.tsx     — launches the interactive REPL screen
│   ├── setup.ts             — one-time setup/initialization logic
│   ├── tasks.ts             — task helpers
│   ├── tools.ts             — tool registry assembling the active tool list
│   ├── assistant/           — assistant-message handling logic
│   ├── bootstrap/           — module-level session-global singletons (state.ts)
│   ├── bridge/              — Bridge/remote-control mode (API, sessions, JWT, transport)
│   ├── buddy/               — "buddy" companion feature logic
│   ├── cli/                 — CLI I/O: handlers, transports, print, structured/remote IO
│   ├── commands/            — ~85 slash-command implementations (one folder per command)
│   ├── components/          — React/Ink terminal UI components (permissions, messages, dialogs, design-system)
│   ├── constants/           — shared constants (tool whitelists, etc.)
│   ├── context/             — context-building helpers
│   ├── coordinator/         — multi-agent coordinator mode
│   ├── entrypoints/         — true CLI entrypoints (cli.tsx, init.ts, mcp.ts, sdk/)
│   ├── hooks/               — runtime hooks (notifs, tool-permission handlers)
│   ├── ink/                 — Ink framework internals (components, events, hooks, layout, termio)
│   ├── keybindings/         — keyboard binding definitions
│   ├── memdir/              — memory-directory storage logic
│   ├── migrations/          — config/data migration routines
│   ├── moreright/           — supplemental right-panel UI logic
│   ├── native-ts/           — pure-TS reimplementations (color-diff, file-index, yoga-layout)
│   ├── outputStyles/        — output-style/formatting presets
│   ├── plugins/             — plugin system + bundled plugins
│   ├── query/               — query-pipeline helpers
│   ├── remote/              — remote-session helpers
│   ├── schemas/             — shared schema definitions
│   ├── screens/             — top-level Ink screens (REPL, Doctor, ResumeConversation)
│   ├── server/              — embedded web/auth server
│   ├── services/            — service layer (api, mcp, oauth, lsp, compact, memory, voice, etc.)
│   ├── shims/               — runtime polyfills/shims
│   ├── skills/              — skill system + bundled skills
│   ├── state/               — central AppState store, selectors, providers
│   ├── tasks/               — task backends (LocalAgent, LocalShell, RemoteAgent, Dream, Teammate)
│   ├── tools/               — ~60 built-in tool implementations (one folder per tool)
│   ├── types/               — TypeScript type defs + generated protobuf event types
│   ├── upstreamproxy/       — upstream API proxy/relay logic
│   ├── utils/               — large shared utility layer (git, auth, mcp, sandbox, model, telemetry, ...)
│   ├── vim/                 — vim-mode editing support
│   └── voice/               — voice-mode input support
└── web/                     — Next.js web UI for the CLI (chat, file viewer, settings)   (expanded)
    ├── .env.example         — example environment variables for the web app
    ├── .eslintrc.json       — ESLint config for the web app
    ├── next.config.ts       — Next.js build/runtime configuration
    ├── package-lock.json    — npm lockfile for the web app
    ├── package.json         — web app manifest (Next.js, React, Radix UI, Tailwind)
    ├── postcss.config.js    — PostCSS configuration (Tailwind)
    ├── tailwind.config.ts   — Tailwind CSS theme configuration
    ├── tsconfig.json        — TypeScript config for the web app
    ├── app/                 — Next.js App Router entry (layout, page, api/, globals.css)
    ├── components/          — web UI components (chat, tools, settings, mobile, a11y, ...)
    ├── hooks/               — React hooks (theme, notifications, shortcuts, collaboration)
    ├── lib/                 — web libs (api client, export, search, collaboration, workers, ink-compat)
    └── public/              — static assets (manifest.json, .gitkeep)
```
