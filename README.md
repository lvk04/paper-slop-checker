# paper-slop-checker

An AI agent skill to critically audit academic and research papers for **Technical Rigor Slop**, **Novelty Slop**, and **Conference Slop**.

Instead of writing generic summaries or superficial praise, `paper-slop-checker` forces an evidence-based, forensic review of a paper's methodology, claims, experimental numbers, and editorial quality—calibrated to the venue type (top-tier conference, journal, workshop, or preprint).

---

## What It Checks

### 1. Technical Rigor Slop
Evaluates whether the experiments, math, and conclusions actually hold up under scrutiny:
* **Internal contradictions** between abstract, tables, text, and conclusion.
* **Missing or unfair baselines** (e.g., omitting obvious baselines, comparing with mismatched budgets/epochs, or missing ablations).
* **Suspicious numbers** (e.g., copy-pasted ablation rows, impossible metric combinations, unaligned pipeline evaluations, or claims within noise/standard deviation without statistical tests).
* **Reproducibility & methodology gaps** (missing hyperparameters, undefined custom pipelines, missing inter-annotator agreement for datasets, or hardware claims that contradict memory/compute constraints).

### 2. Novelty Slop
Distinguishes genuine contributions (including honest incremental/engineering work) from inflated packaging:
* **Buzzword inflation:** Repackaging a standard off-the-shelf pipeline as a *"novel framework"*.
* **Overclaimed theory:** Presenting trivial algebraic consequences as major theoretical breakthroughs.
* **Scope mismatch:** Titles or abstracts that promise more than the actual dataset, task, or evaluation delivers.
* **Fair credit:** Explicitly recognizes when an incremental or resource paper is honest about its scope and should *not* be labeled slop.

### 3. Conference Slop
Detects rushed, deadline-driven, or low-effort manuscript assembly:
* **Editorial negligence:** Duplicated paragraphs, duplicated references, mismatched table captions, broken cross-references, or obvious LLM hallucinations.
* **Padding:** Textbook-level filler content used to stretch page count, or irrelevant self-citation stuffing.
* **Artifact hygiene:** Missing code/dataset links despite claiming public release, or boilerplate ethics/limitations sections that contradict actual data collection.

---

## Repository Structure

```text
paper-slop-checker/
├── SKILL.md      # Core agent skill instructions and audit rubric
└── README.md     # Documentation
```

---

## Usage

### As an AI Agent Skill
Clone or copy this repository into your agent's skills directory (e.g., `.skills/paper-slop-checker/` or your platform's custom skill folder), ensuring `SKILL.md` is loaded.

### Triggering an Audit
Upload a paper (PDF or text) to your agent and prompt with any of the following:
* *"Check slop for this paper."*
* *"Audit this paper for technical rigor, novelty, and conference slop."*
* *"Is this paper solid research or slop?"*

---

## Output Format

Each audit produces a structured, evidence-backed verdict:
1. **Overall Verdict:** A blunt summary classifying the paper across all three axes (`None` / `Mild` / `Moderate` / `Severe`).
2. **Axis-by-Axis Breakdown:** Specific claims, table numbers, equations, and section references backing every criticism.
3. **Practical Takeaway:** What (if anything) is still usable from the paper (e.g., a raw dataset, an empirical observation, or a reproducible protocol).

---

## License

MIT License. Feel free to fork, adapt the rubric for your specific research domain, and open PRs.
