# Configuration

Everything Opium reads from `~/.pi/agent/opium.json`, the only configuration file. Back to the [README](../README.md).

Not sure the file does what you meant? Run `/opium-doctor` in Pi: it checks
the config, every agent's models and credentials, the council, skills, MCP
servers and the runner, and `/opium-doctor --live` also pings each model.

## Agents and `opium.json`

Out of the box no agent has a `model`, so every agent, council seats
included, runs on the model of your Pi session. Set models per agent, or
keep a few setups as presets. For example, the models Opium was tuned
with:

```json
{
  "preset": "tuned",
  "presets": {
    "tuned": {
      "scout": { "model": "openai-codex/gpt-6-luna" },
      "researcher": { "model": "openai-codex/gpt-6-luna" },
      "senior": { "model": "openai-codex/gpt-6-astra" },
      "designer": { "model": "opencode-go/kimi-k2.7-code" },
      "fixer": { "model": "openai-codex/gpt-6-luna" },
      "fast-generic": { "model": "openai-codex/gpt-6-luna" },
      "vision": { "model": "openai-codex/gpt-6-luna" },
      "councillor-alpha": { "model": "openai-codex/gpt-6-luna" },
      "councillor-beta": { "model": "opencode-go/deepseek-v4-pro" },
      "councillor-gamma": { "model": "opencode-go/glm-5.3" },
      "council": { "model": "opencode-go/kimi-k3" }
    }
  }
}
```

Presets for each subscription to copy: [models.md](models.md).

When all three council seats resolve to the same model, `/council` and the
`council` tool add a note: the answers are not independent opinions.

Agent prompts are in `agents/*.md`, with structural metadata only (`name`,
`description`, `tools`, `advertise`, `contextFiles`); copy a file to
`~/.pi/agent/agents/` to replace it. A runtime key (`model`, `thinking`,
`timeoutMs`, ...) in an `.md` is an error: those values live in
`~/.pi/agent/opium.json`, the single configuration file. The shipped defaults
for every agent are in `defaults/opium.json`; on first run, when
`~/.pi/agent/opium.json` does not exist, it is created as a copy of them. An
existing file is never touched or merged with the defaults. Example:

```json
{
  "orchestrator": true,
  "wake": { "enabled": true, "intervalMs": 300000 },
  "preset": "cheap",
  "presets": {
    "base": { "fixer": { "model": "openai-codex/gpt-6-sol" } },
    "cheap": { "extends": "base", "senior": { "thinking": "low" } }
  },
  "agents": {
    "senior": { "model": "anthropic/claude-fable-5-1", "thinking": "high" },
    "fixer": {
      "timeoutMs": 7200000,
      "idleTimeoutMs": 600000,
      "wrapUpMs": 180000,
      "gitGuard": true,
      "skills": ["tdd"]
    },
    "councillor-alpha": {
      "model": "openai-codex/gpt-6-sol",
      "fallbackModels": ["anthropic/claude-fable-5-1"]
    },
    "councillor-beta": {
      "model": "anthropic/claude-fable-5-1",
      "fallbackModels": ["openai-codex/gpt-6-sol"]
    },
    "councillor-gamma": { "model": "anthropic/claude-opus-5-5" },
    "council": { "model": "anthropic/claude-fable-5-1" }
  }
}
```

- `orchestrator`: enable the orchestrator prompt (`/orchestrator on|off`).
- `wake { enabled, intervalMs }`: periodic wake-up for running background
  agents.
- `preset` / `presets`: named sets of per-agent overrides; a preset may
  `extends` another. `/opium-preset [name|off]` lists or switches.
- `agents.<name>`: per-agent overrides, also valid inside a preset. Council
  seats (`councillor-alpha|beta|gamma`) and the synthesizer (`council`) are
  ordinary agents and use the same overrides.

Override fields (unknown fields are errors; an invalid value is reported as a
warning and that field is ignored). When `opium.json` sets nothing for an
agent, the built-in fallbacks apply: model `inherit` (the parent session's),
thinking inherited, no timeouts, `background` false, `permissionAsks`
`forward`, `gitGuard` true, no skills.

| Field            | Value                                                     |
| ---------------- | --------------------------------------------------------- |
| `model`          | `provider/id`                                             |
| `fallbackModels` | list of `provider/id`                                     |
| `thinking`       | `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` |
| `timeoutMs`      | positive number (ms), the hard cap on a generation        |
| `idleTimeoutMs`  | positive number (ms), stop after this long with no events |
| `wrapUpMs`       | positive number (ms), grace to answer after `timeoutMs`   |
| `toolTimeoutMs`  | positive number                                           |
| `maxConcurrent`  | positive integer, most active runs at once (default none) |
| `background`     | `true` / `false`                                          |
| `permissionAsks` | `forward` or `deny`                                       |
| `gitGuard`       | `true` / `false`                                          |
| `skills`         | list of skill names                                       |
| `mcpServers`     | list of MCP server names                                  |
| `extensions`     | list of Pi package names to load into the agent           |
| `extraTools`     | list of tool names or `*` patterns to allow the agent     |

`maxConcurrent` caps the agent's active runs in the session: a spawn or
revive past it is refused with a hint (wait, `agent_message` the running
one, or gather facts with scouts first). The shipped defaults set it to 1
for senior.

`mcpServers` gives an agent MCP servers, for example servers added with
`pi mcp add`. It replaces any `mcp:<server>` entries in the agent's `.md`
`tools` (custom agents may keep using those as a default). Pi's built-in MCP
is used when it has the server enabled; otherwise the server is looked up in
the `pi-mcp-adapter` config (`~/.config/mcp/mcp.json`) and that extension is
loaded for the agent. A server found in neither is skipped without a warning.
Council seats get no MCP servers. By default scout, fixer, senior, reviewer and tester ask
for a server named `codegraph`, and researcher for `gh_grep` (GitHub code
search; its library docs come from the `ctx7` CLI, not MCP): if you have one, they use it; if not,
nothing happens.

`extensions` loads installed Pi packages into the agent, on top of the ones it
already needs. Packages it knows get their read-only tools allowed: for
`pi-lens` that is `lsp_navigation`, `lens_diagnostics`, `ast_grep_search`,
`ast_grep_outline`, `symbol_search`, `read_symbol` and `read_enclosing`
(Opium switches on the ones pi-lens keeps inactive before the agent starts).
For an agent that cannot edit files, `lsp_navigation` operations that change
files (`rename`, `rename_file`, `codeAction`, `executeCommand`) are refused. `extraTools` allows more tools by name or `*` pattern, for
example `ast_grep_replace`. Both apply only to agents with a tool list, and
council seats never get extensions. `/opium-doctor` warns when a package is
not installed (`pi install npm:pi-lens`).

```json
{
  "agents": {
    "senior": { "extensions": ["pi-lens"] },
    "fixer": { "extensions": ["pi-lens"], "extraTools": ["ast_grep_replace"] }
  }
}
```

`timeoutMs` is the wall-clock cap of one generation. When it expires the agent
is asked to give its final answer and is stopped only if none arrives within
`wrapUpMs`; a wrapped-up answer is reported with a note, and a stopped run
(`timed_out`) keeps its session, so `agent_revive` can get its report or
continue. `idleTimeoutMs` stops an agent that produced no events for that long;
it is paused while a tool runs or a person is asked.

Precedence, per field, lowest to highest: the built-in fallbacks < the active
preset < `agents`.

Run transcripts are kept in `~/.pi/agent/opium/runs/`.

## Images and vision

vision is only used where a model cannot see images. If your session model
can, it reads images itself and vision is left out. If it cannot, images
you attach are saved to `.pi/opium/images/<session>/` in the project
(add it to `.gitignore`) and handed to vision. scout, researcher, senior
and designer whose own model cannot see images get a `vision` tool that
runs the vision agent for them, one level deep.

## Live agent panes

Inside herdr or tmux, each running agent opens a read-only pane next to
yours with its tool calls, thoughts and answers; it closes a few seconds
after the agent finishes. At most three are open at once. Set
`"panes": false` to turn them off, or `"panes": { "max": 2, "multiplexer":
"tmux" }` to tune them.
