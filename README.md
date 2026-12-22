# AI Dev Team: a multi-agent skill for any AI coding agent

**A token-efficient team of AI coding agents** for Claude Code, OpenAI Codex, Gemini CLI, Cursor, OpenCode, GitHub Copilot and any tool that supports [Agent Skills](https://agentskills.io).

A planner, parallel builders and a verifier (or a reviewer and testers on big jobs) work together, sized to the task. The team handles frontend and backend work: APIs, services, databases and migrations. Researchers look up open questions online, so the team builds on current best solutions. Two optional companion plugins add a standalone `research` skill (**research-team**) and a recruiter skill (**recruiter-panel**) that reviews your resume with a panel of recruiters and preps you for interviews. Each task gets the cheapest model and effort level from **your own model list** that will get it right. Agents share what they find, so nothing is researched twice.

> multi-agent workflow · sub-agents · per-task model selection · lower token usage · automated code review · AI testing · commit messages · Agent Skills · AGENTS.md

## Install

**Codex, Gemini CLI, Cursor, OpenCode, GitHub Copilot and other Agent Skills tools.** One command installs all three skills (`agent-team`, `research` and `recruiter`) to `~/.agents/skills`, which all of them read:

```bash
curl -fsSL https://raw.githubusercontent.com/111vandit111/ai-dev-team/main/install.sh | bash
```

**Claude Code.** Install the plugins you want (any subset):

```
/plugin marketplace add 111vandit111/ai-dev-team
/plugin install ai-dev-team@ai-dev-team
/plugin install research-team@ai-dev-team
/plugin install recruiter-panel@ai-dev-team
```

| Plugin | Skill | What it adds |
|---|---|---|
| `ai-dev-team` | `agent-team` | The build pipeline, plus effort-level workers (the in-Claude office pane and git guard are in the separate `ai-dev-team-office` plugin) |
| `ai-dev-team-office` | none | Optional add-on, install from this repo only (not in the directory): office band and pane in Claude Code, plus a guard that blocks git commits during a run |
| `research-team` | `research` | Sourced, cross-checked web research with parallel researchers (read-only) |
| `recruiter-panel` | `recruiter` | Resume review panel and interview prep |

**Upgrading from 0.11.** The `research` and `recruiter` skills moved out of `ai-dev-team` into their own plugins. Install `research-team` and `recruiter-panel` to keep them.

Other options (`./install.sh --help`): `--project` installs into this project's `.agents/skills`, `--dir PATH` installs into any skills folder (for example `~/.kiro/skills`), `--claude` also installs the Claude Code plugin, `--link` symlinks for development, and `--uninstall` removes it.

Then ask your AI tool for what you want. The skill starts on its own for build, add, fix and change requests:

```
add a dark-mode toggle to the settings page
```

## Your models, not ours

Nothing is hard-coded. On the first run in a project, the skill builds your model list from your own tool:

1. It looks for your models where it can: your tool's sub-agent model options, or a list command such as `opencode models` or `agent --list-models`.
2. It shows you what it found and asks you to check it against your model picker (`/model` or `/models`), or to paste the list if it found nothing.
3. It shows a table that works like a model picker. Every role and task tier gets a model and an effort level from your lists, and you can change any row:

| Row | Default | Used for |
|-----|---------|----------|
| trivial | cheapest model · lowest effort | text, copy, config, renames |
| normal | mid model · medium effort | normal features and fixes |
| tricky | mid model · high effort | tricky logic in one place |
| complex | strongest model · high effort | interdependent logic, security, migrations |
| hardest | strongest model · top effort | deep reasoning |
| planner | mid model · high effort | splits the task, picks a model and effort per task |
| verifier / reviewer / tester | mid model · medium effort | review against your `rules.md`, and trying to break the app |
| researcher | mid model · medium effort | looks up current best solutions online for open questions |

Your choices are saved in `.agent-team/config.json`. You can also save them as your default for new projects, and change the model or effort of any task when you approve the plan.

## How it works

```
preflight ─► size ─► plan ─► builders (parallel, by wave) ─► build check ─► verify ─► commit message (shown, never committed)
                               ▲                                 │              │
                               └──── each failure goes back to the builder that caused it
```

1. **Preflight** checks for a knowledge graph, a `rules.md` and your model setup. It asks you before continuing if anything is missing.
2. **The job is sized.** Tiny edits use no sub-agents at all. Small jobs use one builder and one verifier. Big jobs get the full team.
3. **The planner** reads the knowledge graph, not raw files, and records your repo's code style. It writes one small task file per task, with exact `file:line` pointers, owned files and the model and effort to use. If the plan depends on an open question, such as which library to use, the planner sends it to researchers first, and you see their sourced answers before you approve.
4. **Builders** run in parallel, one per model/effort group, and each edits only the files it owns.
5. **The build is checked** with shell commands after every wave, with no agent involved. A failure goes to the builder that caused it, and moves up one effort level, then to a stronger model, only after failing twice.
6. **Verification** reviews the diff against `rules.md` and your design, and tries to break the app, including **responsive layout at 9 screen widths** from 320 to 1920 px with Playwright. Changed API endpoints and migrations are checked too.
7. **You get a commit message.** Nothing is ever committed or pushed for you.

### How sub-agents start in your tool

| Tool | Sub-agents | Model per task |
|------|-----------|----------------|
| Claude Code | native (plugin workers) | ✓ model and effort |
| Codex | native (spawned `worker` agents), or `codex exec` | ✓ model and reasoning effort |
| Gemini CLI | headless `gemini -m … -p …`, or one agent file per model | ✓ model |
| OpenCode | `mode: subagent` agents, or `opencode run -m …` | ✓ model |
| GitHub Copilot CLI | custom agents with `model` and `reasoning-effort` | ✓ model and effort |
| Cursor | Cursor CLI `agent -p --model …`; in the editor, roles run one after another | ✓ with the CLI |
| Anything else | its sub-agent feature or headless mode if it has one; otherwise one after another | depends on the tool |

Headless runs edit files without asking each time, so the skill asks for your OK first and uses the narrowest permission flags. Details are in [`references/platforms/`](plugins/ai-dev-team/skills/agent-team/references/platforms).

## Matches your code style

On planning, the team reads your code and writes `.agent-team/style.md`: how your repo handles structure, recursion, errors, async, naming, file layout, tests, logging and more. Every agent then writes new code the same way.

If a convention would make a task worse (for example, the repo never uses recursion and the task walks a tree), the team asks you once and recommends a better structure. Say no, or skip the question, and the repo's way stays the default for every agent. Decisions are remembered in `style.md`, so they are never asked twice. Existing code is not restyled.

## Project ledger

`docs/LEDGER.md` is a running log of features in your project. Before building, the skill asks why the work matters and suggests answers you can pick or edit. Each entry records the goal, decisions, files, and evidence. Evidence only lists commands that were actually run with their pass or fail result, and otherwise says `unverified`. The ledger is committed, so teammates and other tools can read it.

## How it saves tokens

- **Knowledge graph first.** Agents query a [graphify](https://github.com/Graphify-Labs/graphify) graph of your code instead of reading files.
- **Fewer sub-agents.** Each one costs thousands of tokens before it does anything, so shell commands replace agents wherever possible, tasks are grouped, and the team is sized to the job.
- **Shared notes.** Every agent reads `.agent-team/notes.md` before exploring and adds what it found.
- **Small task files.** Each builder reads only its own task file, not the whole plan.
- **Right-sized models.** Each task gets the cheapest model and effort that will be right first time.
- **Resume, don't restart.** Builders fix their own work with their context kept, where your tool allows it.
- **Diff-only review**, and short reports from every agent.
- **First-run setup lives in its own file**, so normal runs never read it.

## Research skill

Ask a question instead of asking for a build. The `research` skill (plugin **research-team**) splits it into 2–4 angles, runs a researcher for each in parallel, and writes one answer with sources, trade-offs, a recommendation and a confidence level. It never changes your code.

```
which PDF parsing library should I use for a Python service in 2026, and is it still maintained?
```

## Recruiter skill

Paste your resume and the job description (or just the position and company) and ask for a review. The `recruiter` skill (plugin **recruiter-panel**) runs six recruiter personas in parallel (ATS screener, six-second skimmer, technical recruiter, hiring manager, agency recruiter and skeptic), scores the resume, and gives an Accept, Maybe or Reject verdict. It writes `resume-review.md` with the fixes ranked by how many recruiters raised them, plus 5–10 likely interview questions from a behavioral, technical and bar-raiser interviewer. Afterwards you can ask for a rebuild guide and a rewritten draft that uses only facts from your resume, with `[?]` where a number is missing. If you also give the LaTeX or Overleaf source (a `.tex` or the "Download source" zip), it writes `resume-fixed.tex` with the fixes applied, keeping your template, and lists the questions it needs you to answer. Your data stays in a local `.resume-review/` folder that you can delete. Set `roles.recruiter` (model and effort) in `.agent-team/config.json` to choose the model; otherwise your tool's default is used.

```
review my resume at ~/cv.pdf for this job: <paste the job description>
```

## Use the recruiter skill in chat apps

The recruiter skill also runs in chat apps that have no shell or sub-agents. Download the file for your app from the [latest release](https://github.com/111vandit111/ai-dev-team/releases/latest), then upload it as below.

| App | Download | Where to upload |
|-----|----------|-----------------|
| Claude app (Pro, Max, Team, Enterprise, with code execution on) | `recruiter-skill.zip` | Settings → Features/Capabilities → Upload skill |
| ChatGPT Business, Enterprise, Edu, Healthcare | `recruiter-skill.zip` | Plugins → Skills → Create → Upload from your computer |
| Custom GPT (any paid plan) | `recruiter-gpt-gem.zip` | Unzip `recruiter-gpt-gem.zip`, then paste `instructions.md` into Instructions, upload the 8 other files (`panel.md`, `scoring.md`, `report.md`, `rebuild.md`, `latex.md`, `recruiter.md`, `interviewer.md`, `score.py`) as Knowledge, turn on Code Interpreter |
| Gemini Enterprise | `recruiter-skill.zip` | Import it as a skill (an admin must enable skills) |
| Gem (Gemini) | `recruiter-gpt-gem.zip` | Unzip `recruiter-gpt-gem.zip`, then paste `instructions.md` into the Gem's instructions and add the same 8 files as knowledge. Without code execution the model works out the score by hand |

In a chat app the six recruiters and three interviewers run one after another in a single conversation, so a review is slower and uses one model. Rebuild the zips with `./scripts/package-recruiter.sh`.

## Guardrails

- **Nothing gets committed.** An optional git guard makes git itself refuse commits and pushes while a run is active, whichever AI tool is running. In Claude Code, the optional `ai-dev-team-office` plugin also blocks git writes with a hook.
- **No paid libraries.** The order of preference is what the project already uses, then the standard library, then free open-source. A paid option only ever reaches you as a question, next to the free alternatives.
- **Consistent design.** New UI has to match your existing pages, components and design tokens.
- **Checked backend changes.** Changed API endpoints are tested, and schema changes are checked by applying migrations, next to the UI layout checks.

## Watch the team work

**In any tool**, open a second terminal in your project:

```bash
python3 ~/.agents/skills/agent-team/scripts/office.py
```

`install.sh` puts the viewer there. With only the Claude Code plugins, run `tools/office.py` from a clone of this repository.

Every agent is a person at a desk, and the main agent sits at the center desk. Each desk shows the agent's role, model, effort, status and tokens. The viewer reads the team's log file, so it costs no tokens.

```
        ╭──────────────────────╮ ╭──────────────────────╮
        │  o/  .----.          │ │  o   .----.          │
        │ /|   | ok |          │ │ /|\_ |=== |          │
        │ / \  '----'          │ │ / \  '----'          │
        │ planner A1           │ │ builder A2           │
        │ mid-model · high     │ │ cheap-model · low    │
        │ done · 14.1k tok     │ │ working · - tok      │
        ╰──────────────────────╯ ╰──────────────────────╯
                  ╔══════════════════════════════╗
                  ║  o   .----.                  ║
                  ║ /|_/ |==  |                  ║
                  ║ / \  '----'                  ║
                  ║ main agent                   ║
                  ║ Step 3 build, wave 1         ║
                  ║ 1 working · 1 done           ║
                  ║ team: 14.1k tok              ║
                  ╚══════════════════════════════╝
```

**In Claude Code**, the plugin also draws the office inside Claude Code itself: a band above the prompt, or a side panel in the fullscreen layout. It shows each agent's current tool and real token counts. Use `/office` to make it bigger, and `/office off` to hide it.

- **It opens on its own** when a run starts: when the skill starts, when a sub-agent starts with a `Role:` line, or when `.agent-team/RUNNING` appears.
- **The last run stays.** Typing your next message hides the band but keeps the run's desks and token counts in the side panel until the next run starts. `/office clear` empties it.
- **Two totals for the main agent:** tokens for this run, and a session total that counts every turn, including normal chat outside runs.
- If a crashed run leaves `.agent-team/RUNNING` behind, the office keeps showing a run until you delete that file.
- **What its hooks do.** The office only watches: it registers the `/office` command, reads skill, sub-agent and turn events to draw desks and count tokens, and passes every event on unchanged. `/office` answers with toasts, so nothing reaches the model. The separate git hook (`hooks/block-git-writes.sh`) refuses `git commit`, `push` and other git writes while a run is active, and changes nothing else.

## Requirements

- An AI coding tool (any of the ones above)
- **graphify**: `pip install graphifyy`, then build the graph with `graphify update .` (code only, free) or your tool's graphify skill
- **git**, and **Python 3** for the office viewer
- **`rules.md`** in your project root. If it's missing, the skill offers to generate an industry-standard one for your stack, including your own instructions.
- Optional, for backend work: a local or test database for integration checks. Set the `migrate` command (applies migrations, e.g. to the test DB) and `apiUrl` (base URL of the running backend) in `.agent-team/config.json`.

## FAQ

**Does it commit or push?** No. It shows you a commit message and saves it to `.agent-team/COMMIT_MSG.txt`. You commit with `git commit -F .agent-team/COMMIT_MSG.txt`.

**Are test files committed?** No. They live in `.agent-team/tests/`, which is added to `.gitignore`.

**My tool has no sub-agents. Does it still work?** Yes. The roles run one after another in the same session, with the same files and token rules. You lose parallel work and per-task models, nothing else.

**How do I make it my tool's default?** Each [platform file](plugins/ai-dev-team/skills/agent-team/references/platforms) gives the one line to add to your tool's instructions file (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md` or a Cursor rule).

**Where are the instructions?** [`SKILL.md`](plugins/ai-dev-team/skills/agent-team/SKILL.md) holds the main run, and `roles/` holds what each agent follows.

## Contributing

Issues and pull requests are welcome, especially platform notes for more AI tools. If you find this useful, a ⭐ helps other people find it.

Shared files (`roles/researcher.md` and the platform files) are edited under `plugins/ai-dev-team/skills/agent-team/`; run `scripts/sync-shared.sh` to copy them into the other plugins, and `scripts/sync-shared.sh --check` to verify.

## License

MIT

## Plugin directory build

`plugins/buildsquad` is a copy of the agent-team skill with no workers, hooks or scripts, so it passes the plugin directory's policy (submit that folder). Do not edit it by hand: edit `plugins/ai-dev-team/skills/agent-team/` and run `scripts/sync-shared.sh`. Local installs keep using `ai-dev-team`, which keeps its effort-level workers.
