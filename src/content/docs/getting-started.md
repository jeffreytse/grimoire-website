# Getting Started with grimoire

grimoire makes AI agents follow best practices — routed to the right one, applied visibly, enforced in CI. This guide walks through installation, one task end to end, your first skill, and the meta-skills that help you find and apply the right practice for any situation.

---

## Install

```bash
# 1. Download the grimoire CLI
curl -fsSL https://raw.githubusercontent.com/jeffreytse/grimoire/main/scripts/install.sh | bash

# 2. Guided setup (asks MCP or skills mode first — MCP is recommended)
grimoire wizard
```

Or set it up directly.

### MCP mode (recommended)

The whole library, served on demand — nothing copied into your agent:

```bash
grimoire update                               # fetch the official skill library
grimoire mcp install                          # Claude Code: MCP server + CLAUDE.md instruction + hooks + status badge
grimoire mcp install --target all             # every supported agent on your PATH
grimoire mcp install --target claude-desktop  # Claude Desktop, no terminal agent needed
grimoire mcp install --dry-run                # preview every file it would edit, change nothing
```

Start a new agent session afterwards. From then on, just describe your task — grimoire routes it to the right practice. Run a specific skill by writing `grimoire:<skill-name> [task]` — e.g. `grimoire:propose-conventional-commit` — or `/grimoire:skill <skill-name>` in Claude Code. Cursor, Windsurf, and Cline: `grimoire mcp config --target cursor` prints the snippet. See [MCP Mode](./mcp-mode.md).

**Why MCP first?** grimoire-core has 1,300+ skills, but agents load only a small listing of skill descriptions — about 8,000–16,000 characters in Claude Code and Codex, against ~320,000 for the whole library. In skills mode most skills are invisible to the agent's own discovery. MCP mode searches the whole library when a task needs it.

### Skills mode (agents without MCP, or a small subset)

```bash
grimoire update                                              # clone the skill library
grimoire install --domain engineering --subdomain testing    # link a small subset to all detected agents
grimoire install --skill engineering/development/propose-conventional-commit
grimoire install --target openclaw --scope user              # one agent, all your projects
grimoire install                                             # everything declared in grimoire.toml
```

Use skills mode for OpenClaw, DeepSeek Harness, Grok, Muse, MiniMax and the generic `agent` target, or to link ~30 skills as slash commands. When the skills you link exceed an agent's listing, `grimoire install` says how many it will actually see and suggests MCP mode or a smaller `--domain`/`--subdomain`.

### Native plugins

Each agent's own plugin command also works (skills mode under the hood):

```bash
/plugin marketplace add jeffreytse/grimoire-core        # Claude Code
/plugin install grimoire@grimoire                       # all domains
/plugin install grimoire-engineering@grimoire           # one domain — namespaced: /grimoire-engineering:propose-conventional-commit

copilot plugin marketplace add jeffreytse/grimoire-core && copilot plugin install grimoire@grimoire
codex plugin marketplace add jeffreytse/grimoire-core && codex plugin add grimoire@grimoire
opencode plugin 'github:jeffreytse/grimoire-core#main'
pi install git:github.com/jeffreytse/grimoire-core
```

Gemini's extension loads routing context only, and Antigravity's plugin installer can't find grimoire's nested skills — use MCP mode or the grimoire CLI for these. The [Agent Integration Guide](./agents.md) has the full per-agent table.

---

`grimoire install` with no arguments reads `grimoire.toml` (the package manifest) in the current directory if one exists. See the full [CLI Reference](./cli-reference.md) for every command.

---

## How it works — one task, end to end

**1. Describe the task.** No skill names, no setup:

```
❯ plan our move from REST to GraphQL and from Jenkins to GitHub Actions this quarter
```

**2. grimoire routes it and shows the plan.** One line says what it's doing; the plan names a practice per step, offers a choice where several fit, and waits:

```
grimoire ▸ planning several skills — two migrations need coordinated practices in order

**Plan** — 5 steps
⎿  Step 1  write-adr — record why each migration is happening, its scope and the exit criteria
⎿  Step 2  Jenkins → GitHub Actions — nested plan, 2 skills
     2a. design-ci-pipeline — move build and test stages over, running both systems side by side
     2b. design-cicd-pipeline-security — set up secrets, OIDC, least-privilege tokens, pinned actions
⎿  Step 3  REST → GraphQL — nested plan, 2 skills
     3a. apply-strangler-fig-pattern — put a GraphQL layer over REST and move clients one at a time
     3b. design-contract-testing — keep existing consumers working during the cutover
⎿  Step 4  release safety — choose one
     4a. apply-feature-toggles — move each client to GraphQL behind a flag ★ recommended
     4b. design-deployment-strategy — canary or blue-green at the service level
⎿  Step 5  apply-premortem — find what's likely to sink two migrations in one quarter
Apply this plan? Reply "yes", or pick another choice (e.g. "4b"). Steps that change files or run commands ask first.
```

**3. You decide; the agent applies each practice.** Reply "yes", or swap a choice ("4b"). Each step runs as its practice says, and shows where you are:

```
**design-ci-pipeline** — step 2a of 5
⎿  Approach  Run Jenkins and Actions on the same commits, compare results, then cut over job by job
```

**4. Make it the team's standard, and check it in CI.** Declare the practices your project follows; the assistant prefers them for everyone on the team, and `grimoire check` verifies the work:

```toml
# grimoire.toml
[standards.engineering]
practices = ["apply-strangler-fig-pattern", "design-contract-testing"]
```

```bash
grimoire check --ci    # fails the build when declared practices aren't followed
```

That's the whole loop: **ask → routed and planned → applied visibly → verified.** It works the same in any field — when one practice clearly fits, grimoire applies it directly with no plan to confirm:

```
❯ my partner and I want to retire early — how much do we need, and how do we get there?

grimoire ▸ finding a practice for early-retirement planning — goal stated, no approach yet

**calculate-fire-number**
⎿  Goal  portfolio size that funds your spending indefinitely, and how long it takes to get there
⎿  Note  I don't know your country yet, so I haven't looked up current tax, healthcare or pension rules
```

Say **"grimoire help"** in any session to see the controls — "show grimoire details", "quiet grimoire", "skip grimoire", "grimoire off". See [What You See](./mcp-mode.md#what-you-see).

---

## Your first skill

Once the engineering domain is installed, try the reference skill:

```
User: /propose-conventional-commit

Claude: Inspecting staged changes...

  feat(auth): add OAuth2 PKCE flow for mobile clients

  Replaces implicit grant with PKCE to address RFC 6749 §10.16
  implicit flow vulnerabilities in native apps.

  Approve? [y/n]
```

The skill reads `git diff --cached`, extracts scope and intent from the diff, and drafts a Conventional Commits message. You approve or reject — nothing is committed without your confirmation.

---

## Find the right skill: suggest-best-practice

You don't need to know which skill applies. Describe your situation:

```
User: /suggest-best-practice
```

Then describe the problem in natural language. `suggest-best-practice` auto-classifies the situation and routes to the best match:

```
User: My pull requests always take 3 days to get reviewed and then get rejected.

Claude: Situation matches: review-pull-request (engineering/development)
        Not installed — get it with:
        /plugin install grimoire-engineering-development@grimoire
```

**Browse mode** — if you want to see what's available without applying anything:

```
User: What practices exist for database performance?

Claude: Best practices for: database performance

  1. optimize-query-latency — eliminate slow queries before they reach production
     Domain: engineering/data  |  Install: /plugin install grimoire-engineering-data@grimoire

  2. design-schema-indexing — index strategy for high-read workloads
     Domain: engineering/data  |  Install: /plugin install grimoire-engineering-data@grimoire
```

If a skill isn't installed, `suggest-best-practice` tells you exactly what to install. It never pretends a skill exists when it doesn't.

---

## Multi-domain problems: plan-best-practice-solution

Some problems span multiple disciplines. `plan-best-practice-solution` decomposes them using MECE (Mutually Exclusive, Collectively Exhaustive) analysis and sequences the applicable skills in dependency order.

```
User: I want to launch a SaaS startup.

grimoire ▸ planning several skills — a launch spans strategy, finance, law, marketing and hiring

**Plan** — 5 steps
⎿  Step 1  design-business-model — validate the revenue model before building
⎿  Step 2  calculate-unit-economics — confirm LTV/CAC before committing to go-to-market
⎿  Step 3  review-saas-contract — legal structure before signing vendors or hiring
⎿  Step 4  design-go-to-market — customer acquisition after unit economics are confirmed
⎿  Step 5  plan-hiring — team structure once role and revenue model are clear
Apply this plan? Steps that change files or run commands ask first.
```

You confirm the plan once. grimoire pauses again only when the plan changes, before a step that changes files or runs commands, or after every step if you ask to go step by step. Where several skills fit a step, it offers lettered choices (`2a`, `2b`) you can swap by replying "2b". The plan adapts if an earlier step reveals new constraints.

`suggest-best-practice` routes to `plan-best-practice-solution` automatically when it detects a multi-domain problem. You can also invoke it directly.

---

## Evaluate your existing solution: review-best-practice-fit

If you already have a design, plan, or process and want to know how well it aligns with best practices:

```
User: I have an API design: REST endpoints, JWT auth, PostgreSQL, no rate limiting,
      logs to console only.

Claude: You have an existing solution. Applying review-best-practice-fit...

        ### design-api-architecture — PARTIAL
        ✓ REST endpoints, stateless auth
        ✗ No versioning strategy (/v1/ prefix)
        ✗ No pagination standard
        → Fix: Add /v1/ prefix and cursor-based pagination before next release

        ### review-security-posture — MISSING
        ✗ No rate limiting
        ✗ No input validation mentioned
        → Fix: Add rate limiter (100 req/min per IP) at gateway before next deploy

        🔴 Critical: No rate limiting → DoS exposure
        🔴 Critical: Console logs only → incidents uninvestigable

        Verdict: NEEDS WORK — address rate limiting and structured logging first.
```

`review-best-practice-fit` evaluates your solution against each applicable best practice — ALIGNED, PARTIAL, or MISSING — and produces a prioritized fix list.

`suggest-best-practice` routes to `review-best-practice-fit` automatically when it detects you're describing an existing solution ("is this good?", "what am I missing?").

---

## Browse what exists first: discover-best-practices

**When to use:** You don't have a specific problem yet but want to know what best practices exist for a domain or field.

```bash
/discover-best-practices "software architecture"
```

**What it does:**

1. Scans installed skills for the detected domain
2. Groups them by subdomain with gap framing ("what goes wrong without this")
3. Highlights 1–3 practices most commonly discovered too late
4. Offers to apply any or learn more about one

## Catch gaps before you start: start-best-practice

**When to use:** You're about to begin a task — writing, coding, designing, planning — and want to apply the right practice before starting rather than after discovering a gap.

```bash
/start-best-practice "I'm about to refactor our auth module"
```

**What it does:**

1. Matches the most relevant practice for the task you're about to do
2. Surfaces the specific gaps it would prevent
3. Offers to apply it before you begin — or lets you continue without

## Define the problem first: analyze-best-practice-problem

**When to use:** Your problem isn't clearly defined yet — you know something is wrong but not what exactly to solve.

```bash
/analyze-best-practice-problem "My team isn't performing well"
```

**What it does:**

1. Asks clarifying questions one at a time until the problem boundary is clear
2. Produces a structured problem space map (statement / scope / constraints / root cause)
3. Surfaces 2–4 possible solution routes with trade-offs
4. Routes to `suggest-best-practice` or `plan-best-practice-solution` based on your choice

## When a skill isn't installed

`suggest-best-practice` always tells you what to install:

```
Claude: Situation matches: review-saas-contract (law/contracts)
        Not installed — get it with:
        /plugin install grimoire-law-contracts@grimoire
```

After installing, invoke `suggest-best-practice` again or call the skill directly.

If no skill in grimoire covers your situation yet, `suggest-best-practice` says so and asks a clarifying question to narrow the domain. You can then request the skill via a [GitHub issue](https://github.com/jeffreytse/grimoire-core/blob/main/.github/ISSUE_TEMPLATE/new-skill.md).

---

## Next steps

- **Learn a new practice:** Use `/suggest-best-practice` for any question
- **Browse a domain:** Use `/discover-best-practices` to see what skills exist before you have a problem
- **Intercept before starting:** Use `/start-best-practice` before any major task
- **Define your problem:** Use `/analyze-best-practice-problem` when the problem isn't clear yet
- **Contribute:** Create a new skill with `/write-best-practice-skill`
- **Review a contribution:** Audit a skill with `/review-best-practice-skill`
- **Audit a domain:** Review all skills in a domain with `/audit-best-practice-domain`
