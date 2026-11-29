# The Defiant Jazz Incident: play it on your own machine

An observability murder mystery set on the Sleep Floor at Kipsake.

Kipsake rents your sleep: at night its Dreamers sleep in pods while their sleepwalking selves work the floor. During the Cocoa Hour, the floor's middle-of-the-night holiday party, the power goes out for five minutes. When it comes back, the night supervisor, Mr. Reginald Hale, is dead in the elevator. Kipsake recorded everything it could: badges, doors, chat, sleep rings, power, microphones, cameras, sleep bands and personnel records.

You work out who did it. The evidence is **telemetry** (logs, metrics and traces) loaded into a Grafana stack on your own machine, and you investigate it with your own AI agent. The story, the leads and the scoring are in the game's web page; this repository is the evidence and the stack that serves it.

This repository holds the stack and the case data, and nothing else: Loki, Prometheus, Tempo, Grafana, started together by Docker Compose, plus the telemetry and the loader that fills them. Nothing in it connects to Grafana Cloud, and it holds no story or solution. The game itself is at <https://nicolevanderhoeven.com/defiantjazz/>.

## What you need

- **Docker with Compose** (Docker Desktop, or Docker Engine with the Compose plugin). Nothing else: no Python.
- **Git**, to clone this repository.
- **An AI agent** that can query Grafana, such as [Claude Code](https://docs.claude.com/en/docs/claude-code), Cursor or [Codex](https://github.com/openai/codex), with its own account or API key. Step 2 explains the two ways to connect it, the Grafana MCP server or [`gcx`](https://gra.fan/gcxrepo), and helps you pick. No agent? You can still paste [`game/ai-evidence/case-bundle.md`](game/ai-evidence/case-bundle.md) into any chatbot and ask it questions.

## 1. Clone it and start the stack

```sh
git clone https://github.com/nicolevanderhoeven/defiantjazz-player.git
cd defiantjazz-player/local
./up.sh
```

`./up.sh` is the way to start the stack. If another program already uses port 3000 (Grafana), it picks a free port by itself, saves it in `local/.env` so the next run and your links stay the same, starts the stack, and prints the real addresses at the end: the Grafana URL and an optional `gcx login` line. Use that address wherever this guide says `localhost:3000`. (Advanced: plain `docker compose up -d` also works, but it does no port handling, so a taken port leaves the stack half started.)

The first start pulls the images and builds a small loader, then loads the case: about two minutes. `docker compose ps -a` shows the `loader` as `Exited (0)` once the case is in.

Grafana, where the evidence lives, is at <http://localhost:3000>. Anyone on your machine can look around without signing in; sign in as `admin` / `admin` to change things. Every port is bound to `127.0.0.1`, so nothing is reachable from your network.

## 2. Connect your AI agent: pick ONE route

The evidence is in three Grafana data sources: Loki (logs), Prometheus (metrics) and Tempo (traces). Your agent needs a way to query them. Pick one:

- **Route A: the Grafana MCP server.** MCP (Model Context Protocol) is a standard way to give an AI agent tools. You add the stock, open-source [Grafana MCP server](https://github.com/grafana/mcp-grafana) to your agent once, pointed at the Grafana in this stack, so the same entry later works against your own Grafana. It runs on your machine through [`uvx`](https://docs.astral.sh/uv/getting-started/installation/) (install `uv` first), not in the stack. Pick this if your agent supports MCP, as Claude Code, Cursor and Codex do.
- **Route B: `gcx`.** `gcx` is the command line for Grafana. Your agent runs `gcx` commands in your terminal to query the data sources. Pick this if your agent can run shell commands and you'd rather not use MCP.

Both routes end by starting your agent in this repository's folder (the one you cloned), not a new empty folder. The repository's [`AGENTS.md`](AGENTS.md) (and `CLAUDE.md`, which points to it) holds your agent's instructions, and Claude Code, Codex, Cursor and many other agents read it by themselves, so there is nothing to copy or paste. The case's raw evidence is in this folder as plain files, so the instructions tell your agent not to open them, and Claude Code and Cursor are also set up to block it, so your agent has to query Grafana like an investigator.

The instructions tell your agent to use only the route you set up, and to run `gcx` as `gcx --context dj-local ...` (never without it) so it never reaches another Grafana you use. If you allow your agent's commands in advance, a rule for commands starting with `gcx --context dj-local` covers them.

Then follow one route's steps, running its commands from `local/` unless a step says otherwise.

**Route A: the Grafana MCP server**

1. Add the server to your agent, as a local (stdio) server named `grafana-local` that runs `uvx mcp-grafana`. In Claude Code, run:

   ```sh
   claude mcp add --scope user grafana-local \
     -e GRAFANA_URL=http://localhost:3000 \
     -e GRAFANA_USAGE_STATS=false \
     -- uvx mcp-grafana --disable-write
   ```

   `--scope user` makes the server available from any folder, including this repository's. It needs no login or key, because this local Grafana lets anyone on your machine read it. `--disable-write` keeps it read-only and `GRAFANA_USAGE_STATS=false` stops it sending usage statistics. In another MCP agent, open its MCP settings and add the same entry, for example (Cursor's `.cursor/mcp.json`):

   ```json
   {"mcpServers": {"grafana-local": {
     "command": "uvx",
     "args": ["mcp-grafana", "--disable-write"],
     "env": {"GRAFANA_URL": "http://localhost:3000", "GRAFANA_USAGE_STATS": "false"}
   }}}
   ```

   If `./up.sh` moved Grafana to another port, use that port in `GRAFANA_URL`. To investigate your own Grafana later, change only `GRAFANA_URL` (and add a service account token as `GRAFANA_SERVICE_ACCOUNT_TOKEN`).

2. Check that the agent can reach the server. In Claude Code, run `claude mcp list`. Success is a line like `grafana-local: uvx mcp-grafana --disable-write - ✔ Connected`. If it says it failed, refer to [If a step fails](#if-a-step-fails).

3. Print the time range of the incident night:

   ```sh
   docker compose logs --no-log-prefix gcx-token | grep 'The incident night'
   ```

   It prints a line like `The incident night (UTC): from 2026-11-11T20:30:00Z to 2026-11-12T04:00:00Z, case_run="2026-11-11".` The case happened in the past, so a relative time range finds nothing; your agent works out the night itself, and this line only confirms the stack loaded the case. If nothing prints, see the troubleshooting section below.

4. Start your agent in the folder you cloned (this repository), not a new empty folder:

   ```sh
   cd ..
   claude
   ```

   Keep your agent's auto-approve ("yolo" or `--force`) mode off, so reads of the evidence files stay blocked or ask you first. The block is protection in practice, not a guarantee.

   Use `codex` for Codex, or open the repository folder in Cursor. The first time, the agent may ask you to sign in. Then type `Start the Defiant Jazz case.` Your agent finds the incident night itself, so you don't need to give it the times. To check the connection, ask `Which data sources can you query?` It should name Loki, Prometheus and Tempo.

**Route B: `gcx`**

1. Check that `gcx` is installed by running `gcx --version`. If the command isn't found, install it. On macOS or Linux, run `brew install gcx`. For other systems or options, follow the install instructions in the [`gcx` repository](https://gra.fan/gcxrepo). Run `gcx --version` again to confirm.

2. Check that `gcx` can see the data sources. This repository carries a ready-made [`.gcx.yaml`](.gcx.yaml) that defines the `dj-local` context for the stack's Grafana at `http://localhost:3000`. There is nothing to log in to, no token and no `GCX_CONFIG` file to set: Grafana lets anyone on your machine read it. `gcx` reads `.gcx.yaml` only from the folder you run it in, so run this from the folder you cloned (not from `local/`):

   ```sh
   cd ..
   gcx --context dj-local datasources list
   ```

   Success is a table with three rows: `loki`, `prometheus` and `tempo`. If you get an error or an empty table, refer to [If a step fails](#if-a-step-fails). Your own `gcx` logins are untouched, and `.gcx.yaml` doesn't change which context you use anywhere else.

   If `./up.sh` moved Grafana off port 3000, change the port in the `server` line of `.gcx.yaml` to the one it printed.

3. Optional: print the time range of the incident night, to confirm the stack loaded the case (from `local/`):

   ```sh
   docker compose logs --no-log-prefix gcx-token | grep 'The incident night'
   ```

   It prints a line like `The incident night (UTC): from <start> to <end>, case_run="...".` The case happened in the past, so a relative time range finds nothing; your agent works out the night itself. The first run can take a minute while the stack finishes loading. (The same `gcx-token` command also prints a `gcx login` line with a read-only token. You don't need it; it is there if you want to practise logging in with a token, as you would on a Grafana that needs one.)

4. Start your agent in the folder you cloned (this repository), not a new empty folder, so it picks up `.gcx.yaml`:

   ```sh
   claude
   ```

   Keep your agent's auto-approve ("yolo" or `--force`) mode off, so reads of the evidence files stay blocked or ask you first. The block is protection in practice, not a guarantee.

   Use `codex` for Codex, or open the repository folder in Cursor. The first time, the agent may ask you to sign in. Then type `Start the Defiant Jazz case.` Your agent finds the incident night itself, so you don't need to give it the times. To check the connection, ask `Which data sources can you query?` It should name Loki, Prometheus and Tempo.

   To use `gcx` on your own Grafana afterwards, leave this folder and run `gcx login <name> --server <your Grafana URL>`; the game's `.gcx.yaml` only applies inside this folder.

## 3. Play

Open the game in local mode: <https://nicolevanderhoeven.com/defiantjazz/?where=local>

It tells the story, gives you example questions to put to your agent, and scores your accusation. Your agent investigates in the stack you just started; the game's commands and its Grafana Explore link point at `localhost`, so they use your own copy of the case. It expects the default ports (3000 for Grafana). The game's first screen repeats the connect commands from this section.

## 4. Stop

From the `local/` folder:

```sh
docker compose down      # stops the stack and keeps the case loaded
docker compose down -v   # also wipes the case and Grafana's data (the next `up` loads it again)
```

## Good to know

- **A port is already taken?** You don't need to do anything: `./up.sh` notices, picks a free port (for example 3300 for Grafana), saves it in `local/.env` (a hidden file, which also holds the administrator password if you want to change it before the first start), and prints the addresses to use. Use them wherever the commands and the game page show `3000`. The login line in Route B already uses your port. To go back to the defaults, delete the `DJ_*_PORT` lines from `local/.env`. Loki, Prometheus and Tempo aren't published, so they can't clash with anything; the optional `docker-compose.expose.yml` in `local/` publishes them if you want to reach them from your own machine.
- **Watch your agent investigate.** Every query your agent runs through the MCP server or `gcx` is a request to Grafana, and Grafana records it as a trace in the same local Tempo, so you can open Grafana and see what it asked. Set `DJ_GRAFANA_TRACES=` (empty) in `local/.env` to switch that off.
- **Loki is slow to see old lines** for about a minute after the case is first loaded. If a query finds nothing in a fresh stack, wait and retry.

### If a step fails

- **`docker compose up -d` says `address already in use`, or `port is already allocated`.** You started the stack without `./up.sh`, which does no port handling, and some of it didn't start. Run `./up.sh` in `local/`: it picks free ports and starts everything. Nothing else needs cleaning up.
- **A command prints nothing, or says it's waiting.** On a first start it can wait up to a few minutes for the loader, which fills the stack with the case. If it prints nothing, run `docker compose ps -a` until `loader` shows `Exited (0)`, then run the command again.
- **`claude mcp list` doesn't show `✔ Connected`.** Check that `uvx` runs (`uvx mcp-grafana --help`; if the command isn't found, install [`uv`](https://docs.astral.sh/uv/getting-started/installation/)), that Grafana opens at <http://localhost:3000> (run `./up.sh` in `local/` if it doesn't), and that `GRAFANA_URL` has your port if `./up.sh` moved it.
- **`gcx --context dj-local datasources list` fails or shows no rows.** Run it from the folder you cloned (not `local/`), where `.gcx.yaml` is, and check that Grafana opens at <http://localhost:3000> (if `./up.sh` moved the port, the same port must be in `.gcx.yaml`).

## What's in this repository

| Folder | What it holds |
|---|---|
| `local/` | The Docker Compose stack: Loki, Prometheus, Tempo, Grafana (with its data sources and a starting dashboard) and the optional `gcx` token helper. `up.sh` starts it and picks free ports if the defaults are taken. |
| `telemetry/` | The case's evidence: door and badge events, chat, system logs, metrics and records. |
| `loader/` | The small loader that puts the telemetry into the stack. |
| `AGENTS.md`, `CLAUDE.md` | The instructions your AI agent starts from (`CLAUDE.md` points to `AGENTS.md`). Also `.cursorignore` and `.claude/settings.json`, which keep Cursor (`telemetry/`, `game/`, `loader/` and `local/`) and Claude Code (`telemetry/`, `game/` and `loader/`) from reading the raw evidence files. |
| `agent-kit/` | A copy of `AGENTS.md`. A test keeps the two the same. |
| `game/ai-evidence/` | The case file for pasting into a chatbot. |

## Licence

The code in this repository (the Docker Compose stack, the loader, the scripts and the tests) is licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Nicole van der Hoeven.

The game's images, artwork, audio and music are not covered by that licence. They are all rights reserved, and you need permission to reuse them. (This repository holds none of them today; the notice applies to any that are added here and to the game at <https://nicolevanderhoeven.com/defiantjazz/>.)
