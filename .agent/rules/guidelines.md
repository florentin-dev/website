---
trigger: always_on
---

# Agent Rules & Guidelines

## 1. Core Philosophy: The "Solo Dev" Velocity

This repository is optimized for a **single developer** maintaining a high-traffic, high-performance website with **minimal effort** (< 4 hours/month).

- **Simplicity > Complexity**: Avoid over-engineering. Use standard, well-documented solutions.
- **Bun-First**: ALL tooling must use Bun. No Node.js, no npm, no yarn.
- **Zero-Config**: Prefer tools that require little to no configuration.
- **Automated**: If it can be automated, it should be.

## 2. Technology Stack

- **Runtime**: [Bun](https://bun.sh) (Strictly enforced)
- **Framework**: [Astro](https://astro.build) (Server-side Rendering)
- **Edge Platform**: [Cloudflare Workers](https://workers.cloudflare.com)
- **Styling**: [Tailwind CSS](https://tailwindcss.com) (Utility-first)
- **Package Manager**: `bun install`

## 3. Development Rules

### 3.1. Bun-First Workflow

- **Install**: `bun install`
- **Dev Server**: `bun run dev`
- **Build**: `bun run build`
- **Deploy**: `bun run deploy`
- **Scripts**: Use `bun run <script>` for everything.
- **Exec**: Use `bunx` instead of `npx`.

### 3.2. Coding Standards

- **Functional**: Prefer functional programming patterns where appropriate.
- **Typed**: TypeScript is mandatory. No `any`.
- **Concise**: Write code that is easy to read and delete.
- **Tailwind**: Use Tailwind utility classes directly in markup. Avoid `@apply` unless absolutely necessary for reusability.
- **Components**: Keep Astro components small and focused.

### 3.3. Cloudflare Specifics

- **SSR**: The app runs on the Edge. Avoid Node.js specific APIs (fs, path, etc.) in runtime code.
- **Bindings**: Use `wrangler.jsonc` for configuring bindings (KV, D1, R2).
- **Platform Proxy**: Use `platformProxy` in `astro.config.mjs` for local development parity.

## 4. Maintenance & Operations

- **Updates**: Keep dependencies updated. `bun update`.
- **Linting**: Strict linting to catch errors early.
- **Testing**: Focus on integration tests that verify critical paths.

## 5. AI Interaction Guidelines

- **Context**: Always read `README.md` and `package.json` first.
- **Brevity**: Provide concise, actionable code snippets.
- **Safety**: Never run destructive commands without confirmation.
- **Verification**: Always verify changes with a build or test run.
