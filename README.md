# Project Governance

[中文说明](./README.zh-CN.md)

This repository contains a Codex skill for initializing, adopting, maintaining, and re-entering project-scoped governance in long-running repositories.

## Included files

- `SKILL.md`: the governance workflow contract
- `agents/openai.yaml`: prompt entrypoint metadata
- `assets/`: governance, context, task, and summary templates
- `references/governance-workflow.md`: workflow reference
- `references/acceptance-scenarios.md`: validation scenarios

## What the skill is for

Use this skill when a project needs durable rules for:

- authority routing
- governance initialization and adoption
- task and audit synchronization
- route-first reading and progressive disclosure
- context and recovery maintenance across compression, pause, and handoff
- lane selection for docs, review, probe, implementation, and structural rounds

The skill is designed around a few stable ideas:

- repository docs remain the source of project truth
- `AGENTS.md` carries persistent collaboration guardrails
- the skill supplies workflow, routing, and maintenance method
- route first, then expand only into the minimum relevant material
- keep governance, task, and recovery surfaces synchronized when a round changes future reading behavior

## Install

Copy this directory into your Codex skills directory as `project-governance`.

Expected layout:

```text
<CODEX_HOME>/skills/project-governance/
```

## Notes

- The skill is intentionally repository-agnostic. It does not assume one fixed project layout beyond the documented governance surfaces.
- The concrete recovery surface usually lives under `docs/<project-scope>/context/`, but repository-local governance still wins if a repo defines a stricter layout.
- Templates in `assets/` are starting points. They do not override repository-local authority by themselves.
