# CLAUDEW

*Built to collaborate, not to work autonomously.*

![Four color-coded Claude Code agents in iTerm2 tabs](cover.png)

CLAUDEW runs up to four Claude Code agents in parallel. Each agent works in its own Docker worker with its own color,
home folder and SSH key, and with the same dev tools, rules and skills. An agent takes a task to a pull
request; you keep the review and the merge.

Use it to work on several issues of one backlog at the same time, to make one change across many repos, or to keep a
long migration in one agent while you work with another.

## How it works

- **One image, four workers.** `docker/Dockerfile` builds an Ubuntu 24.04 image with Claude Code, Java 25, the Quarkus
  CLI, Node 22, `gh` and the Docker CLI. `compose.yaml` starts four workers from it (`red`, `green`, `blue`, `yellow`),
  each with 1 CPU and 2 GB of memory.
- **Isolated home folders.** Each worker mounts `volumes/<color>/` as its home: the clones, SSH key, git config and
  Claude Code state of one agent are not visible to the others.
- **Shared conventions.** `home/` is baked into the image. On each start, `docker/entrypoint.sh` copies all of it
  into the home folder: the global `CLAUDE.md`, path-scoped rules (Java, SQL, Bash, ADR), skills, PR review
  subagents, reference docs and the status line. Edit these files in `home/`, not in a worker.
- **Color-coded terminals.** `open.sh` waits for the health check of the worker, sets the iTerm2 tab colors and
  attaches to the agent.

## Quick start

Requirements: Docker with Compose, macOS with iTerm2 (for `open.sh`), access to Claude Code and a GitHub token.

```bash
cp .env.sample .env   # git name and email, GitHub token: shared by all workers
./open.sh -i          # all four agents, each in its own iTerm2 tab
./open.sh -R          # only the red agent, in this terminal (-G, -B, -Y for the others)
```

On the first start, each worker makes an SSH key in `volumes/<color>/.ssh/`: add it to GitHub, and log in to Claude
Code once in each worker. Optional: `CLAUDEW_RC=true` turns on Claude Code Remote Control; `FORWARDED_PORTS` makes
`localhost:<port>` in a worker reach the same port on the host.

## Customize

The setup fits my stack (Java/Quarkus, GitHub flow, iTerm2), but nothing in it is mandatory. Change the tools in
`docker/Dockerfile`, the instructions in `home/.claude/CLAUDE.md`, and the rules, skills and subagents in
`home/.claude/`. The domain terms are in [CONTEXT.md](CONTEXT.md).

## Security

Each agent runs with `--dangerously-skip-permissions`. The worker isolates the files of an agent from the host and
from the other agents. It does not isolate more than that:

- Each worker mounts the host Docker socket (to run Docker and Testcontainers), which gives control of the host.
- All workers share one Docker network and reach the services of the host through `host.docker.internal`.
- Each agent can push to each repo that the shared GitHub token reaches.

Use a machine and a token that you trust the agents with, and review each PR yourself.

## License

[MIT](LICENSE). The `frontend-design` skill in `home/.claude/skills/frontend-design/` keeps its own license
([Apache-2.0](home/.claude/skills/frontend-design/LICENSE.txt)).
