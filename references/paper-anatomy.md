# Paper Anatomy: Section-by-Section Guide

## Table of Contents
1. [Abstract](#abstract)
2. [Introduction](#introduction)
3. [Figures](#figures)
4. [Main Body (Background, Methods, Results)](#main-body)
5. [Discussion and Limitations](#discussion-and-limitations)
6. [Related Work](#related-work)
7. [Appendices](#appendices)

---

## Abstract

The abstract is a cold-start overview. Readers decide whether to read further based on this alone. Treat it as the most important 150-250 words you'll write.

### The 6-Sentence Formula

1. **Context** — Establish the subfield and situate the reader (one sentence)
2. **Motivation** — Convey the open question, gap, or unknown that motivates the work
3. **Contribution** — State the crucial contribution clearly and specifically
4. **(Optional) Scope** — Clarify key definitions, scope, or approach if needed
5. **Evidence** — Summarize the strongest evidence (one sentence per major claim; include a concrete metric if possible)
6. **Significance** — Why it matters: broader context, implications, or the standard of evidence achieved

### Abstract Principles

- Make every sentence count — no filler, no vague generalities
- Include at least one concrete number or result
- The abstract should be self-contained — a reader with only the abstract should understand what you did and why it matters
- Do not include citations in the abstract (most venues don't allow it, and it breaks self-containment)
- Write the abstract last, after the rest of the paper is finished, so it accurately reflects the content

### Example Structure (Template)

```
[Field/context sentence]. [Open question or motivation].
We [contribution — what you did]. [Optional: key definition or scope].
[Key result 1 with metric]. [Key result 2 with metric].
[Why this matters / broader implication].
```

---

## Introduction

The introduction is an expanded version of the abstract. Its job: give the reader enough context to understand and care about your contribution, then tell them what it is and why they should believe it.

### The 6-Paragraph Structure

**Paragraph 1: Context and Key Question**
- What's the broader area? Why does it matter?
- What's the specific question this paper addresses?
- End with a clear statement of the gap or problem

**Paragraph 2: Technical Background**
- What existing techniques, concepts, or results does the reader need to know?
- Keep this focused — only include what's necessary for understanding the contribution
- If extensive background is needed, move the detail to a Background section and keep this brief

**Paragraph 3: Key Contribution**
- State your contribution with appropriate nuance
- Be specific: "We show that X holds under conditions Y and Z" not "We study X"
- This is the most important paragraph — a reader skimming should get your key claim here

**Paragraph 3.5: Most Critical Evidence**
- Briefly summarize the strongest evidence supporting your contribution
- This gives the reader immediate confidence before they invest in reading the full paper

**Paragraph 4 (Optional): Additional Claims**
- If you have secondary contributions, state them here
- Keep them clearly subordinate to the main contribution

**Paragraph 5: Impact and Implications**
- What changes because of this work?
- Who should care, and why?
- What does this enable that wasn't possible before?

**Paragraph 6: Contributions List**
- End with a concise bulleted list of specific contributions
- Each bullet should be one sentence, concrete and verifiable
- This serves as a roadmap and makes the paper's scope immediately clear

### Introduction Principles

- Write at multiple levels of abstraction — start broad, narrow to specific
- The reader should be able to read only the introduction and understand the paper's key claims and evidence
- Don't oversell — if you claim a result is "remarkable" or "groundbreaking," it had better be
- Every sentence should earn its place — cut transitions like "In this paper, we..." and get to the point

---

## Figures

Figures are arguably the highest-leverage part of a paper. A great figure can communicate in seconds what would take paragraphs of text. A bad figure can make even simple results incomprehensible.

### Design Principles

**Start with the question: "What information should the reader take away from this figure?"**
Every design decision should serve this answer. If an element doesn't help convey the key takeaway, remove it.

### Making Effective Figures

- **Annotate key data points.** Don't make the reader hunt for the important numbers — call them out with arrows, labels, or highlights.
- **Use color intentionally.** Blues for positive values, RdBu (red-blue diverging) for positive/negative. Avoid using red and green as the sole distinction — ~8% of men have red-green color blindness.
- **Compress information.** Use color, size, and shape to encode multiple dimensions. A scatter plot with color-coded categories and sized points conveys more than three separate bar charts.
- **Include clear axis titles, legends, and units.** Every axis must be labeled. Every legend entry must be understandable.
- **Write self-contained captions.** A reader should be able to understand the figure from the figure + caption alone, without reading the surrounding text.
- **Use consistent formatting** across all figures in the paper (same fonts, color schemes, axis styles).

### Figure Types

| Type | When to Use | Tips |
|------|------------|------|
| **Line plots** | Trends over time or across a continuous variable | Annotate key inflection points |
| **Bar charts** | Comparing discrete categories | Sort meaningfully (not alphabetically unless that's informative) |
| **Scatter plots** | Relationships between two continuous variables | Add regression lines or trend indicators if relevant |
| **Heatmaps** | Dense 2D data (correlation matrices, attention patterns) | Use appropriate color scales; annotate key cells |
| **Explanatory diagrams** | Complex methods, architectures, pipelines | High effort to create, but extremely high value |
| **Composite (Figure 1)** | Paper overview, combining key results | Combine 3-4 sub-figures that together tell the paper's story |

### Figure 1 Strategy

Figure 1 is special — it's the first visual impression of your work. Invest heavily in it.

Options for Figure 1:
- A composite figure combining the most important results
- An explanatory diagram of your method/approach with a key result
- A single compelling result that immediately communicates the core finding

A great Figure 1 can be the difference between a reviewer who reads carefully and one who skims.

---

## Main Body

The main body communicates your experiments and results with enough precision for reproduction and evaluation.

### Default Structure

**Background Section**
- Define all terminology the reader needs
- Explain crucial techniques or frameworks you build on
- Keep it focused — only include what's necessary for the reader to understand your methods and results

**Methods Section**
- Explain what you did and why
- Justify non-obvious choices ("We used method X because it allows us to control for Y")
- Include enough detail for reproduction: hyperparameters, dataset details, computational resources
- If methods are complex, explain at multiple levels: first the intuition, then the precise details

**Results Section**
- For each experiment: what was done, what was found, what it means
- Use subsections for different experiment types
- Present results with appropriate statistical measures (confidence intervals, p-values, effect sizes)
- Acknowledge null results and unexpected findings — they build credibility

### Alternative: Boutique Experiments

If your claims require different types of evidence (e.g., quantitative benchmarks, qualitative case studies, and ablation experiments), consider giving each type its own section with integrated methods and results. This prevents readers from forgetting the method by the time they see the results.

### Writing Principles for the Main Body

- **Communicate at multiple layers of abstraction.** Start each section with the high-level point, then drill into details.
- **Explain the "why," not just the "what."** "We measured X" is less useful than "We measured X to test whether hypothesis Y holds under condition Z."
- **Be honest about limitations of individual experiments** within the results, not just in the discussion.
- **Use forward references** ("As we show in Section 4...") sparingly — they break reading flow.

---

## Discussion and Limitations

### Limitations

Explaining limitations is not a weakness — it's a sign of scientific integrity and rigor. Readers need to understand the boundaries of your claims to properly calibrate what they've learned.

**What to include:**
- Scope limitations (what settings, models, or datasets were not tested)
- Methodological limitations (what assumptions your approach makes)
- Known failure cases or edge cases
- What evidence would strengthen the claims (for future work)

**What to avoid:**
- Minimizing real limitations with dismissive language
- Listing only trivial limitations while ignoring substantive ones
- Framing every limitation as "future work" without acknowledging the current impact

### Broader Implications

After limitations, discuss:
- What does this work enable or suggest?
- What are the most promising next steps?
- How does this change understanding in the field?
- Are there practical applications or implications?

### Conclusions

Many papers include a separate conclusions section. In practice, if the introduction is clear, conclusions are often redundant. Consider skipping them unless the venue expects them or the paper's implications are complex enough to warrant a separate synthesis.

---

## Related Work

The related work section positions your paper within the existing literature. It signals that you understand the field and know what makes your contribution distinct.

### Placement

**Default: penultimate section** (before discussion/conclusions). This works best because the reader already understands your contribution and can appreciate the distinctions.

**Exception: second section** (after introduction). Use this placement only if the related work plays a crucial motivating role — e.g., if your paper is a direct response to or improvement of prior work.

### Writing Related Work Effectively

- **Explain why your work is different** from each cited work — don't just list what others did
- **If building on prior work, be explicit** about what you added and changed
- **Group related work thematically**, not chronologically — "Methods for X include A (2020), B (2021), and C (2023), which share property Y. Our approach differs in Z."
- **Be fair and generous** to prior work — readers notice when you strawman competitors
- **Cite thoroughly but purposefully** — every citation should serve a clear purpose (motivating, contextualizing, differentiating, or building upon)

### Common Mistakes

- Treating related work as an obligatory checklist rather than a meaningful section
- Failing to explain how cited work relates to yours
- Missing important prior work (use LLMs for quick literature sweeps)
- Being dismissive of work you're trying to distinguish from

---

## Appendices

Appendices are the home for everything valuable that doesn't belong in the main paper.

### What Belongs in Appendices

- Full experimental details and hyperparameters
- Additional experiments that support but aren't essential to the narrative
- Extended ablations and robustness checks
- Proofs and mathematical derivations
- Complete dataset descriptions
- Additional figures and visualizations
- Tacit knowledge: common pitfalls, implementation details, negative results

### Appendix Principles

- Appendices are held to a lower bar than the main paper — less polish, more completeness
- The main paper should be self-contained without the appendices — they're supplementary, not essential
- Reference specific appendix sections from the main text: "See Appendix B for full hyperparameter details"
- Think of the paper as a highlights reel and the appendices as the extended cut
- The reader's time and attention are your most precious resource — put the most important material in the main paper, everything else in appendices

---

*Adapted from Neel Nanda's "Highly Opinionated Advice on How to Write ML Papers" (2025).*
