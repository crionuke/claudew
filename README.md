# CLAUDEW

*Built to collaborate, not to work autonomously.*

![Four color-coded Claude Code agents in iTerm2 tabs](cover.png)

CLAUDEW runs up to four Claude Code agents in parallel. Each agent works in its own Docker container with its own
color, its own home folder, its own git identity and the same set of dev tools, rules and skills. You give each agent
a task, the agent takes it to a pull request, and you do the review and the merge.

## Why

One Claude Code session in one terminal is a bottleneck when the backlog has several independent tasks. CLAUDEW
gives each task its own agent:

- **Parallel backlog.** Several agents work on different issues of one repo. Each agent has its own clone and its
  own PR.
- **Hand off, then review.** An agent goes all the way to a PR. You keep the review and the merge.
- **Cross-repo changes.** One agent edits each affected repo and opens a PR in each.
- **Long background jobs.** One agent does a migration or a large refactor while you work with another one.
- **Same conventions everywhere.** Each agent gets the same rules, skills and review subagents, so a new repo starts
  with your conventions.

## How it works

```
host (macOS + iTerm2)
│
├── open.sh ──► docker compose ──► 4 workers from one image
│                                  ┌───────────┬───────────┬───────────┬───────────┐
│                                  │ red       │ green     │ blue      │ yellow    │
│                                  │ claudew   │ claudew   │ claudew   │ claudew   │
│                                  │ 1 CPU, 2G │ 1 CPU, 2G │ 1 CPU, 2G │ 1 CPU, 2G │
│                                  └─────┬─────┴─────┬─────┴─────┬─────┴─────┬─────┘
└── volumes/<color>/ ◄───────────────────┴───────────┴───────────┴───────────┘
    (home folder of each worker: workspace clones, SSH key, git config, Claude state)
```

- **One image, four workers.** `docker/Dockerfile` builds an Ubuntu 24.04 image with Claude Code, Node 22, Java 25
  (Temurin), the Quarkus CLI, the GitHub CLI and the Docker CLI. `compose.yaml` starts four services from it: `red`,
  `green`, `blue` and `yellow`. Each service has CPU and memory limits.
- **Isolated home folders.** Each worker mounts its own `volumes/<color>/` folder as its home. The clones, the SSH
  key, the git config and the Claude Code state of one agent are not visible to the other agents.
- **Shared conventions.** The `home/` folder is baked into the image. On each start, `docker/entrypoint.sh` copies it
  over the home folder of the worker: the global `CLAUDE.md`, the path-scoped rules (Java, SQL, Bash, ADR), the
  skills and the PR review subagents. A change in `home/` reaches all agents on the next build.
- **First run setup.** The entrypoint makes an SSH key and a git config for the worker, sets the Claude Code status
  line and writes a readiness marker. The compose health check waits for the marker, so `open.sh` attaches only to a
  ready worker.
- **Color-coded terminals.** `open.sh` sets the tab, cursor and background colors of iTerm2 for each worker, so you
  always know which agent you talk to.
- **Optional extras.** `CLAUDEW_RC=true` turns on Claude Code Remote Control with the worker letter as the session
  prefix. `FORWARDED_PORTS` forwards ports from the `localhost` of the worker to the host, for tools that expect a
  service on `localhost`.

## Requirements

- Docker with Docker Compose.
- macOS with iTerm2 for `open.sh -i` and the colors. On other systems, use `docker compose` directly.
- Access to Claude Code: a Claude subscription or an API key.
- A GitHub token for `gh`.

## Quick start

1. Clone the repo.
2. Copy `.env.sample` to `.env` and fill in the values.
3. Start the agents:

```bash
./open.sh -i          # all four agents, each in its own iTerm2 tab
./open.sh -R          # only the red agent, in the current terminal (-G, -B, -Y for the others)
./open.sh             # usage
```

`open.sh` builds the image and starts each worker when it is necessary.

## Customize

The repo is set up for my stack: Java and Quarkus, GitHub flow and iTerm2. Nothing of it is mandatory:

- Change the tools of the base image in `docker/Dockerfile`.
- Change the global instructions in `home/.claude/CLAUDE.md`.
- Add, remove or edit the rules in `home/.claude/rules/`, the skills in `home/.claude/skills/` and the subagents in
  `home/.claude/agents/`.
- Change the resource limits in `compose.yaml`.

The domain terms (Agent, Worker, Session, Subagent, Rule) are in [CONTEXT.md](CONTEXT.md).

## Security

Each agent runs with `--dangerously-skip-permissions`, so it does not ask before each step. The container isolates
the files of the agent from the host and from the other agents. The isolation has limits:

- Each worker mounts the Docker socket of the host, so that the agent can run Docker and Testcontainers. Access to
  the Docker socket gives control of the host Docker and, through it, of the host.
- The agent has your GitHub token and can push to each repo that the token reaches.

Use CLAUDEW on a machine and with a token that you trust the agents with. Keep the review and the merge of each PR
for yourself.
