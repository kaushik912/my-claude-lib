# my-claude-lib

Personal library of tested coding-agent skills, agents, commands and rules.

## Layout

- `skills/` — all skills (top-level so `gh skill` finds them). `skill-sync` installs them into projects as `.agents/skills/<name>` and `.claude/skills/<name>`.
- `claude/{agents,commands,rules}` — Claude Code agents, commands, rules (installed into projects' `.claude/` by `skill-sync --kind`).
- `registry/` — third-party skills vendored from GitHub, sources recorded in `skills-lock.json`: caveman (plus commit, stats), codebase-to-course, debug-live, debug-mode, find-docs, find-skills, java-springboot, karpathy-guidelines, langsmith (dataset, evaluator, trace), spring-ai-mcp-server-patterns.
- `tools/skill-sync` — install/pull/push skills between this lib and projects ([README](tools/skill-sync/README.md)).
- `tools/skill-inventory` — scan a tree for `.claude/skills` / `.agents/skills`; JSON of unique skills per project.
- `tools/agent-porter` — convert/install agents between Claude and Copilot formats ([README](tools/agent-porter/README.md)).

## Skills

| Skill | What it does |
|---|---|
| [spec](skills/spec/) | Resumable spec, plan, tasks and TDD workflow |
| [ticket-split](skills/ticket-split/) | Splits a big request into dependent tickets |
| [next-ticket](skills/next-ticket/) | Runs the next ready ticket of an epic |
| [ticket-spec](skills/ticket-spec/) | Runs one feature ticket unattended in a worktree |
| [ticket-fix](skills/ticket-fix/) | Fixes a bug from a ticket file |
| [e2e-grill](skills/e2e-grill/) | Discovers end-to-end test scenarios by interview |
| [code-lessons](skills/code-lessons/) | Teaches a repo by running it: you fire requests, then it explains what happened |
| [explain-drill](skills/explain-drill/) | Interview drill: explain a codebase and get graded |
| [cavewhat](skills/cavewhat/) | Explains a concept or error in plain language |
| [cc-guide](skills/cc-guide/) | Answers questions about Claude Code |
| [jdb-attach](skills/jdb-attach/) | Debugs a running Java app with jdb |
| [jfr](skills/jfr/) | Starts and stops a JFR recording |
| [jfr-analyze](skills/jfr-analyze/) | Reads a JFR recording and finds bottlenecks |
| [jira-query](skills/jira-query/) | Searches and updates Jira issues |
| [mysql-query](skills/mysql-query/) | Queries a project's MySQL database |
| [pm2bruno](skills/pm2bruno/) | Converts Postman scripts to Bruno |

## Use in a project: `skill-sync` (skills only)

```
tools/skill-sync/install.sh        # once per machine
skill-sync install spec ticket-spec   # lib -> project (no names = picker)
skill-sync status | pull | push | remove <name>
```

## Install elsewhere

```
gh skill install kaushik912/my-claude-lib <skill>
npx skills add kaushik912/my-claude-lib --skill <skill> --agent <agent>
/plugin marketplace add kaushik912/my-claude-lib     # Claude Code only
```
