---
name: paper-slop-checker
description: Critically audit academic and research papers for conference slop, novelty slop, and technical rigor slop. Use when the user shares a paper (PDF, URL, or text) and asks to check for slop, review paper quality, audit methodology and rigor, detect overhyped novelty, or evaluate whether a conference paper is actually solid or rushed/flawed.
---
# Paper Slop Checker

Perform a candid, evidence-based audit of an academic or research paper across three dimensions: Technical Rigor Slop, Novelty Slop, and Conference Slop.

## When to Use

- The user asks whether a paper is conference slop, novelty slop, or technical rigor slop.
- The user shares a paper PDF, arXiv/proceedings link, or excerpt and wants a skeptical, peer-review-style quality check.
- The user wants to distinguish genuinely solid or honest incremental research from overclaimed, rushed, or methodologically flawed papers.

## Steps

1. **Acquire and verify the paper content**

   - Read the uploaded PDF, pasted text, or accessible URL thoroughly, paying close attention to tables, figures, metrics, experimental setups, and claims in the abstract vs. actual results.
   - If a URL cannot be fetched (e.g., paywall or fetch error), inform the user briefly and ask them to upload the PDF or paste the key sections (abstract, method, experiments, results) instead of guessing.

2. **Audit Technical Rigor Slop**

   Check whether the experimental design, metrics, and claims hold up under scrutiny:

   - **Baseline and metric sanity:** Look for suspicious numbers (e.g., implausibly bad baselines that contradict qualitative examples, missing preprocessing details, or metrics that conflict with each other).
   - **Evaluation completeness:** Check for missing end-to-end evaluation on multi-stage pipelines, unclear test inputs, missing statistical significance or variance (std/IQR/multiple runs), missing ablation studies, or missing annotation guidelines and inter-annotator agreement (IAA) for new datasets.
   - **Internal consistency:** Flag contradictions between abstract, text, tables, and figure references, as well as unsubstantiated claims not backed by the reported tables.
   - **Honesty about limitations:** Note whether the authors transparently report failure cases and where baselines win.

3. **Audit Novelty Slop**

   Distinguish honest incremental engineering from inflated novelty claims:

   - **Glue-code as "framework":** Check if a "novel framework" is merely chaining existing off-the-shelf models or fine-tuning standard checkpoints without methodological innovation, cross-modal fusion, or error-mitigation design.
   - **Title/scope overclaiming:** Compare the title and abstract promises against what was actually built (e.g., claiming audio-level localization when only text-level tagging is done, or claiming a large task dataset when only a tiny test split has task labels).
   - **Incremental vs. slop:** Do not label honest incremental work as slop. If authors clearly frame their work as adapting known techniques to a new regime (e.g., scaling to higher dimensions or lower compute) without hype, credit that transparency.

4. **Audit Conference Slop**

   Evaluate overall scholarly polish and deadline-driven shortcuts:

   - **Filler and boilerplate:** Identify generic, padded introductions or vague conclusions that add no technical value.
   - **Shallow analysis:** Check whether error analysis or qualitative analysis relies on cherry-picking a single example instead of systematic breakdown.
   - **Reproducibility and value:** Check for public code/data links, clear hyperparameters, and whether the paper still offers a redeemable artifact (such as a useful new dataset or benchmark) despite weak writing.

5. **Deliver a structured, proportional verdict**

   - Respond in the user's language (e.g., Vietnamese if prompted in Vietnamese).
   - Open directly with a 1-2 sentence overall verdict summarizing the severity across the three axes.
   - Present three clearly labeled sections: **Technical Rigor Slop**, **Novelty Slop**, and **Conference Slop** (put the most severe dimension first, or follow that default order).
   - Assign a clear severity tag to each axis (e.g., None, Low/Incremental, Moderate, Severe).
   - Ground every critique in concrete specifics from the paper (exact numbers, table/section references, model names, dataset sizes).
   - End with a short natural concluding paragraph summarizing what, if anything, is still worth taking away from the paper.

## Gotchas

- **Never fabricate flaws:** If a paper is methodologically solid and well-executed, state clearly that it is not slop. Only mention minor issues as minor deductions rather than inflating them.
- **Separate artifact value from paper quality:** A poorly written paper with flawed experiments can still release a useful dataset or codebase. Acknowledge practical utility separately from academic rigor.
- **Avoid generic peer-review cliches:** Do not complain vaguely about "more experiments needed." Point to the exact missing control, contradictory number, or broken evaluation link.
