# Process to Diagram

[![CI](https://github.com/KellerAI/process-to-diagram/actions/workflows/ci.yml/badge.svg)](https://github.com/KellerAI/process-to-diagram/actions/workflows/ci.yml)

Paste a process, get a clean editorial diagram.

```text
You:   Customer signs up, we verify email, then a human approves large accounts.
Agent: Decided: swimlane, left to right, accent on the approval step. Three lanes: Customer, System, Reviewer.
       Wrote diagram.html (self-contained, inline SVG, 7 nodes). Checked: labels fit, contrast above 4.5 to 1, text at least 12 px.
       Not checked: whether this is the right approval rule for your business.
       Want a PNG? I need a headless browser for that; none found here, so I can only give you the HTML.
```

Illustrative transcript, not a recorded run. A recorded demo replaces it before the first release.

Turns a pasted process, architecture or data story into a self-contained HTML diagram with inline SVG, with SVG or PNG export on request. Portable Agent Plugins 1.0 package for Hermes Agent and for OpenAI Codex and the ChatGPT desktop app: a root `plugin.json` and two skills.

## Install

Install lines pin the release payload commit. It holds every file the plugin loads; the `v0.1.0` tag adds only this pin to the README and the changelog.

Hermes Agent:

```bash
hermes plugins install KellerAI/process-to-diagram --ref 85cc3498efbd64d48e6ed8e42f05c9f651a80be8 --no-enable
hermes plugins enable process-to-diagram
```

Portable packages stay disabled until you enable them, and enabling takes effect on your next session. Hermes namespaces portable skills by plugin. On Hermes 0.22 they load as `agent-plugin-process-to-diagram-db22823f:get-started`, `agent-plugin-process-to-diagram-db22823f:make-diagram`.

OpenAI Codex:

```bash
codex plugin marketplace add KellerAI/process-to-diagram --ref 85cc3498efbd64d48e6ed8e42f05c9f651a80be8
codex plugin add process-to-diagram@kellerai-process-to-diagram
```

`codex plugin add` enables the plugin when it installs it. `codex plugin remove process-to-diagram@kellerai-process-to-diagram` uninstalls it and keeps the marketplace. Skills load in Codex as `process-to-diagram:get-started`, `process-to-diagram:make-diagram`. The ChatGPT desktop app reads the same `.agents/plugins/marketplace.json` format according to OpenAI's plugin documentation; it has not been tested separately here.

Tested on 2026-11-26 with Hermes Agent 0.22.0 and Codex 0.166.0: pinned install, `hermes plugins validate` and `doctor`, and the Codex marketplace listing. Skill loading and enable/disable were verified on the sibling plugin `weekly-bot-upgrade-reviewer`, which has the same package layout; they were not repeated here.

## Skills

| Skill | Use it when |
|---|---|
| `get-started` | You have just enabled the plugin. It asks what you diagram, where it is used and which look you want, then makes a first diagram. |
| `make-diagram` | You paste a process, architecture or data story, or a Mermaid, draw.io, Excalidraw or PlantUML file, and want a clean diagram. |

## What it needs

- Nothing for the HTML and SVG output.
- PNG or SVG export needs a headless browser or converter on the computer. The plugin checks first and says so if none is available.


## What it does not do

- It does not post, share, publish or send a diagram.
- It does not invent metrics, quotes, names or steps, and does not use brand colors or logos you did not supply.
- It does not check that your process is correct.

## Disclosure

- Writes diagram files to the location you choose. The plugin ships no scripts; any converter it uses is one already on your computer, and it asks first.
- No network calls of its own and no telemetry.
- Model calls are your host's own; the plugin adds none.
- Skills only: no tools, hooks, MCP servers, scripts, compiled binaries, stored credentials or telemetry.

## Privacy, Support, and Claude Directory

This skills-only plugin complies with Section 1.E of the [Anthropic Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy). It runs locally inside your assistant, makes zero network calls to KellerAI servers, and collects zero conversation or prompt data.

- Support: https://kellerai.io/contact
- Privacy Policy: https://kellerai.io/privacy

## Honest limits

- Layout is composed by the model, not a layout engine, so dense graphs may need a manual nudge or a split into two diagrams.
- PNG and SVG export depend on tools on your computer.
- The diagram shows only what you described.
- The approval rule is an instruction to the model, not an enforced lock. Your host's approval settings are what actually block an unapproved action.

## Measured evaluation

No measured results yet. `evals/cases.md` lists the scenarios each release is scored on. Results, including failures, are published here per release.

## Development

```bash
python -m unittest discover -s tests -v
python scripts/check_plugin.py
```

Standard library only; no install needed. See `AGENTS.md`.

## License and credit

Apache-2.0. See `LICENSE` and `NOTICE`.

Built by KellerAI (https://kellerai.io). KellerAI on X: [@KellerAI_KAI](https://x.com/kellerai_kai) · Jonathan Bowe, Co-Founder & COO, on X: [@KellerAI_COO](https://x.com/KellerAI_COO) · LinkedIn: https://www.linkedin.com/in/jonathan-bowe-kellerai

KellerAI is not affiliated with or endorsed by Nous Research, xAI or OpenAI.
