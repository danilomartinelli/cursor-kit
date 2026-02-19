# Cursor Kit

> Comprehensive AI Agent Capability Expansion Toolkit — 20 Agents, 37 Skills, 11 Commands

Cursor Kit is a modular system of specialist agents, domain-specific skills, and slash commands that expand AI capabilities for full-stack development. Describe what you want, and the toolkit orchestrates the right agents with the right knowledge to build it.

---

## Quick Start

```
agents/       20 specialist agents
commands/     11 slash commands
rules/        Global behavior rules
skills/       37 domain-specific knowledge modules
mcp.json      MCP server configuration
```

---

## Guide

### 1. Structured Brainstorming

Explore multiple approaches before writing code.

```
/brainstorm authentication system for my SaaS app
```

The agent generates **3+ options** with pros, cons, and effort estimates. No code is written — ideas only. You make the final decision, then move to `/create` or `/enhance` to implement.

**Tips:** Be specific about constraints ("Must support SSR", "Needs offline mode"). Ask follow-ups before committing.

---

### 2. Project Planning

Create detailed implementation plans before writing code.

```
/plan e-commerce site with cart and checkout
```

Uses the `project-planner` agent to ask clarifying questions (Socratic Gate), then generates `docs/PLAN-{slug}.md` with full task breakdown and agent assignments. **No code is written** — planning only.

**Tips:** Answer questions thoroughly for a better plan. Edit the generated plan before implementation.

---

### 3. Create New Application

Build complete applications from scratch.

```
/create e-commerce site with product listing and cart
```

The creation wizard analyzes your request, determines the tech stack, creates a plan, then orchestrates specialist agents (database-architect, backend-specialist, frontend-specialist) to build the app in parallel. Ends with a running preview.

**Tips:** Be specific ("E-commerce with Stripe" beats "online store"). Start with an MVP and use `/enhance` to iterate.

---

### 4. Add a New Feature

Safely add functionality to an existing codebase.

```
/enhance add dark mode toggle
```

Unlike `/create` which builds from scratch, `/enhance` surgically adds features without breaking existing code. It analyzes the current project state, plans the changes, coordinates agents for the vertical slice (database, backend, frontend, testing), then verifies integration.

**Tips:** Use `checklist.py` to prevent bundle bloat. Keep new components isolated to minimize side effects.

---

### 5. Advanced UI Design

Create high-quality UI with searchable design intelligence.

```
/ui-ux-pro-max Create a landing page for a pet grooming service
with claymorphism cards, service packages, and testimonials.
Use playful warm colors.
```

Powered by a searchable database of 50+ styles, 97 color palettes, 57 font pairings, and 99 UX guidelines. Generates a complete design system (colors, typography, effects, anti-patterns) before building. Supports 10 tech stacks.

**Tips:** Use specific style keywords ("glassmorphism dark mode with neon accents"). Explicitly list sections ("Hero, Features, Pricing, FAQ").

---

### 6. Systematic Debugging

Solve complex issues with a rigorous investigation protocol.

```
/debug Login returns 403 even with correct credentials
```

Enforces a 4-phase protocol: **Discovery** (gather facts, logs, reproduction steps) → **Hypothesis** (rank causes by likelihood) → **Verification** (test each hypothesis systematically) → **Resolution** (fix + regression test). Prevents guess-driven development.

**Tips:** Paste the exact error message or stack trace. Ask the agent to re-run the reproduction case to confirm the fix.

---

### 7. Test Generation

Generate and run tests for your code.

```
/test src/services/auth.ts
/test coverage
/test watch
```

Analyzes code to identify functions, edge cases, and dependencies to mock. Generates test suites following the project's test framework (Jest, Vitest, etc.) with the Arrange-Act-Assert pattern. Supports running, generating, coverage reports, and watch mode.

**Tips:** Focus on testing behavior, not implementation. Always test errors, empty inputs, and boundary conditions.

---

### 8. Preview Management

Manage your local development server.

```
/preview start
/preview stop
/preview
```

Start, stop, restart, or health-check your local dev server. Auto-detects the project type (Next.js, Vite, etc.) and suggests alternatives on port conflicts.

**Tips:** Run `/preview` with no arguments to check current status. Auto-detection handles framework configuration.

---

### 9. Project Status

Get a complete dashboard of your project.

```
/status
```

Displays project info (name, tech stack, features), agent status board (running, completed, pending), file statistics (created/modified counts), and preview health. Useful for tracking multi-agent orchestration progress.

**Tips:** Check status before deploying to ensure all agents completed. Monitor progress during long orchestration runs.

---

### 10. Multi-Agent Orchestration

Coordinate specialist agents for complex tasks.

```
/orchestrate Build a "Course Platform" MVP with:
- User Authentication (NextAuth)
- Stripe Payments
- Video Hosting (Mux)
- Dashboard for Instructors
```

The orchestrator acts as a Project Manager: breaks down the request, creates a plan (Phase 1), gets your approval, then assigns tasks to 3+ specialist agents working in parallel (Phase 2). Enforces context passing between agents and runs verification scripts before completion.

**Tips:** Start with an MVP, then use `/enhance` to iterate. Always specify authentication strategy — it's a key architectural decision.

---

### 11. Production Deployment

Ship with confidence using safety-first deployment.

```
/deploy
/deploy check
/deploy rollback
```

Acts as an Audit & Release Conductor. Forces code through a pre-flight checklist (security scan, lint, type validation, tests) before deployment. Blocks deployment if critical checks fail. Supports Vercel, Railway, Fly.io, and Docker.

**Tips:** Run `/deploy check` for a dry-run without deploying. Use `/deploy rollback` to revert to the last stable version.

---

## Typical Workflow

```
/brainstorm   →  Explore approaches
/plan         →  Create implementation plan
/create       →  Build the application
/enhance      →  Add features iteratively
/test         →  Generate and run tests
/preview      →  View locally
/status       →  Check progress
/deploy       →  Ship to production
```

For complex projects, use `/orchestrate` to coordinate multiple agents. For design-heavy work, start with `/ui-ux-pro-max`. When things break, use `/debug`.

---

## Architecture

| Component    | Count | Description                                                   |
| ------------ | ----- | ------------------------------------------------------------- |
| **Agents**   | 20    | Specialist AI personas (frontend, backend, security, etc.)    |
| **Skills**   | 37    | Domain-specific knowledge modules loaded on-demand            |
| **Commands** | 11    | Slash command workflows (Cursor command format)               |
| **Rules**    | 1     | Global behavior configuration                                 |
| **Scripts**  | 22    | Python validation and automation scripts (embedded in skills) |

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full breakdown of agents, skills, and commands.

---

## License

See [LICENSE](LICENSE) for details.
