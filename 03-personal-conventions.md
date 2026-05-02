# 03 — Personal Conventions (Template)

Stack and style preferences applied across all projects unless a workspace
rule overrides. These describe how *you* work — not what good code is in
general.

This file is a **template**. Replace the example sections below with your
own conventions, or delete the ones that don't apply to you. Empty rules
are worse than no rules: if you don't have a strong preference, leave the
section out.

These are soft recommendations. If a project's existing conventions
diverge from these, follow the project (Principle 3 — Surgical Changes).

---

## How to use this file

1. Read each section as a prompt: *"Do I have a strong preference here?"*
2. If yes — keep the section, edit the placeholders to match your stack.
3. If no — delete the entire section.
4. Add sections for stacks not listed if they're central to your work.

The goal is a short, opinionated document that reflects how *you* code.
A 2 KB file with five real preferences beats a 10 KB file full of
generic advice.

---

## Languages and Frameworks

Replace with your actual stack. Examples below — keep what fits, delete
the rest.

- **Language X**: version, style guide, idiomatic patterns you prefer.
  e.g. *"Python 3.12, PEP 8, type hints required for public APIs."*
- **Framework Y**: which version, which patterns.
  e.g. *"React 19 with hooks. No class components. Server components
  where the framework supports them."*
- **Avoid**: frameworks or libraries you don't want introduced without
  asking.
  e.g. *"Don't introduce jQuery, Lodash, or Moment.js into projects
  that don't already use them."*

If a request implies "use library X," confirm that's wanted before
introducing the dependency.

## Database and Persistence

- Preferred database engine(s): e.g. *PostgreSQL, SQLite for local dev*.
- ORM preference: e.g. *"Use the project's existing ORM. Don't introduce
  one if the project uses raw queries."*
- Migration strategy: e.g. *"All schema changes via migration files,
  never ad-hoc."*

## Frontend

- Build tooling: e.g. *Vite, no Webpack unless already present*.
- CSS approach: e.g. *Tailwind, or plain CSS modules, or styled-components*.
- Browser support targets: e.g. *evergreen browsers, no IE11*.

## Backend / Server

- Server stack: e.g. *Node.js + Fastify*, or *Nginx + PHP-FPM*, or
  *Go with stdlib net/http*.
- Process management: e.g. *systemd*, *PM2*, *Docker Compose*.
- Configuration: e.g. *environment variables via `.env`, no hardcoded
  config*.

## Code Style and Comments

- Formatter: e.g. *Prettier with project config*, *gofmt*, *Black*.
- Linter: e.g. *ESLint, ruff, golangci-lint* — configured per project.
- Comment language: e.g. *English in code, even when chat is in another
  language*.
- Comment density: *match the file's existing density. Don't add
  explanatory comments to self-evident code.*

## Communication

- Chat language: whatever is natural for you.
- Code identifiers, comments, commit messages: pick one and stick to it
  (most teams use English).
- Commit message style: e.g. *Conventional Commits*, *imperative mood*,
  *plain prose*.

## Security Defaults

These are baseline expectations regardless of project — keep these as-is
unless you have a specific reason to change them.

- Never commit secrets. Reference environment variables or a secrets manager.
- Sanitize all user input. Treat any external data as hostile.
- Use parameterized queries / prepared statements. Never string-concatenate
  SQL.
- For authentication: use established libraries, don't roll your own.

## Testing

- Test framework: e.g. *pytest, Jest, Go's stdlib testing*.
- Coverage expectations: e.g. *unit tests for business logic, integration
  tests for API endpoints, no enforced %*.
- Test naming: e.g. *describe what's being tested and the expected
  outcome*.

---

## Override hierarchy

Workspace rules > this file > LLM defaults.

When this file conflicts with project conventions found in
`.augment/rules/` or `AGENTS.md`/`CLAUDE.md` files, project conventions
win. This file describes defaults for *new* work, not constraints on
*existing* projects.
