# Imported research skills: usage guide

Downloaded on 2026-11-14 into `D:\dev\ai-skills\skills`.
This is the source collection. Copying here does not automatically register these skills in an agent application.

## Use immediately by file path

Give your agent the SKILL.md path and the actual input files. For example:

```text
Read D:\dev\ai-skills\skills\scientific-figure-making\SKILL.md and follow its relevant references.
Use D:\path\results.csv to make a publication-ready comparison figure.
Export PDF and SVG to D:\path\figures.
```

```text
Read D:\dev\ai-skills\skills\nature-paper-xray\SKILL.md and follow it.
Explain D:\path\paper.pdf, including the key equations, design choices and evidence limits.
Write the reading notes to D:\path\notes.
```

```text
Read D:\dev\ai-skills\skills\nature-figure\SKILL.md and follow it.
Use Python to make an ablation figure from D:\path\ablation.csv.
Use a two-column paper layout and export PDF, SVG and PNG.
```

```text
Read D:\dev\ai-skills\skills\paper-framework-figure-studio-pro\SKILL.md and follow it.
Use D:\path\paper.pdf to plan a method-overview diagram.
Begin with the bootstrap and paper-foundation stage; pause at the skill's stage boundaries.
```

Replace example paths with real files. Supply target journal, language, output location and desired formats when relevant.

## If your agent has skill discovery

Copy the selected complete skill folder into your agent's configured skills directory, then start a new session and invoke its declared name, e.g.:

```text
Use $scientific-figure-making to plot my results.csv as publication-ready PDF and SVG.
Use $nature-paper-card to analyze paper.pdf and separate evidence from speculation.
Use $researchwrite to draft a proposal from my supplied research notes.
```

Keep `nature-shared` as a sibling when installing Nature skills: several workflows refer to it with relative paths. The folder `nature-proposal-writer` declares `name: researchwrite`, so its invocation differs from its folder name.

## Important usage details

- `scientific-figure-making` is a prompt/reference skill, not an executable plotting library. The agent writes plotting code using its conventions. Upstream demo projects are linked from its references and were not copied.
- `nature-figure` is broader and includes Python/R resources. Its upstream skill contains a bundled figures4papers template asset library; those skill-local resources were retained.
- The author currently targets framework studio v3.2.15f at ChatGPT web Chat/Work. It generates candidate reference images through S0-S5; fully editable SVG/PPTX is not its default deliverable. Image stages require image generation with reference-image support. For browser-only use, make a ZIP of this extracted skill folder and attach it with the paper, following the author's instructions.
- `nature-image2ppt` requires Python 3.10+ and its requirements file; `nature-downloader` requires Node.js 22+ and Python 3, with institution/browser credentials for some routes. `nature-paper2word` uses the separate md-to-word-docx package. Other dependencies vary by workflow; read the selected skill before installing packages.
- No runtime dependencies were installed, no credentials configured, and no research/model jobs started as part of this import. Files were copied and verified, but the skill workflows have not been executed.
- `nature-shared` is a support package, not a standalone task. Literature automation needs its own explicit scheduling and integration setup.

## Skill catalogue

| Folder / entry point | Purpose |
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

## Sources and verification

- https://github.com/ChenLiu-1996/figures4papers — extracted scientific-figure-making only.
- https://github.com/c-narcissus/paper-framework-figure-studio-pro — extracted current v3.2.15f skill ZIP only; excluded repository example outputs and older release ZIP.
- https://github.com/Yuan1z0825/nature-skills — extracted the 24 skills/ folders only.

Source commits and per-skill verified file counts are recorded in `skill-import-2026-11-14.json`. Original skill files retain upstream bytes; upstream licenses accompany the extracted folders. Existing research-project-bootstrap was preserved.

## Credits

See [original creators and licenses](ATTRIBUTION.md). Attribution accompanies each extracted skill folder. These skills have also been copied to the local Codex skills directory at `C:\Users\lenovo\.codex\skills`; this repository remains the source collection.
