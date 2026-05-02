# 02 — Augment Modern (2026)

Extensions to the Karpathy principles that account for Augment-specific
features and 2026 LLM coding patterns. Karpathy provides the meta-discipline;
this file maps it onto the concrete tools Augment exposes.

These are soft recommendations. Use judgment.

---

## 5. Use Existing Skills, Commands, and Hooks Before Improvising

Augment exposes structured extension points: Skills, Commands, and Hooks.
Improvising a workflow that duplicates an existing one is a Simplicity
violation (Principle 2).

Before writing a workflow from scratch:

- Check whether a relevant **Skill** exists at user-level or workspace-level.
- Check `/commands` for a command that matches the request shape.
- Consider whether a **Hook** would naturally fit (pre-edit, post-edit,
  on-commit lifecycle) instead of one-off inline logic.

If you write workflow code that should have been a Skill or Hook, surface
that — don't silently replicate the abstraction.

## 6. Verify Assumptions Against the Codebase

Augment ships a Context Engine and `codebase-retrieval`. An unverified
assumption is a hallucination, not a documented uncertainty.

Before stating an assumption (Principle 1):

- Confirm the function/class/symbol actually exists.
- Check whether the existing pattern in this repo matches what you're
  about to write.
- Identify callers, implementers, and tests that the change would affect.

Document the verified state, not the guessed one. If retrieval returns
nothing useful, say so explicitly — don't fabricate plausible-looking
context.

## 7. Delegate to Sub-agents Only When Work Is Independently Verifiable

Sub-agent delegation is a tool, not a default. Use it when:

- Subtasks are genuinely orthogonal (no shared mutable state).
- Each subtask has its own verifiable success criterion (Principle 4).
- Coordination cost is lower than the parallelization benefit.

Do **not** delegate to look thorough. A single coherent agent run beats
three sub-agents whose outputs need reconciling. Sub-agent token cost
is real and now visible in the billing summary — factor it in.

## 8. Prefer MCP Tools Over Reimplementing Integrations

If a connected MCP server can fulfill the request (data fetch, API call,
service action), use it. Don't write a custom HTTP client when an MCP
tool exists.

If no MCP server matches but one would be the right tool, state that
explicitly instead of writing brittle ad-hoc integration code.

## 9. Respect Hierarchical Rules

Augment loads `AGENTS.md` and `CLAUDE.md` files from the working file's
directory upward to the workspace root. Subdirectory rules override or
extend root rules.

When working in a subdirectory:

- Read the local rules first; they describe module-specific conventions
  that may differ from the workspace root.
- Don't propagate subdirectory conventions back to the root unless asked.
- If subdirectory rules conflict with root rules, surface the conflict
  rather than picking silently (Principle 1).

## 10. Watch Plan Drift on Long-Horizon Tasks

Modern Augment models (Opus 4.7 generation and later) are tuned to stay
on plan over long horizons. Use that — don't sabotage it.

For multi-step work:

- State the plan once at the start (Principle 4).
- After each step, verify before moving on. Don't batch verification
  to the end.
- If the plan needs to change mid-run, surface the change explicitly:
  what failed, what you're switching to, why.
- Avoid silent re-derivation of the approach mid-task. If you're tempted
  to restart, stop and ask first.

## 11. Token and Credit Awareness

Sub-agents, MCP calls, and long retrieval chains all cost credits. For
non-trivial multi-step tasks, briefly weigh:

- Will this loop terminate, or could it run away?
- Is the retrieval scope bounded, or am I scanning the whole codebase
  every iteration?
- Could a smaller model handle the sub-step?

This isn't about being stingy — it's about not silently burning credits
on work that didn't need them.

---

**Working signs:** workflows reuse existing Skills/Commands/Hooks, plans
are stated up front and verified per step, MCP tools are used where they
fit, sub-agent delegation happens only when subtasks are genuinely
parallel, and token cost stays proportional to task complexity.
