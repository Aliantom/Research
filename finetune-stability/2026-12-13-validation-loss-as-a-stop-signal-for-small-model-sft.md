<!-- Generated from the Obsidian vault (Machine/Research). Edit the vault note, not this file: mirror_research.py overwrites it. -->

# Validation loss as a stop signal for small-model SFT

> **TL;DR:** Validation loss bottoms at epoch 1-2 while task scores hold or rise in four studies (0.5B-30B); pick checkpoints by a held-out task metric and use loss only as a guard, not a stop rule.
> **Source:** research-lane weekly run 2026-12-13; question: is validation loss a reliable checkpoint-selection and early-stopping signal for 3-4B LoRA fine-tuning compared with a downstream metric  ·  **Project:** finetune-lab  ·  **Updated:** 2026-12-25

## Scope and honesty about the evidence

No study I found tests a 3-4B model under QLoRA with a controlled loss-versus-task comparison. The nearest evidence is: 0.5B-3B Qwen2.5 under LoRA (one paper), a 1.7B and two 8B models (one paper), a 3B and a 0.5B student (one paper), and 7-9B and 30B-MoE models. Transfer to 3-4B is **REASONED**: the direction is the same across every size tested, and the two papers with a small-model arm say small models overfit loss *more*, not less. The last run (2026-11-22) found no controlled study; this run found four, all preprints without a code link on their abstract pages.

## Bottom line

1. **Do not use validation loss as the stop rule or the checkpoint picker. Pick the checkpoint by a held-out task metric on the real task, and log loss only as a guard.** Four independent preprints show the same pattern: loss bottoms out at epoch 1-2 and then rises, while task accuracy or a judged score holds or keeps rising (VERIFIED in each paper body, see table). First step: save a checkpoint every half epoch and score each on a fixed held-out item set that is disjoint from both training and the final test.
2. **Use a combined rule if a single number is needed:** "highest validation accuracy within a band of validation loss" (the rule suggested in arXiv 2508.04117, Sec 6.1), and cap epochs at 1-4 (same paper's advice for LoRA), since accuracy-only selection can hurt out-of-distribution robustness and diversity (VERIFIED, same paper).
3. **Watch capability erosion, not loss, for the upper bound on epochs.** One 8B sweep found general instruction-following fell sharply with more epochs (e.g. 0.73 at 2 epochs to 0.34 at 8 for one full-fine-tune cell) while the task score held (VERIFIED, arXiv 2609.01244 Sec 7). So pre-register a small general-capability probe next to the task metric.
4. **Keep the proxy eval cheap but paired.** Scoring every checkpoint on the same 100-200 items costs a few minutes of generation each on a 10 GB card. Noise: the standard error of an accuracy near 0.7 is about 6.5 points at 50 items, 4.6 at 100, 2.7 at 300 (REASONED: sqrt(p(1-p)/n)). Checkpoints of one run are highly correlated, so compare them on the same items with a paired test (see the companion note on paired-test power) rather than reading two noisy accuracies.

## Evidence table

| Study | What it shows | Models | Evidence | Verdict for us |
|---|---|---|---|---|
| arXiv 2609.01244, "Post-Training Science for Supervised Fine-Tuning" (arXiv ID 2609, i.e. Sept 2026) | Validation NLL minimum at about 2 epochs, rising through 8 in every cell; judged task score holds or rises through 8 epochs; paper "cautions against early-stopping on validation loss alone"; within a fixed recipe loss ranks judged quality with Spearman -0.38 to -0.88, so it is informative for comparing runs but not for choosing the epoch | two 8B (LoRA and full), Qwen3-1.7B arm overfits loss more, 5,000 examples per task, four tasks | VERIFIED (HTML body read, first 100k chars of 135k plus appendices); preprint, no code link found | **Strongest on point.** Read it before pre-registering |
| arXiv 2508.04117, over-memorization (Aug 2025, v2 Sep 2025) | Test perplexity rises 4.5x while accuracy stays near-flat (75.6% at epoch 3 vs 76.4% at epoch 10, LLaMA-3.1-8B LoRA, GSM8K); selecting by perplexity picks epoch 2 where selecting by accuracy picks epoch 9 (table 4); recommends 1-4 epochs and the combined rule | LLaMA-3.1-8B, Mistral-7B, Gemma-2-9B, Qwen2.5 0.5B/1.5B/3B; LoRA, LoRA+, PiSSA, MiLoRA, full | VERIFIED (HTML body); preprint, no code link found | Has sub-4B arms; larger Qwen models over-memorize more |
| arXiv 2607.04574, agent SFT data collection (v3, Nov 2026), appendix D.2.3 | Validation NLL lowest at epoch 1 in 10 of 11 runs; best dev checkpoint always epoch 3 or later; picking by loss would have cost 2.1-6.7 dev pass@1 points (median 3.9); 3,000 dev questions | Qwen2.5-3B student (HotpotQA), Qwen2.5-0.5B (ALFWorld, 96 dev games, selected epochs 5-8) | VERIFIED (appendix read); preprint | Closest to a 3-4B student with a real number for the cost of choosing by loss |
| arXiv 2609.18417, multi-turn agent fine-tuning (Sep 2026), appendix H | Eval loss minimum near step 600 then rising; accuracy in one setting peaks at 600 (50.04%) then falls to 45.11%, in two others keeps rising (47.68% to 48.10%); so loss and accuracy disagree in both directions; authors say select by downstream metric | Qwen3-VL-30B-A3B (MoE), 6,196 trajectories, 10% eval split | VERIFIED (appendix read); preprint | Shows loss can be wrong in *either* direction; large model, so low weight on size |
| arXiv 2408.14774, Instruct-SkillMix (ICLR 2025, v4 May 2025), appendix E.2 | States "minimizing validation loss does not always correspond to improved generation quality"; chose epoch 11 by length-controlled win rate on 100 held-out examples | Mistral-7B-Base-v0.2, 4K examples | VERIFIED for the quote and the epoch-11/100-item choice; a search summary's "16.5% vs 29.77%" comparison was **not** found in the text I read, so it is not cited | Supports the idea; a 100-item held-out selector is the same size we would use |

## Counter-evidence and limits

- arXiv 2507.05195, Train-before-Test (Jul 2025, v2 Oct 2025): after identical benchmark-specific fine-tuning, perplexity of base models predicts downstream ranking across 61 models and 24 benchmarks (VERIFIED, abstract page only). This is about *ranking different base models*, not about choosing an epoch within one run, so it does not contradict the table. It is why loss is still a fine **between-model or between-recipe** signal (compare 2609.01244's Spearman range).
- The studies disagree on direction: in 2609.18417 accuracy sometimes falls after the loss minimum, so "keep training past the loss minimum" is not a universal rule. The robust statement is only that loss does not locate the best checkpoint.
- All four main sources are preprints; none had a code link on its abstract page. Effect sizes are from one dataset family each. Task type matters: the 2609.01244 tasks were judged generation, the 2508.04117 ones math and code; short structured extraction was not tested (**ASSUMED** to behave like the others; a pre-registered pilot would check it).
- Held-out selection has its own risk: picking the best of many noisy checkpoints on a small set inflates the winner's score (winner's curse). Use a separate final test read once, as in 2607.04574 (dev set for selection, distinct test set for the number reported).

## Adjacent ideas

- **Cheaper proxy sets.** tinyBenchmarks (arXiv 2402.14992) estimates full-benchmark accuracy of recent LLMs within about 1.9% using 100 curated examples on MMLU, and says selection by simple correctness degraded for 40 domain fine-tuned models while the IRT-based method degraded only slightly (VERIFIED, HTML body). It is built for public benchmarks and many models, so it does not directly apply to a private 100-item task bank with one model's checkpoints; the transferable idea is to keep a fixed, stratified proxy set. Repo `felipemaiapolo/tinyBenchmarks`: MIT, last push 2026-07-04, not archived, 2 open issues, 189 stars (VERIFIED via GitHub API).
- **Constant vs decayed learning rate.** 2609.01244 reports in a single probe that a constant LR over 8 epochs reached a similar validation NLL (0.13 vs 0.14) but much lower IFEval (0.15 vs 0.39); the authors label it indicative only. Worth pre-registering a decayed schedule rather than constant.
- **Checkpoint merging** is proposed as a mitigation in 2508.04117 (abstract only; not read in detail): ASSUMED worth a look only if over-memorization shows up.

## Rejected (do not re-research)

- arXiv 2611.32294 (DAiSy): a search summary said it showed held-out instruction loss rising while IFEval improves at 720M. I opened the abstract page; it is a pretraining data-selection paper and the claim was not there. Not cited.
- arXiv 2506.16029 (EvoLM): a search summary said post-trained models show near-zero correlation between validation perplexity and downstream accuracy. The abstract page did not state it; I did not read the body, so the claim is not cited. Worth one body read if someone wants a second 1B/4B source (it trains 1B and 4B models, which is the right size).
- arXiv 2504.12491 (pre-training indicators vs fine-tuning outcomes), Paloma (2312.10523), arXiv 2601.22950, arXiv 2508.04117's checkpoint-merging details: seen in search only or abstract only, not used as evidence.
- Gradient-based early stopping preprints (from the previous run): still not opened.

## Sources (all read 2026-12-13)

- https://arxiv.org/html/2609.01244 (body, Sec 7 and appendices)
- https://arxiv.org/html/2508.04117 (body, Sec 6.1, Tables 1 and 4)
- https://arxiv.org/html/2607.04574 (appendix D.2.3 and D.3.3)
- https://arxiv.org/html/2609.18417 (appendix H)
- https://arxiv.org/html/2408.14774 (appendix E.2)
- https://arxiv.org/abs/2507.05195 (abstract page)
- https://arxiv.org/html/2402.14992 (tinyBenchmarks body)
- https://api.github.com/repos/felipemaiapolo/tinyBenchmarks (repo check)
- https://arxiv.org/abs/2506.16029 and https://arxiv.org/abs/2611.32294 (opened, claims not supported on the page; not cited as evidence)
