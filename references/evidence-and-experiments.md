# Evidence Quality and Experimental Design

## Table of Contents
1. [What Good Evidence Looks Like](#what-good-evidence-looks-like)
2. [Designing Experiments That Distinguish](#designing-experiments-that-distinguish)
3. [Statistical Rigor](#statistical-rigor)
4. [Red-Teaming Your Own Work](#red-teaming-your-own-work)
5. [Avoiding Cherry-Picking](#avoiding-cherry-picking)
6. [Ablation Studies](#ablation-studies)
7. [Diverse Lines of Evidence](#diverse-lines-of-evidence)
8. [Baselines](#baselines)
9. [Reproducibility](#reproducibility)
10. [Quality Over Quantity](#quality-over-quantity)

---

## What Good Evidence Looks Like

A paper is worth little unless it convinces the reader. Experimental evidence is the primary mechanism for this. Good evidence has three properties:

1. **It distinguishes between hypotheses.** The experiment should produce different results depending on which explanation is correct.
2. **It is trustworthy.** The methodology is sound, the statistics are appropriate, and the results are reproducible.
3. **It is relevant.** The experiment actually tests the claim being made, not a proxy for it.

---

## Designing Experiments That Distinguish

The most common experimental failure: designing experiments where your hypothesis predicts "something interesting happens" but alternative explanations also predict "something interesting happens."

### Principles

- For every experiment, ask: "What would I expect to see if my hypothesis were wrong?"
- Design paired experiments: one where the effect should appear and one where it shouldn't
- Use controls that match everything except the variable of interest
- Think about what a skeptical reviewer would say — design the experiment to address that critique preemptively

### Example Pattern

Instead of:
> "We applied method X to model Y and observed interesting pattern Z"

Design:
> "We applied method X to model Y (experimental condition) and to model Y with component W ablated (control). Pattern Z appeared in the experimental condition but not the control, consistent with hypothesis H and inconsistent with alternative explanation A."

---

## Statistical Rigor

### Significance Thresholds

For exploratory research, p < 0.05 is an insufficient standard. The replication crisis in psychology and other fields has shown that p < 0.05 has a poor track record for novel claims.

**Recommended thresholds:**
- **Exploratory claims:** p < 0.001 or stronger
- **Confirmatory claims** (pre-registered hypotheses): p < 0.01
- **Extraordinary claims:** require extraordinary evidence — multiple independent tests, multiple datasets

### Beyond P-Values

- **Report effect sizes**, not just significance. A statistically significant but tiny effect may not be meaningful.
- **Report confidence intervals** where possible — they convey more information than point estimates.
- **Consider noise and sample size.** Are your results stable across different random seeds, train/test splits, or data subsets?
- **Be cautious with multiple comparisons.** If you test 20 hypotheses, expect one "significant" result by chance at p < 0.05. Apply appropriate corrections or be transparent about the number of tests run.

---

## Red-Teaming Your Own Work

Assume you made a mistake somewhere in your analysis. Your job is to find it before the reviewers do.

### Red-Teaming Checklist

- [ ] **Alternative explanations:** For each result, list at least two alternative explanations and check whether the data can distinguish them
- [ ] **Implementation bugs:** Re-check code for off-by-one errors, data leakage, incorrect metric calculations, and wrong variable references
- [ ] **Data issues:** Check for duplicates, missing values, label errors, or distribution shifts between train and test
- [ ] **Confounds:** Is there a variable you're not controlling for that could explain the result?
- [ ] **Selection effects:** Did you try many approaches and only report the one that worked? If so, be transparent about it.
- [ ] **Reviewer perspective:** Ask a colleague to try to poke holes in your argument. If they can, strengthen it before submission.

### The Strongest Test

Ask yourself: "If I were a hostile reviewer, what would be the most devastating critique of this paper?" Then address it — either by running an additional experiment, or by acknowledging the limitation explicitly.

---

## Avoiding Cherry-Picking

Cherry-picking — selectively reporting results that support your narrative — is one of the most insidious threats to scientific integrity, often happening unconsciously.

### Tracking Pre-Hoc vs. Post-Hoc Analysis

Maintain a clear distinction between:
- **Pre-hoc analysis:** Experiments planned before seeing results (stronger evidence)
- **Post-hoc analysis:** Patterns noticed after exploring data (useful but requires validation)

Both are valuable, but conflating them undermines trust. Be transparent in the paper about which analyses were pre-planned and which were exploratory.

### Practical Safeguards

- Keep a log of all experiments run, not just the ones that worked
- If you discover an interesting pattern in data, validate it on held-out data before making it a claim
- Report null results and negative findings — they prevent others from wasting time on dead ends
- If a figure only shows the 3 best results out of 10, mention the other 7

---

## Ablation Studies

For any complex method with multiple components, ablation studies show which components actually matter.

### When to Ablate

- Whenever your method has distinct components (e.g., a loss function with three terms, a pipeline with multiple stages)
- When you claim that a specific design choice is important
- When you introduce a new technique on top of existing methods

### How to Ablate

- Remove or disable one component at a time and measure the impact
- If possible, also test combinations to identify interactions
- Report all ablation results, including cases where removing a component didn't matter (this is informative!)
- Ablations should use the same evaluation protocol as the main results

### What Ablations Tell You

- Which components are necessary vs. nice-to-have
- Whether the improvement comes from where you think it comes from
- Whether the method can be simplified without significant loss

---

## Diverse Lines of Evidence

A single experiment, no matter how compelling, can always be questioned. Multiple independent lines of evidence that converge on the same conclusion are far more robust.

### Why Diversity Matters

- Each type of evidence has different weaknesses — combining them compensates
- If three independent methods all point to the same conclusion, the probability of all three being wrong is much lower than any one being wrong
- Diverse evidence makes the paper more convincing to reviewers with different methodological preferences

### Types of Evidence to Combine

- **Quantitative benchmarks** — systematic performance measurements
- **Qualitative case studies** — detailed examination of individual examples
- **Ablation experiments** — component-level analysis
- **Cross-dataset validation** — results hold across different data sources
- **Cross-model validation** — results hold across different model architectures or sizes
- **Theoretical analysis** — mathematical arguments for why the method should work
- **Comparison with baselines** — your approach outperforms alternatives

---

## Baselines

Strong baselines are essential for credible empirical claims. Comparing against weak baselines inflates the apparent contribution of your method.

### Principles

- Compare against the strongest reasonable baseline, not a strawman
- Include the current state-of-the-art if claiming to improve upon it
- Use the same evaluation protocol for baselines and your method (same data splits, same metrics, same compute budget)
- If a simple baseline performs surprisingly well, report it — this is valuable information
- Be aware of the bias: you have strong incentive to make your method look good and weak incentive to optimize the baseline. Consciously correct for this.

### Common Baseline Mistakes

- Using an outdated version of a competing method
- Using different hyperparameter tuning for your method vs. the baseline
- Using different training data or evaluation splits
- Comparing against a method designed for a different setting

---

## Reproducibility

A paper's contribution to knowledge is diminished if others can't reproduce the results.

### Reproducibility Checklist

- [ ] **Code available** — share implementation, preferably with a README explaining how to run experiments
- [ ] **Data accessible** — provide the dataset or clear instructions for obtaining it
- [ ] **Hyperparameters documented** — list all hyperparameters, including ones you didn't tune
- [ ] **Random seeds reported** — specify seeds used; ideally report variance across multiple seeds
- [ ] **Compute requirements stated** — what hardware and how long does it take?
- [ ] **Environment specified** — list dependencies and versions

### Going Beyond the Minimum

The best reproducibility practices include:
- Runnable notebooks that reproduce key figures
- Docker containers or environment files for exact reproduction
- Clear documentation of any preprocessing steps or data cleaning

---

## Quality Over Quantity

One compelling, well-controlled experiment is worth more than five mediocre ones.

### Signs of Quality Evidence

- The experiment clearly tests a specific hypothesis
- Controls are appropriate and comprehensive
- Results are statistically robust with reported uncertainty
- The methodology is transparent and reproducible
- Alternative explanations have been considered and addressed

### Signs of Quantity-Over-Quality

- Many experiments with unclear purpose or weak connections to claims
- Inconsistent methodology across experiments
- Small effect sizes without discussion of practical significance
- Missing controls or inadequate statistical analysis
- Results that all confirm the hypothesis (no negative or null findings reported)

Reviewers and readers can tell the difference. Invest time in making your key experiments bulletproof rather than padding the paper with additional weak experiments.

---

*Adapted from Neel Nanda's guidance on evidence and experimental rigor in ML papers (2025).*
