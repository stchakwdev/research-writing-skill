# Paper Writing Guide: Narrative, Claims, and Process

## Table of Contents
1. [The Essence of a Paper](#the-essence-of-a-paper)
2. [Crafting a Narrative](#crafting-a-narrative)
3. [Types of Claims](#types-of-claims)
4. [When to Start Writing](#when-to-start-writing)
5. [Communicating Novelty](#communicating-novelty)
6. [The Compress-Then-Expand Process](#the-compress-then-expand-process)
7. [The Illusion of Transparency](#the-illusion-of-transparency)
8. [Getting and Using Feedback](#getting-and-using-feedback)
9. [Tacit Knowledge](#tacit-knowledge)

---

## The Essence of a Paper

A paper presents a **narrative** with **1-3 specific, concrete claims**, supported by **rigorous evidence**, that builds to a **useful takeaway** for the reader.

Every paper must do three things:
1. **Communicate the key idea** — what did you find, and why should anyone care?
2. **Communicate precisely** — what exactly did you do, in enough detail to reproduce?
3. **Provide sufficient evidence** — why should a skeptical reader believe you?

If you can't clearly state your 1-3 claims in one sentence each, you're not ready to write.

---

## Crafting a Narrative

Converting a messy research project into a coherent narrative is a subtle and difficult skill. It is not about making things up — it's about finding the most honest and compelling thread through your results.

### Questions to Guide Narrative Discovery

- Which results would you be most excited to show a colleague?
- What seems particularly important, and why?
- Why should anyone care about this work?
- What was hard about this that others haven't achieved?
- If the reader remembers only one thing from your paper, what should it be?

### Compression is Essential

Readers will take away at most a few sentences from your paper. Choose those sentences deliberately:

- Compress your findings to a handful of claims
- Deprioritize results that don't serve the main narrative (move them to appendices)
- Each claim should be specific enough to be falsifiable
- The overall narrative should feel cohesive — not a list of unrelated findings

### The Narrative is Not the Research

The order of presentation in the paper does not need to match the order of discovery. Rearrange for clarity:
- Present the motivation before the method (even if you found the method first)
- Present the simplest case before the general case
- Present the positive result before the edge cases and limitations

---

## Types of Claims

Be precise about what kind of claim you're making:

| Claim Type | Example | Evidence Needed |
|-----------|---------|----------------|
| **Existence-proof** | "Feature X can be found in model Y" | One clear demonstration with controls |
| **Systematic** | "Feature X is consistently represented across models" | Multiple models, statistical tests |
| **Hedged** | "Feature X appears to be linearly represented in most cases" | Evidence plus explicit caveats about scope |
| **Narrow** | "Under conditions A and B, method C outperforms D on metric E" | Specific, well-controlled experiment |
| **Guarantee** | "Method C always outperforms D when conditions A-C hold" | Theoretical proof or exhaustive empirical verification |

Stronger claims require stronger evidence. If your evidence supports a narrow claim, don't write a systematic one.

---

## When to Start Writing

Start writing when you can check these boxes:

- [ ] You can list specific things you've learned from the research
- [ ] You can show this list to someone and get a reaction of "that's interesting"
- [ ] You can defend your key claims when challenged
- [ ] You can articulate why someone else should care
- [ ] You've focused on what was hard or non-trivial
- [ ] Your evidence is actually correct (verified, not assumed)

**Do not wait until all experiments are done.** Writing early reveals gaps in your understanding and argument. Start the distillation process ~1 month before any deadline.

---

## Communicating Novelty

Novelty means your work expands what is known. This includes:
- New methods or findings
- Rigorous replications of prior work (especially with different methodology)
- Negative results that update beliefs
- New ways of understanding existing phenomena

### How to Communicate Novelty

- Clearly explain what is and isn't novel in the introduction and related work
- Context within existing literature is crucial — readers need to understand where your work fits
- Use LLMs for quick literature reviews to check whether your approach has been tried before
- If your work builds directly on prior work, be explicit about what you added

### Publishing Negative Results

Negative results are valuable contributions to science when they come with insight:

- A negative result that simply says "I tried X and it didn't work" is rarely useful — a single failed implementation represents a tiny fraction of possible approaches to a problem.
- A negative result that explains *why* something didn't work, identifies the fundamental obstacle, and rules out an entire class of approaches is genuinely valuable. It saves others from wasting time on the same dead end.
- Frame negative results constructively: what was learned, what constraints they reveal, what alternative directions they suggest.
- While acknowledging negative results can be emotionally difficult, many research communities respond positively to honest reporting of them — it signals integrity and contributes to calibrated community knowledge.

### Common Novelty Pitfalls

- Emphasis on novelty can incentivize ambitious-but-shaky work over simple-and-rigorous work. Resist this.
- Legitimate methodological criticism can appear derivative. Be clear about what the criticism contributes.
- If your replication challenges a high-profile result, frame it as a constructive contribution to knowledge, not an attack.

---

## The Compress-Then-Expand Process

This is the core writing workflow. Each step should be completed before moving to the next.

### Step 1: Compress

Identify the essential core of your paper:
- State your 1-3 concrete claims (one sentence each)
- For each claim, identify the 1-3 key experiments that support it
- Evaluate: do these experiments actually support these claims? If not, iterate.
- Document known limitations and common misconceptions

**Techniques for compression:**
- Verbally describe your work to someone — what you say naturally is usually the right level
- Plan a 10-minute talk about the work
- Give your notes to an LLM and ask for a summary. Does its summary match what you think is important?

### Step 2: Bullet-Point Narrative

Write the introduction as a bullet-point outline:
- What's the context?
- What's the open question or gap?
- What's your contribution?
- Why should anyone care?
- What's the key evidence?

This should fit on one page. If it doesn't, compress more.

### Step 3: Bullet-Point Full Outline

Expand to the full paper structure:
- For each section (background, methods, results, discussion), write bullet points of what it must communicate
- Think about what a skeptical reader needs to be convinced
- Identify which figures you need and what each should show

### Step 4: Results and Figures

Before writing prose:
- Collect all key experimental results
- Make first-draft figures for each major result
- Verify that the results actually support your claims
- This step often reveals holes in the argument — go back and run more experiments if needed

### Step 5: First Draft

Flesh the outline into prose:
- Write quickly; don't polish as you go
- If stuck on a paragraph, use an LLM to generate a draft you can edit
- Focus on communicating clearly, not on sounding impressive
- Include all technical detail needed for reproducibility

### Step 6: Edit

Editing is where good papers become great:
- Read the paper as if you know nothing about the work
- Get feedback from someone unfamiliar with the project
- Polish figures — they are often the difference between clear and incomprehensible
- Cut anything that doesn't serve the narrative
- Check that the abstract and introduction accurately reflect the final paper
- Iterate multiple times. Plan for at least 3-4 editing passes.

---

## The Illusion of Transparency

The single most common writing failure: assuming the reader has context they don't have.

You've spent weeks or months immersed in this problem. Everything seems obvious to you. But the reader is encountering your work cold. What seems like a clear explanation to you may be incomprehensible to them.

### How to Combat It

- Have someone outside the project read your draft and tell you where they get confused
- When you write "clearly, X" or "obviously, Y" — check whether it's actually clear or obvious to a newcomer
- Explain motivations, not just methods. "We did X" is less useful than "We did X because we needed to distinguish between hypotheses A and B"
- Repeat key definitions when they reappear after a gap. Don't assume the reader remembers terminology from 3 pages ago.
- Use multiple layers of abstraction: first explain the high-level intuition, then the precise details

---

## Getting and Using Feedback

Feedback is the highest-leverage activity in the writing process.

### How to Get Good Feedback

- Ask for feedback early (on outlines, not just finished drafts)
- Give readers specific questions: "Is the argument in Section 3 convincing?" is better than "What do you think?"
- Seek feedback from different audiences: domain experts (for technical correctness), non-experts (for clarity), and potential reviewers (for presentation)
- Don't defend your choices when receiving feedback — just listen and take notes. Evaluate later.

### How to Use Feedback

- If multiple readers are confused by the same thing, the writing is the problem (not the readers)
- Prioritize feedback about confusion and unconvincing arguments over stylistic preferences
- Feedback about what's missing is often more valuable than feedback about what's wrong

---

## Tacit Knowledge

The standard paper format incentivizes rigor and objectivity. But much of the value in research comes as tacit knowledge — things that are true and useful but don't fit neatly into a methods-results structure:

- Steps that were difficult and how to overcome them
- Ways experiments went wrong and the fixes you found
- Fuzzy intuitions from exploring the domain
- Misunderstandings that took time to resolve
- Common misconceptions in the area
- Hyperparameter and replication advice
- Promising future work directions

**Don't let this knowledge disappear.** Put it in:
- Appendices (held to a lower bar than the main paper)
- Accompanying blog posts
- Extended technical reports
- README files alongside code repositories

The person most likely to benefit from your tacit knowledge is someone trying to build on your work. Make their life easier.

---

*Adapted from Neel Nanda's "Highly Opinionated Advice on How to Write ML Papers" (2025).*
