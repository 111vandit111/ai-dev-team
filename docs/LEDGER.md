# Project ledger

Newest entry first. See `plugins/ai-dev-team/skills/agent-team/references/ledger.md` for the format.

## F-001 Project ledger for agent-team
- Date: 2026-12-03
- Status: done
- Why: Goal: "Make AI-built work credible". Success measure: every non-trivial run adds an entry with a why and evidence.
- Decisions: ledger committed at `docs/LEDGER.md` in the user's project (`.agent-team/` is gitignored, so teammates and other tools would never see it); Markdown only, no script; XS jobs skip the questions and get a one-line entry; Commit stays `pending` until a later run fills the hash in.
- Files: plugins/ai-dev-team/skills/agent-team/references/ledger.md (new), plugins/ai-dev-team/skills/agent-team/SKILL.md, plugins/ai-dev-team/skills/agent-team/roles/planner.md, README.md, plugins/ai-dev-team/.claude-plugin/plugin.json (0.13.0), docs/LEDGER.md (new)
- Evidence: `bash -n install.sh scripts/*.sh`, `claude plugin validate .` and `scripts/sync-shared.sh --check` all passed; verifier review passed with 4 wording issues, all fixed. Not run: the ledger flow end to end in a real session.
- Commit: pending
