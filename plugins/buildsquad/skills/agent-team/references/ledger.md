# Feature ledger

Read this at Step 2 (the Why step) and Step 6. The ledger is a plain log of what the team built, why, and what proved it worked. A reader who was not there can trust it and trace each feature to its files and commit.

## Where
`docs/LEDGER.md` in the user's project. It is committed, unlike the rest of the team's state. Never put it in `.agent-team/`. Create it with a one-line `# Feature ledger` heading if missing. Newest entry first. Ids are `F-001`, `F-002`...; the next id is the highest + 1.

## Entry template
```markdown
## F-<n> <feature title>
- Date: <YYYY-MM-DD>
- Status: planned | done | partial | blocked
- Why: <goal, for whom, success measure; the user's own words in quotes>
- Decisions: <choices made and the reason, including style: answers; or "none">
- Files: <files changed, from git status --short and git diff --stat>
- Evidence: <command + pass/fail, verifier verdict; or "unverified">
- Commit: <"pending" until committed; a later run may fill in the hash from `git log` when it next touches this entry, since the hash can't be inside its own commit>
```

Example:
```markdown
## F-004 Export orders as CSV
- Date: 2026-12-03
- Status: done
- Why: Goal: "let support export a day of orders". For: support staff. Success: export of 1,000 orders finishes in under 5 seconds.
- Decisions: stream rows instead of building the file in memory, to keep memory flat.
- Files: src/routes/orders.ts, src/services/exportOrders.ts, tests/exportOrders.test.ts
- Evidence: `npm run typecheck` pass; `npm test -- exportOrders` pass; verifier: PASS (1,000 rows in 1.8 s)
- Commit: pending
```

## Who writes it
The orchestrator, after plan approval (Status `planned`) and again in Step 6. No sub-agent, no script.

## The Why step
Ask ONE question set with three questions: goal, who it is for, success measure. Give three suggested answers for each. Build them from the task, the graph, and the last 5 ledger entries (so answers fit the product and don't repeat past work). The user can type their own answer.
- If the request already states the why, skip the questions. Confirm it in one line and use the user's words.
- Quote the user's own words where you can. Don't invent a goal or a number.

## Credibility rules
- **Evidence is real results only:** the command and whether it passed or failed, or the verifier's verdict. If nothing was run, write `unverified`.
- **Never claim a pass that was not observed.** A blocked or partial result is recorded as such.
- **Append-only.** Past entries change only in `Status` and `Commit`, with the date. Never rewrite another entry's Why, Decisions or Evidence.
- A new feature that reverses an older one says so in `Decisions` and names the older id.

## XS jobs
No questions. Write a short entry: `Why: <the user's request>`, `Decisions: none`, `Files` from the diff, and `Evidence` from the Step 4 check (or `unverified`). Write it once, in Step 6, with Status `done`.
