---
name: academic-intro-writing
description: Draft, revise, diagnose, or outline academic research paper Introduction sections using an evidence-driven background-gap-challenge-solution-contribution logic. Use when the user asks to write, polish, restructure, analyze, or create a reusable template for an Introduction, especially for CS/data mining/AI papers with baselines, challenges, figures, observations, contributions, or "intro writing skill" requests.
---

# Academic Intro Writing

## Purpose

Use this skill to build a persuasive Introduction that makes the paper feel necessary. The core chain is:

`background -> existing work -> gap -> paper goal -> concrete challenges -> solution -> contributions`

The goal is not to fill a seven-paragraph template mechanically. Make every paragraph act as a proof step that guides the reviewer from "this area matters" to "this method is necessary and well supported."

## Required Inputs

Before drafting, gather or infer:

- Research topic and target task.
- Why the task matters and 2-4 representative applications.
- Main existing-method categories and their representative papers.
- The paper's key idea or proposed method.
- Two or three concrete challenges, preferably backed by figures, cases, complexity analysis, or preliminary results.
- Main components of the proposed method and how each addresses each challenge.
- Contribution bullets, including experimental claims only when numbers/settings are available.

If critical information is missing, draft with explicit placeholders such as `[representative methods]`, `[Fig. 1]`, or `[XX% improvement]` instead of inventing claims.

## Seven-Part Structure

### 1. Landscape

Write 3-4 sentences:

1. Define the field/task in one sentence.
2. Explain why it matters through high-impact applications.
3. Give one concrete example if it helps readers visualize the task.
4. End by naming the research objective that has attracted attention.

Useful pattern:

```text
X, which aims to ..., is a fundamental/important task behind many high-impact applications.
For instance, ...
To support these applications, high-quality/effective/scalable X has attracted increasing attention.
```

Keep this paragraph broad but not vague. Do not discuss your method yet.

### 2. Existing Work And Gap

Write 5-7 sentences with critical classification rather than literature listing:

1. Classify prior work into 2-3 research lines.
2. For each line, state the core strategy and representative methods.
3. Acknowledge progress, then identify the inherent limitation.
4. End with a `Therefore` sentence that names the unresolved gap and why it matters.

Useful pattern:

```text
Existing studies can be broadly classified into two research lines: A and B.
The former focuses on ...
Representative methods ... attempt to ...
However, ...
The latter aims to ...
However, ...
Therefore, although existing methods make progress in ..., they still fail to ..., thereby restricting ...
```

The gap must be structural, not cosmetic. Good gaps include poor scalability, weak generalization, inability to handle a realistic setting, unstable output, excessive memory, parameter sensitivity, or reliance on a single feature.

### 3. Bridge: Paper Goal And Challenge Lead-In

Write 3-4 sentences that transition from gap to your paper:

1. State the paper's goal.
2. Introduce the key technique, principle, or modeling choice.
3. Explain why this idea is promising.
4. State that applying it to this setting introduces major challenges.

Useful pattern:

```text
In this paper, we aim to investigate ...
To achieve this, we explore ...
Despite its potential, ... remains underexplored in ...
Applying ... to ... introduces two major challenges.
```

This paragraph is the hinge of the Introduction. It should make the challenge paragraphs feel inevitable.

### 4-5. Challenges Or Observations

Use one paragraph per challenge. Start each with a clear title:

```text
Challenge I: How to ...?
```

or

```text
Observation I: Lacking/limited/inefficient ...
```

Each challenge paragraph should contain:

1. A precise challenge name.
2. Why the challenge arises.
3. Why existing methods cannot solve it.
4. Evidence: figure, toy case, complexity, memory/runtime number, error rate, or qualitative failure.
5. A closing sentence explaining what must be designed.

Useful pattern:

```text
Challenge I: How to efficiently ...?
To ..., existing methods usually ...
However, this incurs ...
As shown in Fig. 1, ...
This indicates that ...
Therefore, it is essential to design ...
```

Challenge evidence is often the difference between a weak intro and a strong one. Prefer:

- `As shown in Fig. 1(a), ...`
- `This incurs O(...) time/memory complexity.`
- `It consumes ... GB and takes ... hours.`
- `Performance drops by ... when ...`
- `The redundancy ratio reaches ...`

Make the relationship between challenges clear. They can be parallel (`In addition`) or progressive (`Along with Challenge I`). Do not let them feel like unrelated complaints.

### 6. Solution Overview

Write 4-6 sentences. Mirror the challenge order exactly:

1. State the proposed method.
2. Explain the key idea.
3. Say how component A addresses Challenge I.
4. Say how component B addresses Challenge II.
5. Optionally include complexity, theory, figure reference, or code release.

Useful pattern:

```text
To address the above challenges, we propose ..., called ...
The key idea is to ...
To tackle Challenge I, we ...
To address Challenge II, we ...
As a result, ... reduces ... from O(...) to O(...), while preserving/improving ...
```

This paragraph should feel like a detailed abstract, but it must be tied directly to the challenges rather than listing modules randomly.

### 7. Contributions

Use 3-5 bullet points. Each bullet should start with a strong verb and align with the earlier gap/challenge/solution chain.

Contribution types:

- Method or framework: `We propose ...`
- Technical component: `We design ...`
- Theory or analysis: `We prove/show ...`
- Benchmark or dataset: `We develop ...`
- Experiments: `Extensive experiments demonstrate ...`

Useful pattern:

```text
- We propose ..., which ...
- We design ..., enabling ...
- We theoretically demonstrate ...
- Extensive experiments show that ..., achieving ...
```

Only include exact numbers when the user provides evaluated results and sample/settings. Otherwise leave placeholders.

## Style Rules

- Prefer concise, high-density paragraphs.
- Use critical but fair wording: `Although ...`, `However ...`, `Unfortunately ...`, `Therefore ...`.
- Avoid vague gaps such as "low performance" unless supported by the cause and evidence.
- Avoid overclaiming. Say `local setting`, `preliminary`, `smoke`, or `full benchmark` when relevant.
- Keep terms consistent across all sections: the objective in Paragraph 1, gap in Paragraph 2, challenges in Paragraphs 4-5, solution in Paragraph 6, and contributions in Paragraph 7 should reuse the same conceptual vocabulary.
- Ensure every method component has a motivation and every challenge has a corresponding solution.

## Diagnostic Checklist

Before returning a draft or critique, check:

- Does Paragraph 1 make the task important to a broad reviewer?
- Does Paragraph 2 classify prior work instead of listing papers?
- Is the gap a real limitation that justifies a new paper?
- Does the bridge clearly introduce the paper goal and challenges?
- Are challenges backed by concrete evidence?
- Does the solution paragraph answer challenges in the same order?
- Do contribution bullets contain novelty and validation rather than generic statements?
- Are claims calibrated to the actual evidence provided?

## Output Modes

When the user asks for analysis, provide:

- The paragraph-level logic.
- Strengths and weaknesses.
- Concrete rewrite suggestions.
- A reusable template if helpful.

When the user asks for drafting or revision, provide:

- A polished Introduction draft.
- Optional paragraph-by-paragraph notes explaining what each paragraph is doing.
- A short list of placeholders that still need citations, figures, or numbers.
