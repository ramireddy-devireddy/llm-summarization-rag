# LLM-Assisted Summarization with RAG

**Type:** Independent Project — self-directed
**Period:** 2025 – 2026
**Stack:** LangChain · Large Language Models · Retrieval-Augmented Generation (RAG) · Natural Language Processing · Prompt Engineering · Generative AI · Text Extraction · Python

---

## Case Study Snapshot

**Outcome headline:** Extraction-first LLM drafting beat summarize-first — consistent, evaluated first-pass summaries from unstructured case text.

**Business question:** Can an LLM draft analyst summaries reliably enough to replace the blank page — and how would we know?

**Recommendation:** Use the LLM as a first-pass drafter only: retrieve context, extract a fixed field schema, draft from the fields, and keep analyst review plus evaluation against manual summaries as permanent steps.

**Impact — before / after:**

| Aspect | Manual drafting | LLM first pass (this project) |
|--------|---------------|-------------------------------|
| Format consistency | Varied by analyst | Same fields, same structure, every case |
| Starting point | Blank page | Evaluated draft |
| Quality control | Reviewer's eye | Measured vs. manual summaries: accuracy + consistency |

## Executive Summary

A self-directed project testing a practical question: can a large language model do the **first pass** on unstructured case text — reliably enough that an analyst starts from a draft instead of a blank page? The workflow built here retrieves relevant context (RAG), extracts the structured fields an analyst actually needs, and drafts a summary in a consistent format. Crucially, the drafts were **evaluated against manually written summaries** for accuracy and consistency — the evaluation is what turns an interesting demo into a usable analyst tool.

**Headline finding:** extraction-first beats summarize-first. Pulling structured fields out before drafting produced measurably more consistent summaries than asking the model to summarize raw text directly.

---

## Problem Statement

- Analyst summaries of case text are fully manual: slow to produce, and the format and quality vary by who writes them.
- The needed information is **unstructured** — buried in free text, not in fields a query can reach.
- Inconsistent summaries create downstream work: reviewers re-read source text to fill gaps the summary should have covered.
- An LLM draft is only useful if its accuracy can be **demonstrated, not assumed** — especially for analyst work where a wrong fact in a summary propagates.

## Objectives

1. Build a retrieval step so the model drafts from **relevant context**, not whatever fits in a prompt.
2. Define a **fixed extraction schema** — the fields an analyst actually needs from a case.
3. Generate drafts in a **consistent format** from the extracted fields.
4. **Evaluate** drafts against manual summaries on accuracy and consistency.
5. Document workflow, prompts, and evaluation so the process is **repeatable and reviewable**.

## System Design

```
Unstructured case text
        │
        ▼
┌──────────────────┐
│  Retrieval (RAG) │  LangChain workflow pulls the context
│                  │  relevant to the case at hand
└────────┬─────────┘
         ▼
┌──────────────────┐
│    Extraction    │  LLM extracts structured fields into a
│                  │  fixed schema (the analyst's fields)
└────────┬─────────┘
         ▼
┌──────────────────┐
│     Drafting     │  Summary generated FROM the extracted
│                  │  fields — one consistent format
└────────┬─────────┘
         ▼
┌──────────────────┐
│    Evaluation    │  Draft vs. manual summary: accuracy
│                  │  and consistency checks
└──────────────────┘
```

## Methodology — Step by Step

### 1. Retrieval (RAG)

- LangChain workflow implements Retrieval-Augmented Generation concepts: before drafting, the system retrieves the context relevant to the case.
- Purpose: ground the draft in source material and reduce the model's tendency to fill gaps from general knowledge.

### 2. Structured Extraction

- The model extracts a defined set of fields from the unstructured text — the fields an analyst checks first.
- A fixed schema means every case yields the same field set, present or explicitly absent — no silent omissions.

### 3. Draft Generation

- Summaries are drafted **from the extracted fields**, not directly from raw text.
- This separation is the project's core design decision: extraction errors are visible and checkable in the field layer before they can hide inside fluent prose.

### 4. Evaluation

- Draft summaries were compared against **manually written summaries** of the same cases.
- Two dimensions scored: **accuracy** (facts in the draft match the source) and **consistency** (format and coverage uniform across cases).
- Evaluation results fed back into prompt and workflow revisions.

### 5. Documentation

- Workflow, prompts, and evaluation approach documented end-to-end so another analyst can rerun, review, or extend the process.

## Key Findings

1. **Extraction-first beats summarize-first.** Structuring the data before drafting produced more consistent summaries — the model writes better prose from clean fields than from raw text, and errors surface earlier.
2. **Factual fields were the strength.** Drafts were most reliable on facts explicitly present in the source text; the evaluation step existed precisely to catch the cases where they weren't.
3. **Consistency was the clearest win.** Every draft follows the same format and covers the same fields — something manual drafting never guaranteed across analysts.
4. **Evaluation is the product.** Without the manual-comparison step, the workflow is a demo. With it, the drafts earned a defined role: first pass, analyst-reviewed.

## Results

| Outcome | Detail |
|---------|--------|
| Manual drafting step | Replaced by an evaluated LLM first-pass draft |
| Draft quality | Measured against manual summaries for accuracy and consistency |
| Format consistency | Uniform across cases — same fields, same structure, every time |
| Reproducibility | Workflow, prompts, and evaluation approach fully documented |

## Limitations & Honest Boundaries

- The system is a **first-pass drafting tool**, not an autonomous summarizer — an analyst reviews every draft.
- Performance is bounded by source-text quality: fields absent from the source cannot be extracted, only marked absent.
- Built as a self-directed project to evaluate the approach rigorously, not deployed as a production system.

## What This Project Demonstrates

- Practical LLM application design: retrieval + extraction + generation as separate, checkable stages
- Evaluation discipline applied to generative AI — outputs measured against human work, not vibes
- Prompt engineering in service of a schema, not one-off prompting
- Judgment about where AI belongs in an analyst workflow: drafting, with human review — not decision-making
- Documentation habits that make AI work auditable and repeatable

## Tech Stack

| Area | Technologies |
|------|--------------|
| Language | Python |
| Framework | LangChain |
| Methods | RAG, structured extraction, prompt engineering, evaluation vs. manual summaries |

## Key KPIs

| Measure | Result |
|---------|--------|
| Format consistency | Uniform — same fields, same structure |
| Starting point | Evaluated draft instead of a blank page |
| Quality control | Drafts measured vs. manual summaries (accuracy, consistency) |

## Project Structure

```
llm-summarization-rag/
├── README.md        ← this case study
└── images/          ← charts and visuals
```

## Visuals

![chart](images/p4_pipeline.png)

![chart](images/p4_evaluation.png)

## How to Review This Project

Self-directed project. Read the case study above for the full workflow; the evaluation chart in `images/` summarizes draft-vs-manual comparison on a directional scale.

## Limitations

First-pass drafting tool by design — an analyst reviews every draft; performance is bounded by source-text quality.
