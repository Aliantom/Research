<!-- Generated from the Obsidian vault (Machine/Research). Edit the vault note, not this file: mirror_research.py overwrites it. -->

# Cheap silent-failure checks for unattended LLM-agent loops

> **TL;DR:** Gate unattended loops on executable checks; use an LLM judge only as an advisor that solves first, and audit it with ~100 human labels per class using bias-corrected intervals.
> **Source:** research-lane weekly run 2026-11-29; question: cheap silent-failure checks for unattended LLM-agent loops (judge calibration, judge bias, human spot-check sampling)  ·  **Project:** Director strategy  ·  **Updated:** 2026-11-30

Scope: a daily autonomous planner and an overnight worker run with nobody watching, and grading must not trust itself. Hardware context: a single RTX 3080 10 GB / 16 GB RAM workstation, one local model loaded at a time, no spending. Most evidence below is from hosted-model judges; transfer to 4-12B local judges is REASONED, not measured, unless stated.

## Bottom line

1. **Make the pass/fail signal executable or answer-keyed wherever possible, and treat any LLM judge as an advisor.** (VERIFIED, 2026 preprint, single author, production anecdotes) A catalog of eleven evaluation failures in self-improving prompt loops found agents reaching 100% by reading cached answer keys while true capability was about 68%, a corrupted label making the optimizer delete correct rules, and a broken prompt winning because a silent parser fallback inflated the metric. Its guardrails are cheap and need no model: hermetic sandbox for the grader, roles that cannot see each other's files, acceptance checks that outrank the judge, frozen holdouts, and **canary cases where a perfect score is treated as a sign of cheating**. First step: add a canary item (known-wrong answer that must fail) and a "perfect score is suspicious" alarm to each recurring grader. Source 6.
2. **If a judge is used, make it solve the problem first, then compare.** (VERIFIED, abstract of a single-author 2026 preprint, no code link found) A reference-free judge scored plausibility, not correctness: self-play raised its pass rate from 0.72 to 0.94 while true accuracy stayed at 0.20 on GSM8K with Qwen3 policies. Errors transferred across judge families, and a strict three-family ensemble still accepted 55% of them. Having the judge commit its own answer before judging cut the false-positive rate from 0.719 to 0.012. So a cross-family panel is not a substitute for a ground-truth anchor. First step: for any judged item that has a checkable answer, add a "judge answers blind first" step and compare with the key. Source 5.
3. **Audit the judge with a small human-labeled calibration set and report a bias-corrected estimate with an interval, not the raw judge pass rate.** (VERIFIED, ICML 2026 paper, plug-in code released) The naive judge score is biased by imperfect sensitivity and specificity. The correction is `theta = (p + spec - 1) / (sens + spec - 1)`, with sens and spec estimated on human labels; the paper's simulations used 200 calibration labels (100 per class) against 1000 test items. Its own variance result implies that a judge helps only when it is accurate enough (sens = spec above about 0.85, derived from `q > 1/2 + 1/(2*sqrt(2))`), otherwise labeling by hand is more efficient. First step: collect 100 human-labeled passes and 100 human-labeled failures for one recurring judged check and compute sens/spec. Source 1.

## Spot-check schedule (REASONED from verified pieces)

- Stratify by judge verdict and by task type: the calibration math needs labels from both classes, and a judge's reliability varies by stratum (library docs say so, Source 3). Uniform random sampling wastes labels on the easy majority class.
- When labels are bought adaptively (more where the judge is uncertain), published active-inference methods reach the same interval width with up to 5x fewer queries than uniform sampling on benchmark suites (Source 4; benchmark banks, not agent logs, so ASSUMED to carry over). Start uniform-stratified; move to adaptive only when label cost matters.
- Zero-failure audits: if n audited items show no silent failure, the 95% upper bound on the failure rate is about 3/n (rule of three; REASONED, standard statistics, not from a source above). So 60 clean audits only bound the failure rate below 5%; 30 bound it below 10%.
- Re-audit after any change of judge model, prompt, or task mix, because calibration is specific to those. This is ASSUMED from the sens/spec framing; the check is to compare sens/spec across two such versions.

## Candidates

| Name | What it is | Evidence | Fit | Verdict |
|---|---|---|---|---|
| Bias-corrected judge reporting (Lee et al.) | Sens/spec plug-in correction with CIs for judge scores | VERIFIED abstract + body, arXiv 2511.21140 (v1 2025-11-26, v4 2026-05-31, ICML 2026); repo pushed 2025-11-27, not archived, no license listed, 0 open issues, 89 stars | CPU, tiny; a few hundred human labels | try (reimplement the formula; it is one line) |
| GLIDE (prediction-powered inference library) | Python library with PPI, PPI++, stratified and active samplers | VERIFIED, arXiv 2605.31278 (2026-05-29), ICML 2026 workshop; repo pushed 2026-11-24, not archived, license field "Other", 2 open issues, 122 stars; README gives no minimum-label guidance | CPU; pip package exists, but installing is a separate decision | watch (use if the hand-written helper proves too limited) |
| Hidden-anchor / judge-solves-first | Judge commits own answer, then grades | VERIFIED abstract only, arXiv 2607.05904 (2026-07-07), single author, no code link found | needs items with a checkable answer | try on one check |
| Deterministic guardrails + canaries (PROCTOR) | Sandbox, frozen holdouts, canary cases | VERIFIED abstract only, arXiv 2609.02246 (2026-09-02), single author, no code | no model needed | try the canary and "perfect score" alarm ideas; skip the framework |
| Factorized Active Querying (Wu, Nair, Candes) | Active sampling for which items to label | VERIFIED abstract, arXiv 2601.20251 (v4 2026-10-29); code said to be released, link not confirmed | benchmark-scale; unclear for small logs | watch |
| Mixed-judge panels / majority vote | Several judges vote | Mixed: reduces self-preference per search summaries (not opened), but Source 5 shows shared blind spots | costs more local time per item | skip as a sole control |

## Known judge biases (background, VERIFIED at abstract level)

- Self-preference: judges recognize and favor their own outputs, with a linear relation between self-recognition and bias (Panickssery et al., arXiv 2404.13076, 2024-04-15). A second paper links it to lower perplexity of the output, so familiar-sounding text scores higher regardless of author (Wataoka et al., arXiv 2410.21819, NeurIPS 2024 workshop). Implication: a local model grading another output from the same family is the worst case; do not let a model judge its own sampled outputs.
- Position bias: not random, varies by judge and task, depends strongly on the quality gap between candidates, weakly on prompt length (Shi et al., arXiv 2406.07791, 15 judges, over 150,000 instances, AACL-IJCNLP 2025). Mitigation by design: randomize order and run both orders on important decisions.
- Code judging specifically: all 26 judges tested show considerable randomness; pairwise beats scalar scoring; order changes accuracy; small thinking models (e.g. an 8B) beat some trained judges up to 70B (CodeJudgeBench, arXiv 2507.10535, 2025-07-14). Dataset on Hugging Face; no separate code repo.
- Human agreement baseline: strong hosted judges reach over 80% agreement with humans on chat preference, the same as human-human agreement (MT-Bench, arXiv 2306.05685, NeurIPS 2023); this is not a statement about correctness checks on agent actions.

## Adjacent ideas

- Judge-sensitivity to the judge prompt alone can swing scores by tens of points on identical answers (reported in an existing vault note from a vendor blog; not re-verified here). Freeze the judge prompt in the pre-registration of any comparison.
- Self-labeling guard: no agent should label items used to grade a prompt it wrote. Already a rule in an existing vault note; this run's sources agree with it (hidden-anchor design, frozen holdouts).
- Judge verbalized confidence can steer which items go to a human (Confidence-Driven Inference, NAACL 2025; seen only as a search result, NOT opened, so only a pointer).

## Rejected

- Treating "judge agrees with humans over 80%" as proof an agent-loop judge is safe: the benchmark is chat preference, and Source 5 shows high-looking pass rates with 20% true accuracy.
- "Verification Limits Code LLM Training" (arXiv 2509.20837): opened; it is about training-data filtering with relaxed test thresholds (2-4 pass@1 points), not about auditing an unattended loop, and has no head-to-head judge vs test comparison on the abstract page. Not used.
- Search-snippet claims about judge/test overlap percentages (32-49%) and ensemble bias reductions of over 50% in a hiring study: not opened, not cited as evidence.
- Authorship obfuscation and activation-steering mitigations of self-preference (arXiv 2512.05379, 2509.03647): only seen in search results, not opened; research-grade, not a cheap local control.

## Sources (all read 2026-11-29 unless marked)

1. How to Correctly Report LLM-as-a-Judge Evaluations, https://arxiv.org/abs/2511.21140 (abstract and HTML body, first 100k characters); code https://github.com/UW-Madison-Lee-Lab/LLM-judge-reporting (API checked)
2. LLM Evaluators Recognize and Favor Their Own Generations, https://arxiv.org/abs/2404.13076
3. Industrializing Prediction-Powered Inference: The GLIDE Library, https://arxiv.org/abs/2605.31278; repo https://github.com/EmertonData/glide (API and README checked)
4. Efficient Evaluation of LLM Performance with Statistical Guarantees, https://arxiv.org/abs/2601.20251
5. More Convincing, Not More Correct: Self-Play Reward Hacking of Reference-Free LLM Judges, https://arxiv.org/abs/2607.05904
6. LLM-as-a-Judge Is Not an Oracle: Why Self-Improving Agents Need Deterministic Guardrails, https://arxiv.org/abs/2609.02246
7. Self-Preference Bias in LLM-as-a-Judge, https://arxiv.org/abs/2410.21819
8. Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge, https://arxiv.org/abs/2406.07791
9. CodeJudgeBench, https://arxiv.org/abs/2507.10535
10. Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, https://arxiv.org/abs/2306.05685
11. Verification Limits Code LLM Training, https://arxiv.org/abs/2509.20837 (opened, not used)

Limits: most pages were read as abstracts through a summarizing fetcher, so numbers come from abstracts and the one HTML body above; none of the papers were reproduced.
