# Subagents

Reusable Codex subagents backed up from Evergreen. Each directory contains the corresponding agent's TOML definition.

1. [`pull_request_manager`](pull_request_manager/pull_request_manager.toml): Graphite PR and stack management, draft-state preservation, PR descriptions, and selective master restacking.
2. [`plan-griller-agent`](plan-griller-agent/plan-griller-agent.toml): independent source-backed plan critique, with two to three review passes and feedback retained at the bottom of the final plan.
3. [`production-regression-reviewer`](production-regression-reviewer/production-regression-reviewer.toml) compares existing production behavior, separating confirmed regressions from nonblocking product changes.

## Restore into Evergreen

From this repository's root, copy the definitions into your target Evergreen checkout:

```sh
target_repo=/path/to/evergreen
mkdir -p "$target_repo/.codex/agents"
cp subagents/pull_request_manager/pull_request_manager.toml "$target_repo/.codex/agents/"
cp subagents/plan-griller-agent/plan-griller-agent.toml "$target_repo/.codex/agents/"
```

These commands replace matching local definitions; keep any local customizations before restoring. The PR manager and plan reviewer inherit the calling agent's model and reasoning settings. Their instructions expect Evergreen's repository guidance and relevant skills.

To restore automatic plan review, merge the section from [`planning-workflow.md`](plan-griller-agent/planning-workflow.md) into the target checkout's root `AGENTS.md`, keeping existing guidance and avoiding a duplicate section. If `AGENTS.md` is a symlink, edit its existing target. Copying the TOML alone defines the specialist but does not add the automatic planning workflow.

## Restore production review

Copy [the reviewer](production-regression-reviewer/production-regression-reviewer.toml) into `~/.codex/agents/` after checking for local changes. It specifies read-only access and Sol high. To restore automatic routing, merge [section G](production-regression-reviewer/execute-tickets-review.md) once into your existing `~/.codex/skills/execute-tickets/SKILL.md`. In section E step 5, before local handoff, include “Run the separate production regression review in section G for authorized teams.” Keep the existing model policy and permission limits. A session without the named role can follow the fallback in section G.

## Invoke

1. “Delegate PR creation or updates to `pull_request_manager`.”
2. “Have `plan-griller-agent` review this completed draft against the original requirements and sources.”
3. “Have `production-regression-reviewer` compare the legacy path with our pre-change baseline and report nonblocking product differences.”

The planning agent owns revisions and review scheduling. The reviewer preserves every completed pass's feedback and planner responses in the final plan's review-history appendix.
