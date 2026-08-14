---
name: explain-research-paper
description: Explain a research paper, manuscript, preprint, thesis chapter, or technical article accurately in plain language for readers without specialist background. Use when Codex is asked to introduce, walk through, summarize, teach, or make a paper easy to understand, especially through a concise problem–solution–evidence narrative covering the real question, practical or scientific difficulty, proposed solution, experimental design, findings, meaning, and limitations. Accept PDFs, LaTeX, Word files, pasted text, or an already-inspected paper in the current conversation.
---

# Explain a Research Paper

Produce a source-faithful explanation, not a peer-review report. Help the reader understand the paper's logic before discussing whether it is good.

## Workflow

1. Identify the paper and the authoritative source artifact.
   - Reuse a paper already inspected in the current conversation when its identity is unambiguous.
   - Otherwise inspect the complete relevant manuscript. For a PDF, follow the available PDF skill and inspect figures or tables needed to understand the argument.
   - If only an abstract or fragment is available, label the explanation as partial and do not invent missing experiments or conclusions.

2. Reconstruct the argument in this order:
   - What real or scientific problem motivates the work?
   - What precise question does the paper try to answer?
   - Why is that question difficult with existing data or methods?
   - What idea or method does the paper introduce?
   - How does the method work at a conceptual level?
   - How are simulations, datasets, baselines, metrics, and statistical units organized?
   - What numerical or qualitative results were obtained?
   - What do those results establish, and what do they not establish?

3. Separate three layers explicitly:
   - **Author's goal or claim**: what the manuscript says it aims to show.
   - **Observed evidence**: what its experiments and data directly demonstrate.
   - **Interpretation**: the cautious meaning a reader may take from that evidence.

4. Translate technical terms when first used.
   - Give the plain-language meaning first, followed by the standard English term in parentheses at its first substantive occurrence. For an abbreviation, give the Chinese term, full English expression, and abbreviation together.
   - Explain equations through the role of each quantity before manipulating symbols.
   - Use a small analogy only when it preserves the causal or statistical structure. State where the analogy stops being accurate when that matters.

5. Preserve essential experimental details.
   - Name the data source, sample size, independent unit, treatment or input, target outcome, comparison, and principal metric when reported.
   - Retain the few numbers needed to understand effect size, uncertainty, or model comparison.
   - Distinguish simulation evidence from real-data evidence and causal estimates from descriptive associations.

6. End with a bounded takeaway.
   - State the paper's most defensible contribution in one paragraph.
   - State its main boundary in one paragraph or sentence.
   - Do not turn a non-significant result into proof of no effect, a passed robustness check into proof of identification, or a simulation into real-world validation.

## Plain-Language Narrative

Build the explanation around a reader's natural questions rather than the paper's section order.

- Open by correcting the most likely misunderstanding when one exists: “这篇论文研究的不是……，而是……”. Do not force this contrast when it adds no value.
- State the real research question in one short blockquote. Make it a concrete question about what goes wrong, for whom, under what conditions, or how the proposed method helps.
- Explain the problem through visible consequences. Prefer “同一个系统换一批数据就可能掉分” to an unexplained label such as “外部有效性不足”.
- Explain the solution as a short causal walk-through: obstacle → method step → output. Use a numbered list only when the method has a genuine sequence.
- Report only two to four decisive numbers in a brief explanation. Always name the comparison and condition; do not dump a result table into prose.
- End with “最通俗地说” and state both the useful conclusion and the main thing the study still does not prove.

Use concrete subjects and verbs. Prefer short sentences and everyday wording. Do not replace an explanation with dense noun phrases, fashionable labels, or strings of specialist concepts. If a technical term is necessary, explain what it means in the same sentence. Separate the author's claim, the paper's direct evidence, and the cautious takeaway without repeatedly announcing those labels.

## Default Output

Write in the user's language. Default to concise Markdown with the following structure. Adapt, merge, or omit headings when the paper does not contain a corresponding component:

```markdown
# 通俗介绍

这篇论文研究的不是[容易产生的误解]，而是：

> [One concrete research question.]

## 它发现了什么问题？

[The practical or scientific problem and its consequences in ordinary language.]

## 为什么现有做法不够？

[Two to four concrete obstacles, each linked to a method component. Omit or merge when redundant.]

## 作者怎样解决？

[A short obstacle → method step → output walk-through.]

## 作者拿什么来验证？

[Data, independent units, comparisons, and whether the evidence is simulated, observational, or randomized.]

## 实验说明了什么？

[Two to four decisive results and their conditions.]

## 最通俗地说

> [A short everyday-language conclusion plus the main boundary.]
```

When the user asks for a brief introduction, compress the same logic into 3–6 paragraphs and retain the final boundary. When the user asks for detail, expand mechanisms and experiments without changing the evidence boundary. Do not mechanically use every heading; the question–solution–evidence flow matters more than the template.

## Quality Checks

Before responding, verify that:

- The research question is a question, not merely the paper title restated.
- Each stated difficulty is connected to a method component.
- Experimental units and sample sizes are not confused with repeated measurements or simulation runs.
- Reported results identify their comparator and conditions.
- Simulation, observational, randomized, and descriptive evidence are labeled correctly.
- The conclusion distinguishes “supports,” “is consistent with,” and “proves.”
- A non-specialist can restate what problem the paper solves and how the solution works after one reading.
- No paragraph relies on an unexplained specialist phrase to carry the main meaning.
- Criticism is included only to clarify interpretation; a full feasibility or reviewer judgment belongs to a dedicated review skill.

## File Output

Answer in chat by default. Create a `.md` file only when the user asks to save, create, export, or generate a document. Do not create Word or PDF files unless explicitly requested.
