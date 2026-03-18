# Research Mindsets: Truth-Seeking, Prioritization, Speed, and Taste

## Table of Contents
1. [Truth-Seeking](#truth-seeking)
2. [Prioritization](#prioritization)
3. [Moving Fast](#moving-fast)
4. [Acting Under Uncertainty](#acting-under-uncertainty)
5. [Developing Research Taste](#developing-research-taste)

---

## Truth-Seeking

The goal of research is to uncover actual truth, not to confirm existing beliefs. This sounds obvious, but confirmation bias is subtle and pervasive — it feels like normal research when it's happening.

### Principles

- **Active skepticism is required at every stage.** Passive objectivity is not enough. You must deliberately seek disconfirming evidence.
- **Ask "What would change my mind?"** — then test it. If nothing could change your mind, you're not doing science.
- **Distinguish between hypotheses.** Design experiments where different explanations predict different outcomes, not experiments where your hypothesis predicts "something interesting."
- **Be suspicious of clean results.** Real data is messy. If everything confirms your story perfectly, check for bugs or selection effects.
- **Seek alternative explanations.** For every positive result, spend time actively generating alternative explanations and testing them.

### Skepticism by Research Stage

Different stages require different flavors of skepticism. Applying understanding-stage rigor during exploration kills creativity; applying exploration-stage looseness during distillation produces unreliable papers.

| Stage | Focus | Practical Actions |
|-------|-------|-------------------|
| **Exploration** | Am I being creative enough in generating hypotheses? Am I getting attached to one explanation too early? | Resist moving to understanding the moment you have a plausible hypothesis. Ask: "Are there unexplained anomalies? What other hypotheses could explain these results?" Most of your probability mass should be on "something I haven't thought of yet." Use mentors and LLMs to generate alternative hypotheses cheaply. It's fine to investigate case studies and qualitative data here — just move fast and reflexively try to falsify beliefs so you don't get stuck on false premises. |
| **Understanding** | What do my experiments *actually* show? What are the alternative explanations? | Use Bayesian thinking: "Was this observation more likely under hypothesis A or B?" — not just "Is it consistent with my favorite hypothesis?" Be quantitative. If you must do qualitative case studies, use randomly sampled examples (not cherry-picked ones) to avoid implicit selection bias. The one exception: existence proofs ("there exists at least one example of X"). |
| **Distillation** | Am I choosing a narrative that looks good, or the one that best communicates the truth? | Resist exaggerating results or stating overconfident narratives to seem more publishable. Publish negative results when they carry insight. Acknowledge and discuss key limitations — experienced researchers notice when you don't, and it damages credibility far more than the limitation itself. |

### Calibration

Over-skepticism is also a failure mode. If you refuse to commit to any hypothesis, you'll never make progress. The goal is calibrated belief — updating appropriately on evidence without either dismissing or overweighting it. Exploration-phase results deserve less scrutiny than results you're putting in a paper, and that's fine.

A useful reframe: being over-skeptical during exploration prevents you from pursuing the implications of promising (but unproven) hypotheses, which is precisely how you design the experiments that would confirm or refute them.

---

## Prioritization

Time is the scarcest resource in research. The difference between a failed project and a great one often comes down to prioritization — working on the right things in the right order.

### The Three-Tier Goal System

Write down your goals at three levels of abstraction and review them regularly:

1. **Goal** — The overall research objective (e.g., "Understand how feature X is represented in model Y")
2. **Sub-goal** — The current phase objective (e.g., "Determine whether feature X is linearly represented")
3. **Objective** — The current concrete task (e.g., "Run a probing experiment on layer 5 with dataset Z")

At each level, check: "Does this objective actually serve the sub-goal? Does this sub-goal serve the goal?"

### Prioritization Practices

- **Write actual plans with time estimates.** Even rough estimates reveal when you're underestimating or overcommitting.
- **Keep planning and execution separate.** Don't decide what to work on next while in the middle of a task — you'll default to the easiest next step, not the most important one.
- **Do weekly reviews.** Ask:
  - What did I learn this week?
  - What's the most important thing I could do next week?
  - Am I still working on the right problem?
  - Is anything blocked that I should unblock?
- **Be ruthless about dropping directions.** The sunk cost of time already spent is not a reason to continue. If a direction is no longer promising, stop.
- **Regularly stop and ask: "Do I endorse what I'm doing right now?"** If not, stop and reconsider.

### The Exploration-Exploitation Tradeoff

Different people need different advice:
- **If you tend to be too exploratory** (jumping between ideas): Force yourself to commit and go deep. Set a minimum investment before switching.
- **If you tend to be too exploitative** (grinding on one approach): Force yourself to step back and consider alternatives. Set a maximum investment before reviewing.

---

## Moving Fast

Productivity varies enormously between researchers, and speed is a learnable skill. Speed matters not because fast work is inherently better, but because **tight feedback loops are the engine of research progress**.

### The Feedback Loop

The most important metric for research velocity is: **How long from having an experiment idea to seeing its results?**

This matters because:
- Each experiment result informs what to try next
- You can't meaningfully parallelize this — you need result N to design experiment N+1
- Even small reductions in loop time compound dramatically over weeks and months

### Practical Speed Techniques

- **Use notebooks** (Jupyter, R Markdown, Quarto) for rapid iteration on analysis
- **Keep data in flexible formats** (dataframes) rather than building rigid pipelines early
- **De-risk on the smallest scale first.** Run experiments on small models/datasets to check for "signs of life" before scaling up.
- **Do fast experiments before slow ones.** If you have a 5-minute check and a 5-hour run that both address the same question, do the 5-minute check first.
- **Build good tooling.** Time spent making your workflow faster pays dividends across every future experiment.
- **Audit your time systematically.** Use a time-tracking tool (e.g., Toggl) to log how you spend your days for a week, then review. Ask: "How could I have done this faster? Was this a good use of my time?" The hard part is usually noticing inefficiencies, not fixing them — e.g., making a utility function for a common tedious task, or discovering that an LLM could automate a repetitive analysis step. Approach this with optimism about future improvement, not guilt about past inefficiency.
- **Automate with LLMs.** Many tedious research tasks — data cleaning, boilerplate code, literature scanning, formatting — can be partially automated. The time saved compounds across every future experiment.
- **Fail fast.** One of the largest time sinks possible is investing weeks to months into a doomed research direction. Ask: "If this direction is doomed, how could I discover this as fast as humanly possible?" Design quick, dirty experiments that attack the most likely failure points. Multiple fast probes from different angles are often better than one careful experiment.

### Speed vs. Rigor

Moving fast does not mean being sloppy. The distinction:
- **Fast and good:** Quick exploratory experiments with appropriate caveats. Knowing when rough results are informative.
- **Fast and bad:** Skipping controls, not checking for bugs, drawing conclusions from noisy data.

Speed is about eliminating unnecessary delays, not about cutting corners on quality.

### Make Time to Think

Speed without reflection is busy-work. Schedule unstructured thinking time — walks, whiteboard sessions, conversations with colleagues. Many breakthroughs come from stepping back, not from running one more experiment.

---

## Acting Under Uncertainty

A defining feature of research is making decisions with incomplete information. There is no "right" answer in advance — you must act despite uncertainty.

### Principles

- **Accept that you won't know the right answer.** No amount of planning eliminates uncertainty. At some point, you must commit and learn from the outcome.
- **When starting out, optimize for learning, not results.** The value of early research is dominated by what you learn, not what you produce. An experiment that "fails" but teaches you something is a success.
- **Make reversible decisions quickly, irreversible decisions carefully.** Most research decisions (which experiment to run next) are reversible. Make them fast. A few (which problem to work on, which venue to submit to) are harder to reverse. Spend more time on those.
- **Document your reasoning.** When you make a decision under uncertainty, write down why. This makes it easier to evaluate the decision later and learn from it, regardless of the outcome.

---

## Developing Research Taste

Research taste is the set of intuitions and judgment that guide decisions throughout the research process — from problem selection to experiment design to narrative crafting.

### What Research Taste Actually Is

It's not mystical or innate. It's a collection of:
- **Gut feelings** about what's likely to work, refined by experience
- **Conceptual frameworks** for evaluating ideas and approaches
- **A strategic picture** of what matters in the field
- **Conviction** in your own judgment, calibrated by past successes and failures

### How Taste Develops

Think of it like training a neural network: it starts out poor, improves with diverse high-quality training data, and gets better at generalization over time. The main challenge is that the feedback loops are long — it can take months to learn whether a research direction was good.

### How to Accelerate Taste Development

1. **Get more data points.** Read papers critically — what made the good ones work? What was the key insight? Study failed projects — what went wrong?
2. **Use the mentor prediction pattern.** Before meetings with mentors, write down your predictions: What will they suggest? What will they think of your approach? After the meeting, compare predictions to reality. Where were you wrong, and why? This is one of the highest-leverage ways to learn taste — you're getting supervised training data on research judgment from someone more experienced.
3. **Be sample-efficient.** Analyze each data point deeply. When a project succeeds or fails, do a post-mortem. What would you do differently? What general lessons can you extract?
4. **Track predictions and conviction.** Write down why you think an idea is good before pursuing it. After the project concludes, review what happened. This builds calibrated conviction — the ability to be confident enough to maintain momentum while remaining willing to update based on evidence. It's fine to be uncalibrated at first; gathering data through action (even overly optimistic action) is how you improve.
5. **Extract general themes.** Don't just learn "this specific experiment failed" — learn "experiments of this type tend to fail because..."
6. **Expose yourself to diverse work.** Read outside your subfield. Attend talks in adjacent areas. The best intuitions often come from unexpected connections.

### Where Taste Matters Most

- **Problem selection:** Is this problem worth months of my time?
- **Noticing anomalies:** Is this result genuinely surprising, or expected noise?
- **Experiment design:** What's the right experiment to distinguish these hypotheses?
- **Narrative crafting:** What's the compelling story in these results?
- **Knowing when to stop:** Is this direction promising enough to continue?

---

*Adapted from Neel Nanda's research mindsets and research taste essays (2025).*
