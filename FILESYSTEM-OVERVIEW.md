# Filesystem Overview

## Project Summary

**codeaashu/claude-code** is an archive of the leaked source code of Anthropic's Claude Code CLI tool, discovered on 2026-03-31. Claude Code is Anthropic's official terminal CLI that lets users interact with Claude to edit files, run commands, search codebases, manage git workflows, and more. The repo preserves the original `src/` directory (~1,900 files, 512,000+ lines of TypeScript) and adds:

- An **MCP server** (`mcp-server/`) published to npm as `warrioraashuu-codemaster`, allowing any MCP-compatible client to explore the source interactively.
- A **Next.js web frontend** (`web/`) for browsing the codebase in a browser.
- Supporting **docs**, **scripts**, **prompts**, and **docker** directories.

The project is written in TypeScript, runs on Bun, and uses React + Ink for its terminal UI.

---

## Annotated Directory Tree

```
codeaashu/
│
├── .DS_Store                        # macOS metadata file (should be gitignored)
├── .claude/                         # Claude Code configuration (hidden, not expanded)
├── .github/                         # GitHub Actions CI/CD workflows (hidden, not expanded)
│
├── CONTRIBUTING.md                  # Contribution guidelines
├── Dockerfile                       # Root-level Docker image for the CLI
├── LICENSE                          # UNLICENSED (leaked source, not for redistribution)
├── README.md                        # Main project overview, architecture, setup instructions
├── Skill.md                         # Skill system documentation
├── agent.md                         # Agent system notes
├── biome.json                       # Biome linter/formatter configuration
├── bun.lock                         # Bun lockfile (root package)
├── bunfig.toml                      # Bun runtime configuration
├── gitpretty-apply.sh               # Script to apply per-file emoji commit messages
├── package-lock.json                # npm lockfile (root)
├── package.json                     # Root package manifest — @anthropic-ai/claude-code
├── server.json                      # MCP server metadata (root-level)
├── tsconfig.json                    # TypeScript config (root)
├── vercel.json                      # Vercel deployment configuration
│
├── docker/                          # Docker Compose / support configs for deployment
│
├── docs/                            # Documentation for the leaked source
│   ├── architecture.md              # Core pipeline, startup, state management
│   ├── bridge.md                    # IDE bridge (VS Code / JetBrains) protocol
│   ├── commands.md                  # All ~85 slash commands reference
│   ├── exploration-guide.md         # How to navigate the codebase
│   ├── subsystems.md                # Deep dives: Bridge, MCP, Permissions, Skills, etc.
│   └── tools.md                     # Complete catalog of ~40 agent tools
│
├── mcp-server/                      # MCP server published as `warrioraashuu-codemaster` on npm
│   ├── .gitignore
│   ├── .npmignore
│   ├── Dockerfile                   # Docker image for the MCP server
│   ├── README.md                    # MCP server setup and usage
│   ├── package-lock.json
│   ├── package.json                 # name: warrioraashuu-codemaster
│   ├── railway.json                 # Railway.app deployment config
│   ├── server.json                  # MCP server descriptor
│   ├── tsconfig.json
│   ├── api/                         # HTTP/SSE API handlers for the MCP server
│   └── src/                         # MCP server TypeScript source
│       └── index.ts                 # Main entry — registers MCP tools and starts server
│
├── prompts/                         # System prompt templates and prompt engineering files
│
├── scripts/                         # Build, dev, test, and packaging scripts
│   ├── build-bundle.ts              # Bun.build() bundler script for the CLI
│   ├── build-web.ts                 # Build script for the web frontend
│   ├── build.sh                     # Shell wrapper for builds
│   ├── bun-plugin-shims.ts          # Bun plugin for Node.js shims
│   ├── ci-build.sh                  # CI build script
│   ├── dev.ts                       # Dev mode launcher (injects MACRO defines)
│   ├── package-npm.ts               # npm packaging helper
│   ├── test-auth.ts                 # Auth flow smoke test
│   ├── test-commands.ts             # Command smoke tests
│   ├── test-mcp.ts                  # MCP integration tests
│   ├── test-services.ts             # Service integration tests
│   ├── tsconfig.json                # TypeScript config for scripts
│   └── types.d.ts                   # Type declarations for scripts
│
├── src/                             # Main leaked Claude Code source (~1,900 files)
│   ├── QueryEngine.ts               # Core LLM API engine — streaming, tool loops, token counting (~46K lines)
│   ├── Task.ts                      # Task type definitions
│   ├── Tool.ts                      # Tool base types/interfaces and input schemas (~29K lines)
│   ├── commands.ts                  # Command registry and execution (~25K lines)
│   ├── context.ts                   # System/user context collection for API calls
│   ├── cost-tracker.ts              # Token cost tracking
│   ├── costHook.ts                  # React hook for cost display
│   ├── dialogLaunchers.tsx          # Dialog/modal launchers for UI interactions
│   ├── history.ts                   # Conversation history management
│   ├── ink.ts                       # Ink render wrapper with ThemeProvider
│   ├── interactiveHelpers.tsx       # Interactive UI helper components
│   ├── main.tsx                     # Commander.js CLI definition + React/Ink renderer (~800KB)
│   ├── projectOnboardingState.ts    # Project onboarding state tracking
│   ├── query.ts                     # Main API query function — streaming, tool calls (~68K lines)
│   ├── replLauncher.tsx             # REPL session launcher
│   ├── setup.ts                     # One-time setup and configuration
│   ├── tasks.ts                     # Task registry
│   ├── tools.ts                     # Tool registry (~17K lines)
│   │
│   ├── assistant/                   # Assistant message handling
│   ├── bootstrap/                   # Module-level singletons (session ID, CWD, token counts)
│   ├── bridge/                      # IDE bridge (VS Code, JetBrains) bidirectional comms
│   ├── buddy/                       # Companion sprite Easter egg
│   ├── cli/                         # CLI argument parsing helpers
│   ├── commands/                    # ~50 slash command implementations (/commit, /review, etc.)
│   ├── components/                  # ~140 Ink UI components (Messages, PromptInput, permissions)
│   ├── constants/                   # Shared constants
│   ├── context/                     # Context gathering subsystem
│   ├── coordinator/                 # Multi-agent orchestration
│   ├── entrypoints/                 # Entry initialization (cli.tsx, init.ts)
│   ├── hooks/                       # React hooks including permission checks
│   ├── ink/                         # Ink framework helpers
│   ├── keybindings/                 # Keybinding configuration
│   ├── memdir/                      # Persistent memory directory management
│   ├── migrations/                  # Config migration scripts
│   ├── moreright/                   # Additional right-panel UI utilities
│   ├── native-ts/                   # Native TypeScript utilities
│   ├── outputStyles/                # Terminal output styling
│   ├── plugins/                     # Plugin loader and management
│   ├── query/                       # Query pipeline modules
│   ├── remote/                      # Remote session handling
│   ├── schemas/                     # Zod config schemas
│   ├── screens/                     # Full-screen UIs (Doctor, REPL, Resume)
│   ├── server/                      # Server mode
│   ├── services/                    # External service integrations (API, MCP, OAuth, LSP)
│   ├── shims/                       # Node.js compatibility shims
│   ├── skills/                      # Skill system (reusable workflows)
│   ├── state/                       # App state management (Zustand-style)
│   ├── tasks/                       # Task management subsystem
│   ├── tools/                       # ~40 agent tool implementations
│   ├── types/                       # TypeScript type definitions
│   ├── upstreamproxy/               # HTTP proxy configuration
│   ├── utils/                       # Utility functions
│   ├── vim/                         # Vim mode implementation
│   └── voice/                       # Voice input (push-to-talk)
│
└── web/                             # Next.js web frontend for browsing the source
    ├── .env.example                 # Environment variable template
    ├── .eslintrc.json               # ESLint config
    ├── next.config.ts               # Next.js configuration
    ├── package-lock.json
    ├── package.json                 # name: claude-code-web (Next.js 14)
    ├── postcss.config.js            # PostCSS config for Tailwind
    ├── tailwind.config.ts           # Tailwind CSS configuration
    ├── tsconfig.json
    ├── app/                         # Next.js App Router pages
    ├── components/                  # Reusable React components
    ├── hooks/                       # React hooks
    ├── lib/                         # Shared utilities and data fetching
    └── public/                      # Static assets
```

---

## Key Subsystems

| Directory | Role |
|-----------|------|
| `src/entrypoints/` | True CLI entrypoint (`cli.tsx`) with fast-path routing |
| `src/query.ts` | Core streaming API call + tool-call loop |
| `src/QueryEngine.ts` | Higher-level orchestrator wrapping `query()` |
| `src/tools/` | ~40 self-contained agent tool implementations |
| `src/commands/` | ~50 slash command implementations |
| `src/services/` | API client, MCP, OAuth, LSP, analytics integrations |
| `src/bridge/` | IDE extension bidirectional communication layer |
| `src/components/` | ~140 Ink terminal UI components |
| `src/state/` | Central app state (messages, tools, permissions, MCP) |
| `mcp-server/` | Standalone MCP server for interactive source exploration |
| `web/` | Next.js browser UI for exploring the codebase |
