# totem-config

The working configuration for [totem](https://github.com/nviiiivn/totem), a
fork of OpenCode with an enforcement layer. This is one person's real setup,
published so the agents, skills and plugins can be read and copied. Keys are
removed: every secret in `totem.json` is an `ENV:` reference.

## What is in here

| Path | What it holds |
|---|---|
| `totem.json` | The main config: providers, models, plugins, MCP servers and the six primary agents (build, plan, orchestrator, architect, engineer, operator). |
| `tui.json` | Plugins for the terminal interface. |
| `agents/` | 216 subagent definitions: 108 roles (code reviewer, backend developer, cloud architect and so on), each in two versions. The plain file uses the configured hosted model; the `-local` file runs the same role on a local Ollama model with tighter permissions. |
| `skills/` | 41 skills: step-by-step instructions an agent loads for one kind of job (deploys, migrations, PR review, postmortems, Docker, release smoke tests and others). |
| `plugin/behavior-conditioner.ts` | Strips sycophantic openers from a reply before it is saved to the transcript. |
| `plugins/session-transcript.mjs` | Writes each session out as a transcript. |
| `snippet/config.jsonc` | Settings for prompt snippets. |
| `.totempole/` | State for totempole, the rule-enforcement plugin. |
| `dcp.jsonc`, `totem-mem.jsonc`, `supermemory.jsonc` | Settings for context pruning and memory plugins. |

## Models it is set up for

- **Z.ai** GLM models (default: `zai/glm-5.2`, small model `zai/glm-4.7-flash`).
- **Ollama**, local: Gemma, Llama, Phi, DeepSeek R1 and Qwen builds tuned as agents.
- **OpenCode** hosted models and **OpenRouter** as extra providers.

The Anthropic provider is switched off in this config.

## Using it

This is a personal config, not an installer. Paths inside `totem.json` point
at one machine (`/home/nvii/...`) and need changing to yours.

```sh
git clone https://github.com/nviiiivn/totem-config ~/.config/totem
cd ~/.config/totem && npm install
```

Then set the environment variables that the `ENV:` references in
`totem.json` name, and edit the `file://` plugin paths.

To take only a part of it, copy single files out of `agents/` or `skills/`;
each one stands alone.

## Related

- [totem](https://github.com/nviiiivn/totem): the runner this configures.
- [lolcat-theme](https://github.com/nviiiivn/lolcat-theme): the rainbow home logo for the terminal interface.
