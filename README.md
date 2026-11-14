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

## Imported research skills (2026-11-14)

Added 26 extracted skill folders from the three requested repositories. Original creators retain credit; see [attribution and license boundaries](ATTRIBUTION.md). See [usage guide and full catalogue](USAGE.md), and [source commits / verification record](skill-import-2026-11-14.json).

| Skill | Purpose |
|---|---|
| [scientific-figure-making](skills/scientific-figure-making/SKILL.md) | Publication-style Matplotlib plots: bars, curves, heatmaps, multi-panel figures. |
| [paper-framework-figure-studio-pro](skills/paper-framework-figure-studio-pro/SKILL.md) | Paper-grounded architecture and method diagrams; staged candidate-image workflow (v3.2.15f). |
| [nature-academic-search](skills/nature-academic-search/SKILL.md) | Literature search, citation management and citation-impact audits. |
| [nature-citation](skills/nature-citation/SKILL.md) | Find Nature/CNS-family references supporting manuscript claims. |
| [nature-data](skills/nature-data/SKILL.md) | Data/code availability statements, sharing plans and FAIR metadata. |
| [nature-downloader](skills/nature-downloader/SKILL.md) | Academic full-text and supplementary-file retrieval through authorized access. |
| [nature-experiment-log](skills/nature-experiment-log/SKILL.md) | Turn experiment notes, images and transcripts into structured Markdown logs. |
| [nature-figure](skills/nature-figure/SKILL.md) | Publication figures in Python or R, including multi-panel layout and export checks. |
| [nature-image2ppt](skills/nature-image2ppt/SKILL.md) | Reconstruct slide screenshots and image-based slides into editable PPTX objects. |
| [nature-literature-pipeline](skills/nature-literature-pipeline/SKILL.md) | Literature discovery, scoring, reading and archival pipeline. |
| [nature-paper-card](skills/nature-paper-card/SKILL.md) | Structured paper-reading cards covering methods, evidence and limitations. |
| [nature-paper-to-patent](skills/nature-paper-to-patent/SKILL.md) | Chinese invention-patent drafts and technical disclosures from research materials. |
| [nature-paper-trans](skills/nature-paper-trans/SKILL.md) | English paper PDF to Simplified Chinese image-based PDF. |
| [nature-paper-xray](skills/nature-paper-xray/SKILL.md) | Deep explanation of a paper, its design choices, equations and evidence. |
| [nature-paper2ppt](skills/nature-paper2ppt/SKILL.md) | Chinese academic presentations from papers or research notes. |
| [nature-paper2word](skills/nature-paper2word/SKILL.md) | Academic Markdown to formatted Word documents. |
| [nature-polishing](skills/nature-polishing/SKILL.md) | Academic language polishing and translation. |
| [nature-proposal-writer](skills/nature-proposal-writer/SKILL.md) | Research proposals, opening reports and research plans; skill name: researchwrite. |
| [nature-reader](skills/nature-reader/SKILL.md) | Figure-aware bilingual Chinese-English Markdown paper reader. |
| [nature-ref-verifier](skills/nature-ref-verifier/SKILL.md) | Cross-check reference metadata and report discrepancies. |
| [nature-response](skills/nature-response/SKILL.md) | Point-by-point reviewer responses and revision packages. |
| [nature-reviewer](skills/nature-reviewer/SKILL.md) | Simulated manuscript peer review. |
| [nature-shared](skills/nature-shared/SKILL.md) | Shared reference dependency; retain beside the other Nature skills. |
| [nature-social-science](skills/nature-social-science/SKILL.md) | Social-science research questions, literature framing and argument development. |
| [nature-statistics](skills/nature-statistics/SKILL.md) | Statistical methods, reporting and evidence audits. |
| [nature-writing](skills/nature-writing/SKILL.md) | Draft or revise manuscript sections from supplied research evidence. |
