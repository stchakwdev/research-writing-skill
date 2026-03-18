# research-writing

A Claude Code skill for research methodology and academic paper writing.

## What it does

Provides structured guidance for the full research-to-paper lifecycle:

- **Research process** -- 4-stage framework (Ideation, Exploration, Understanding, Distillation) with transition criteria and decision heuristics
- **Research mindsets** -- Truth-seeking, prioritization, speed techniques, and developing research taste
- **Paper writing** -- Compress-then-expand process, narrative crafting, claim types, novelty communication
- **Paper anatomy** -- Section-by-section templates for abstracts, introductions, main body, figures, discussion, and related work
- **Evidence quality** -- Experimental design, statistical rigor, red-teaming, ablations, baselines, and reproducibility

## When it triggers

The skill activates when you:
- Ask to write, structure, or review a research paper
- Work on `.tex`, `.Rmd`, or `.qmd` files
- Mention abstracts, introductions, methods sections, or related work
- Discuss experiment design, p-values, baselines, or evidence quality
- Plan or prioritize research directions

## Installation

Copy the skill directory to your Claude Code skills folder:

```bash
cp -r research-writing-skill ~/.claude/skills/research-writing
```

Or clone and symlink:

```bash
git clone https://github.com/<your-username>/research-writing-skill.git
ln -s "$(pwd)/research-writing-skill" ~/.claude/skills/research-writing
```

## Structure

```
research-writing-skill/
├── SKILL.md                              # Core quick-reference (always loaded)
└── references/
    ├── research-process.md               # 4-stage model, Steinhardt's framework
    ├── research-mindsets.md              # Truth-seeking, speed, taste development
    ├── paper-writing-guide.md            # Narrative, claims, writing process
    ├── paper-anatomy.md                  # Section templates and formatting
    └── evidence-and-experiments.md       # Rigor, baselines, red-teaming
```

`SKILL.md` is loaded whenever the skill triggers. Reference files are consulted on demand for deeper guidance.

## Attribution

Adapted from [Neel Nanda's](https://www.neelnanda.io/) research process sequence and ML paper writing guides, and [Jacob Steinhardt's](https://jsteinhardt.stat.berkeley.edu/) "Research as a Stochastic Decision Process" (2025).

## License

Apache License 2.0. See [LICENSE](LICENSE).
