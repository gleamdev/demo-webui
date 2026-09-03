# Jira ticket → reviewed → PR

Two skills. `/ship` takes a Jira ticket and drives it to a pull request on its own; before it
opens that PR, it has the branch reviewed by a **sub-agent running `/code-review` in its own
context**.

```
/ship ABC-123
   read the ticket → branch → plan → implement → verify → commit
                                                            │
                    ┌───────────────────────────────────────┘
                    ▼
        sub-agent: /code-review --local          ← fresh context: sees the diff
        (three reviewers, findings ≥ 75)            and the ticket, nothing else
                    │
        findings ≥ 85 → fix, re-verify, review again with a NEW sub-agent (max 2 rounds)
        clean or advisory ↓
                    ▼
              open the PR
```

## Why the sub-agent

The agent that wrote the code is the worst reviewer of it — it knows what it *meant*, so it reads
the diff as correct. A sub-agent with a fresh context gets the diff and the ticket and nothing
else, so a gap between them surfaces as a finding instead of being smoothed over.

The one mistake that makes this decorative: passing the implementer's plan or summary into the
reviewer's prompt. Don't. The isolation *is* the mechanism.

Reviewing before the PR also means the human reviewer opens a PR that's already had a pass, and
the noise — the invented API call, the swallowed error — is gone before anyone is asked to look.

## Install

```
your-repo/.claude/skills/
  ship/SKILL.md
  code-review/SKILL.md
```

Two things to set up:

**Your commands** — both skills read a `CLAUDE.md` at your repo root:

```markdown
# <project>
## Commands
- Lint: `npm run lint`
- Test: `npm test`
- Run locally: `npm run dev`
```

**Jira access** — either connect the Atlassian MCP server, or export `JIRA_BASE`, `JIRA_EMAIL` and
`JIRA_TOKEN` for the REST calls in `/ship`. If you skip both, `/ship "some description"` still
works; it just has no ticket to read or update.

## Running it

```
/ship ABC-123          # ticket → reviewed → PR
/ship "add retries to the webhook sender"
/code-review --local   # review the current branch on its own
/code-review 42        # review PR #42 and post the findings
```

## Where it stops

`/ship` is unattended, but not reckless. It stops and asks when:

- the ticket has no testable "done when", or reads two different ways
- the plan involves a breaking change, a data migration, or an auth/security trade-off
- verification fails 3 times
- the internal review returns high-severity findings twice

Those four are the whole safety design. Loosen them and you get confident PRs that solve the wrong
problem; that's the failure mode to watch for, not a runaway agent.

These are prompts, not code — fork them and change anything you disagree with.
