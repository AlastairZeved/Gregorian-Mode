# Gregorian Mode

## At a Glance

Gregorian-Mode is an agent plugin built for designing with intention, your intention. It targets two mimetic sources of failure in agentic design: reasoning-execution collapse and conventional-pattern gravity. Five auto-firing skills built to maintain a user's stated intention for an idea throughout the building process as the agent works, translating intention to decisions in design systems, tokens, and UI, by running in the background. For existing work, a design audit can be invoked via `/fix-my-design`.

If a decision cannot resolve without defaulting to standard, trendy/popular, or basic patterned choices without justifying its use in both form and function, a subagent is deployed to interrogate it.

These skills auto-fire and each one opens with a line describing when it applies; an agent reads that line and loads the skill whenever a session matches what it says. For example, `form-is-function` is invoked in any session touching a design or product decision.

## Purpose

Gregorian Mode exists because two failure patterns keep producing poorly designed apps, websites, and software — and it's not a knowledge problem. The model can reason through design decisions coherently and even weigh different choices against each other with reasoning that balances the user's intended needs, then calls its own analysis **"overthinking"**, and proceeds to reach for conventional patterns, defaults, and popular/trendy choices simply because they're widely used: it builds slop.

| The failure pattern | What Gregorian Mode does about it |
|---|---|
| **The reasoning–execution collapse.** An agent generates correct, specific design analysis, then labels that reasoning "overthinking," rushes execution, and produces output that contradicts the analysis it just completed. Correct it mid-session and it will repeat the same loop, collapsing every time. In research, this is documented in: the Berkeley/ETH paper *The Danger of Overthinking* (Cuadron et al., 2025) identifies it as the Reasoning-Action Dilemma across 4,018 recorded agent task runs ([arXiv:2502.08235](https://arxiv.org/abs/2502.08235)), and *Large Reasoning Models are not thinking straight* ([arXiv:2507.00711](https://arxiv.org/abs/2507.00711)) shows that models disregard correct solutions even when someone hands them one. | The `reasoning-execution-design-coherence` skill is built directly against that collapse. |
| **Conventional-pattern gravity.** Renaming is not redesigning. Left unopposed, agents reach for the nearest conventional pattern — the card, the tab strip, the modal window that drops over everything else, the badge pinned to a corner, the panel of filters; no amount of stylization fixes a form that serves no function. | The `form-is-function` skill strips the artificial binary choice between form and function that comes with weighting them individually and allows reasoning through choices that serve both form and function holistically. |

## Mechanism

Five auto-firing skills — they carry a line describing when they apply, and the agent loads them when a session matches. So they run in the background rather than by command.

| Skill | Built against |
|---|---|
| `reasoning-execution-design-coherence` | The reasoning–execution collapse |
| `form-is-function` | Conventional-pattern gravity |

When a choice can't be resolved without defaulting to convention/trend/basic, a subagent is deployed to interrogate it. `/fix-my-design` runs an audit on existing work.

## Philosophy

Design and function are one set of questions applied until value holds up on both counts — "no tradeoff." A green button that is green because other buttons are green has failed; a component placed because an action needed a home has failed. Every choice, including the obvious ones, is vetted through eight questions:

1. What is it fully?
2. What has it been?
3. What could it be?
4. Does its design add value to use?
5. Does its function borrow from form?
6. What would be surprising?
7. What does it connect to at every scale?
8. Can it tie to something in progress?

Plus rollback, not patch — you can't reason with poisoned context; roll back to the last coherent position and rebuild.

## AI-agent value-add

This is the most interesting diagnosis of the two failure patterns above and the most transferable. The "reasoning–execution collapse" is precisely the pathology of agents with long reasoning traces — they think well, then collapse into defaults. Gregorian Mode's answer is to make the reasoning binding by routing consequential choices through an interrogator subagent that cannot silently be overridden. The rollback-not-patch rule is good agent-hygiene advice independent of design.

## Warning

These skills are watchful and will interrupt; if you don't want that, disable the plugin rather than argue with it mid-session.

## Install

The plugin is plain markdown that a compatible agent discovers on load. All skills live under `skills/`; the root `plugin.json` is an [Agent Plugins 1.0.0](https://agent-plugins.org/specification) manifest — a plain statement of what the plugin is and where its pieces sit.

You can either point your agent at this repo and instruct it to install the plugin (easiest), or use the below CLI commands to manually install:

| Agent | Command / method |
|---|---|
| Claude Code | `git clone https://github.com/AlastairZeved/Gregorian-Mode.git`, then `claude --plugin-dir ./Gregorian-Mode` |
| Hermes Agent | `hermes plugins install AlastairZeved/Gregorian-Mode --no-enable`, `hermes plugins enable gregorian-mode`, `hermes gateway restart` |
| Codex | `git clone https://github.com/AlastairZeved/Gregorian-Mode.git`, then `codex plugin add ./Gregorian-Mode` |
| Cursor | `git clone https://github.com/AlastairZeved/Gregorian-Mode.git`, then Settings → Customize → Plugins (import the local copy) |
| GitHub Copilot | VS Code: "Install Plugin From Source" → `https://github.com/AlastairZeved/Gregorian-Mode` |
| OpenClaw | `openclaw plugins install git:github.com/AlastairZeved/Gregorian-Mode`, `openclaw plugins list` (verify: `Format: bundle`), `openclaw gateway restart` |
