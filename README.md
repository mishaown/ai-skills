# AI Skills

A collection of reusable AI agent skills. Each skill lives in its own directory under `skills/` and includes a `SKILL.md` entry point.

## Available skills

| Skill | Purpose |
|---|---|
| [research-project-bootstrap](skills/research-project-bootstrap/SKILL.md) | Establish research principles, documentation rules, workspace routing, and a staged research plan across disciplines. |

## Structure

```text
skills/
  research-project-bootstrap/
    SKILL.md
    agents/
      openai.yaml
```

Add future skills as sibling directories under `skills/`. Keep each skill self-contained, with only the supporting resources it needs. Add its purpose and entry point to the table above.

## Local use

Copy an individual skill directory into your agent's configured skills directory. This repository is the source collection; installed copies may live elsewhere.

Example invocation for the research skill:

```text
Use $research-project-bootstrap to establish a research project on [topic],
with evidence standards, workspace routing, and a staged plan.
```
