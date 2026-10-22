# Subagents

Reusable Codex subagents backed up from Evergreen. Each directory contains the corresponding agent's TOML definition.

1. [`pull_request_manager`](pull_request_manager/pull_request_manager.toml): Graphite PR and stack management, draft-state preservation, PR descriptions, and selective master restacking.
2. [`plan-griller-agent`](plan-griller-agent/plan-griller-agent.toml): independent source-backed plan critique, with two to three review passes and feedback retained at the bottom of the final plan.

## Restore into Evergreen

From this repository's root, copy the definitions into your target Evergreen checkout:

```sh
target_repo=/path/to/evergreen
mkdir -p "$target_repo/.codex/agents"
cp subagents/pull_request_manager/pull_request_manager.toml "$target_repo/.codex/agents/"
cp subagents/plan-griller-agent/plan-griller-agent.toml "$target_repo/.codex/agents/"
```

These commands replace matching local definitions; keep any local customizations before restoring. Both agents inherit the calling agent's model and reasoning settings. Their instructions expect Evergreen's repository guidance and relevant skills.

To restore automatic plan review, merge the section from [`planning-workflow.md`](plan-griller-agent/planning-workflow.md) into the target checkout's root `AGENTS.md`, keeping existing guidance and avoiding a duplicate section. If `AGENTS.md` is a symlink, edit its existing target. Copying the TOML alone defines the specialist but does not add the automatic planning workflow.

## Invoke

1. “Delegate PR creation or updates to `pull_request_manager`.”
2. “Have `plan-griller-agent` review this completed draft against the original requirements and sources.”

The planning agent owns revisions and review scheduling. The reviewer preserves every completed pass's feedback and planner responses in the final plan's review-history appendix.
