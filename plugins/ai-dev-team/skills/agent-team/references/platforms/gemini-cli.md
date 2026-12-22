# Gemini CLI

- **Install.** (`<skill>` is `agent-team`, `research` or `recruiter`.) `~/.agents/skills/<skill>/` (or `~/.gemini/skills/`). Check with `/skills list`; after installing, run `/skills reload`. Gemini asks for consent the first time it activates a skill.
- **Models.** `/model`. Ask the user to confirm the list or paste it.
- **Efforts.** None per run, so use `efforts: []`.
- **Sub-agents.** Use `none` (run the roles yourself in order), or `native` as follows. Sub-agents are Markdown files in `~/.gemini/agents/` or `.gemini/agents/`, each with a fixed `model:` in its frontmatter. To use them, create one per model tier (ask first) and set `mode` to `native`.
- **Asking the user.** Ask in chat with numbered options.
- **Make it the default (agent-team skill only).** Add to `~/.gemini/GEMINI.md`: "For any request that changes code, use the agent-team skill."
