# The Research Process: Explore, Understand, Distill

## Table of Contents
1. [The Four Stages](#the-four-stages)
2. [Stage 1: Ideation](#stage-1-ideation)
3. [Stage 2: Exploration](#stage-2-exploration)
4. [Stage 3: Understanding](#stage-3-understanding)
5. [Stage 4: Distillation](#stage-4-distillation)
6. [Transition Criteria](#transition-criteria)
7. [The Stochastic Decision Framework](#the-stochastic-decision-framework)

---

## The Four Stages

Research is not a linear process, but it follows a recognizable rhythm. Breaking it into stages helps you identify where you are, what your current goal should be, and what the common failure modes are at each point.

The stages are: **Ideation** (choose a problem) -> **Exploration** (gain surface area) -> **Understanding** (test hypotheses) -> **Distillation** (compress and communicate).

You will often loop back — distillation reveals gaps in understanding, understanding raises new questions worth exploring. This is normal and productive.

---

## Stage 1: Ideation

**North star:** Find a good problem worth spending weeks or months on.

**Key activities:**
- Read broadly in the literature to understand what's known, what's unknown, and what matters
- Talk to mentors and experienced researchers — they have calibrated intuitions about what's tractable
- Look for problems where progress would actually change what people believe or do
- Identify questions where you have a comparative advantage (skills, data, perspective)

**Failure modes:**
- Picking a problem that's too vague ("understand transformers") — narrow to something testable
- Picking a problem that's already solved — check the literature thoroughly
- Picking a problem because it's trendy rather than because you have genuine insight or interest
- Spending too long in ideation — at some point, commit and start exploring

**Practical tips:**
- Write down candidate problems and evaluate them against: tractability, importance, and your comparative advantage
- A good problem often comes from noticing something surprising or unexplained in existing work
- Lean on mentor guidance heavily at this stage — problem selection is where experienced researchers add the most value

---

## Stage 2: Exploration

**North star:** Gain information. Build surface area. Discover the right questions to ask.

This is the stage where you run many quick experiments, follow your curiosity, and try to develop an intuition for the problem space. The goal is not to prove anything — it's to learn what's interesting.

**Key activities:**
- Run exploratory experiments rapidly, without worrying about rigor
- **Keep a highlights doc** — a running log of interesting observations, surprising results, and open questions. This is one of the most important practical habits in exploration: write down every surprising result, anomaly, or unexpected connection as you encounter it. The highlights doc makes it far easier to spot patterns across experiments and bridges exploration into understanding by making connections visible that would otherwise be forgotten.
- Try multiple approaches and see what yields signal
- Read related work as you discover connections
- Talk to others about what you're finding — explaining often crystallizes insights

**Failure modes:**
- Being too perfectionist — exploration should be fast and messy
- Not casting a wide enough net — try things that might not work
- Failing to record interesting observations (you will forget them)
- Staying in exploration too long without transitioning to understanding

**When exploration is working well:**
- You're generating specific hypotheses worth testing
- Your highlights doc is growing with genuinely surprising findings
- You can articulate what's interesting about the problem to someone else

**Practical tips:**
- Use notebooks (Jupyter, R Markdown, etc.) for rapid iteration
- De-risk on the smallest possible dataset/model first to verify "signs of life"
- Do the fastest experiments first — if you need a result that takes 5 minutes and another that takes 5 hours, do the 5-minute one first
- Keep dataframes flexible rather than building rigid plotting frameworks early

---

## Stage 3: Understanding

**North star:** Convince yourself of key hypotheses. Build a rigorous mental model of what's happening.

This is where you shift from "what's interesting?" to "what's actually true?" You should now have specific hypotheses from the exploration phase, and your job is to design experiments that distinguish between them.

**Key activities:**
- Design experiments that can distinguish between competing explanations
- Actively seek evidence against your hypotheses, not just for them
- Check robustness — does the result hold across different settings, seeds, datasets?
- Build quantitative understanding, not just qualitative impressions
- Prioritize ruthlessly — not every hypothesis is worth testing thoroughly

**Failure modes:**
- **Confirmation bias** — the most common and most dangerous failure. Feeling like you're doing normal research while subtly seeking only confirming evidence
- Being insufficiently skeptical — accepting the first plausible explanation
- Over-skepticism that prevents you from committing to promising directions
- Testing hypotheses that don't actually matter for the paper's claims

**Skepticism strategies:**
- For each result, ask: "What's an alternative explanation?"
- For each method choice, ask: "What would a skeptical reviewer say?"
- Try to break your own results before anyone else does
- If a result seems too clean, that's a reason for caution, not celebration
- Test qualitative observations quantitatively — "it seems like X" should become a measured claim

**Practical tips:**
- Keep a list of hypotheses and their status (supported, refuted, untested)
- For each key claim, write down what evidence would convince a skeptical reader
- Design experiments in pairs: one that should show the effect and one that shouldn't (controls)
- When you find something confusing, resist the urge to explain it away — investigate it

---

## Stage 4: Distillation

**North star:** Compress your findings into clear, well-scoped claims supported by rigorous evidence. Communicate them to the world.

This stage is chronically underrated. Many researchers treat writing as mere packaging, but distillation is where understanding deepens and communication happens. A paper that isn't clear doesn't contribute to knowledge no matter how good the underlying research is.

**Key activities:**
- Identify the 1-3 most important claims your work supports
- Compress — ruthlessly cut everything that doesn't serve those claims
- Refine evidence — ensure each claim has strong, diverse support
- Write clearly — if you can't explain it simply, you may not understand it fully
- Get feedback early and often — the illusion of transparency is real

**Failure modes:**
- Starting too late — switch to distillation mode ~1 month before deadlines
- Trying to include everything — a paper with 10 claims is weaker than one with 3 strong ones
- Not getting external feedback — you cannot evaluate your own clarity
- Treating writing as a one-pass process — plan for multiple rounds of revision

**Practical tips:**
- Verbally describe your work to someone. What you say naturally is usually the right narrative.
- Plan a talk about the work — this forces compression
- Give your notes to an LLM and ask for a summary — does the LLM's summary match what you think is important?
- The hardest part of distillation is deciding what to leave out. Be brutal.

---

## Transition Criteria

| Transition | Signal You're Ready | Signal You're Not |
|-----------|-------------------|-------------------|
| Ideation -> Exploration | You have a specific, testable problem and initial approaches to try | You can't articulate what you'd do in the first week |
| Exploration -> Understanding | You have specific hypotheses and interesting observations worth rigorous testing | You're still running undirected experiments without clear questions |
| Understanding -> Distillation | You can state your 1-3 key claims and the evidence supporting each | You're still uncertain about what's true |
| Distillation -> Done | An informed reader would understand and be convinced by your paper | Feedback consistently reveals confusion or unconvincing arguments |

---

## The Stochastic Decision Framework

Jacob Steinhardt's framework models research as a stochastic decision process — a multi-round game where each action gives you information, and your goal is to maximize the rate at which uncertainty decreases while minimizing wasted time.

### 1. Sort actions by information rate

When facing multiple possible next steps, prioritize those that give you the most information per unit time. A quick experiment that could rule out an entire approach is more valuable than a thorough experiment that only slightly adjusts your confidence.

The naive strategy — doing tasks from easiest to hardest — is psychologically tempting but often wasteful. You complete the easy parts, then hit a fundamental obstacle in the hard part that requires scrapping everything. Instead, prioritize by failure rate per unit time: tasks that are quick and likely to fail should come first, because if they do fail, you save all the time you would have spent on everything after them.

### 2. De-risk before committing

Before investing heavily in an approach, run the cheapest possible test of its viability. Separate "de-risking mode" (determining if the problem is infeasible as quickly as possible) from "execution mode" (assuming feasibility and solving efficiently).

Practical de-risking patterns:
- **Ceilings:** Build a prototype with a "cheating" version of the hardest component (e.g., using test-set information). If the system doesn't work even with cheating, the approach is likely doomed — and you've saved the implementation effort.
- **Baselines:** Simple or off-the-shelf methods that give a quick lower bound. Complicated methods often underperform simple baselines, so check this early. Together with ceilings, baselines delineate a range of possible performance that helps interpret core results.
- **Brute force first:** If you know of an easy-to-implement brute force solution and a difficult-to-implement fast solution, start with brute force. It facilitates debugging (compare outputs of both algorithms) and avoids wasted effort if the fast solution isn't needed.
- **Simplified instances:** Test your approach on a smaller or simpler version of the problem. The intuition you gain often suggests or rules out approaches for the full problem.

### 3. Prune the search tree

Think of research approaches as an exponentially branching search tree: you could try X, X', or X''. Then X could combine with Y, Y', Y''. Even a two-step approach with 10 options per step creates 100 possibilities.

The key insight: **prune at the level of conceptual approaches, not specific implementations.** When an experiment fails, don't just conclude "I tried X and it didn't work." Ask *why* it didn't work:
- A single failed implementation represents ~0.1% of possible implementations of a high-level approach
- Understanding the failure reason lets you rule out entire branches, not just individual leaves
- If multiple approaches all fail for the same underlying reason, recognizing this early saves months of work

Practical pruning habits:
- **When something doesn't work, ask why.** Avoid trying similar things that will fail for the same reason. Or notice that the failure reason is circumventable and a modified approach will work.
- **Try to disprove your own ideas early.** Hold yourself to a high standard — "this doesn't seem like it will work" is not ruling out an idea. Seek a solid argument for why an approach is doomed.
- **Use this power to enable bold bets.** Being able to systematically rule out ideas means you can afford to try ideas with low probability of working. You'll discover quickly whether they're viable.

### 4. Beware the tooling tradeoff

Building tools (scripts, utilities, infrastructure) can speed up many future actions. But more experience often yields better-targeted tools. There is a tradeoff between building tools earlier (more benefit from speedup) vs. building tools later (better understanding of what's actually needed). Invest in tooling when you're confident it addresses a recurring bottleneck, not speculatively.

**The core insight:** Research is a process of reducing uncertainty. Every action you take should be chosen to maximize the rate at which uncertainty decreases. Time spent on actions with low information yield is the primary cost of doing research.

---

*Adapted from Neel Nanda's research process framework and Jacob Steinhardt's "Research as a Stochastic Decision Process" (2025).*
