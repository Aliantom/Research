<!-- Generated from the Obsidian vault (Machine/Research). Edit the vault note, not this file: mirror_research.py overwrites it. -->

# Reasoning before constraining for small-model JSON extraction

> **TL;DR:** Reasoning-first field order or a free-then-package two-call flow recovers accuracy for 3-14B models on reasoning tasks; extraction evidence is one workshop paper, so measure it on a local bank.
> **Source:** research-lane weekly run 2026-12-20; question: does free-text reasoning first, then a constrained packaging call, recover accuracy for 4-12B models, and how do field order and a rationale field matter  ·  **Project:** schema-correction  ·  **Updated:** 2026-12-20

**Question.** When a hard JSON-schema constraint is used with a 4-12B local model, does letting the model reason in free text first (and constraining only a second packaging call) recover accuracy? How do field order and a rationale field in the schema change per-field accuracy? Which studies replicate this beyond sub-3B models?

**Scope and hardware.** A single RTX 3080 10 GB / 16 GB RAM workstation, one local model loaded at a time. All the effects below are about model behaviour, not hardware, so they transfer; only the cost of a second call and of rationale tokens matters for fit.

**Short answer.** Yes for reasoning tasks, with replication now at 3-14B: five 2026 papers agree that putting reasoning before the committed answer recovers accuracy. The evidence for extraction specifically (copying values from a source, little reasoning) is one single-author workshop paper with a 149-task dev set. Nobody found a clean field-order ablation on an extraction task. So the ranking below is partly REASONED and the next step measures it.

## Bottom line

1. **Declare a free-text rationale field before the answer fields (or let the model write free text first), and never put the rationale after the answer.** (try, first; one call, small token cost)
   - Why: "Structure Tax" (AACL 2026) ran prompted JSON and XML schemas on Llama-3.1-8B and Gemma3-4B. On GSM8K, answer-first JSON scored 31.0% and 27.5% against 80.0% and 78.8% free-form, while reasoning-first JSON scored 80.2% and 83.5%. VERIFIED (table read). That is the field-order effect at 4-8B.
   - Caveat, VERIFIED in the same table: the effect depends on the task. On LogicBench, Llama-3.1-8B did better answer-first (76.0 JSON) than reasoning-first (74.6) and free-form (57.2); on Spider (text to SQL) free-form was best for both open models. The authors' own summary is that the tax scales inversely with how much structure the task itself imposes. Extraction is a high-structure, low-reasoning task, so expect a smaller effect than on GSM8K. REASONED, not measured.
   - The study used API calls at temperature 0; I did not see grammar-constrained decoding stated for the open models, so it measures a prompted schema. Treat the transfer to a grammar-constrained stack as ASSUMED until arm B vs arm C is run.
   - First step: arms B and C of the `next_step`.
2. **If a two-call flow is used, expect about a 7-point average gain on reasoning-style tasks, at roughly double the tokens, and a much larger latency cost if the first call produces a long draft.** (try as arm D; the safest of the decoupling options)
   - "The Format Tax" (UC San Diego, 2026-04-04) tested six open-weight models (3B to 32B, including Qwen3-8B and a 3B model) and four API models on MATH-500, GPQA-Diamond, ZebraLogic and WritingBench. A freeform-then-reformat two-turn flow significantly improved 42 of 72 comparisons (average +6.8 points) and significantly worsened 2. Extended thinking gained more (+9.2 points) but significantly worsened 11 of 72. VERIFIED (arXiv HTML read). The authors state their formats are presentation formats, not correctness-encoding constraints, so the result is closest to "answer, then format" rather than extraction.
   - Latency cost in an extraction setting: the SEsml workshop system (below) measured 37.7 s per query for draft-then-decode against 4.05 s for the baseline on a 4B-class model, and 9.6 s against 1.85 s on a 14B model. VERIFIED. That is a long-draft design, so a short draft would cost less, but the point is that the cost is not a flat 2x.
3. **Do not rewrite schema keys into instructions as a general fix.** (skip unless measured per model) One single-author AACL paper changed only key wording under XGrammar (GSM8K, seven models). Effects ranged from +7.8 (Qwen2.5-7B) to -12.1 points (Llama-3.2-3B) for key-only wording; the sign flipped between models, and most Math500 effects were not distinguishable from zero. VERIFIED (tables read). Neutral key names plus a plain-language prompt are the safe default.

## Evidence on the question parts

| Part of the question | What was found | Strength |
|---|---|---|
| Does reason-free-then-constrain recover accuracy at 4-12B? | Yes on math and logic: DCCD (draft, then constrained projection) beat plain constrained decoding on every model size from 1B to 14B on GSM8K (for example 3B: 73.2 to 84.5; 8B: 80.9 to 83.0; 14B: 86.4 to 95.2). The gain does not shrink steadily with size (+2.1 at 8B, +8.7 at 14B on GSM8K), and on the logic set FOLIO it was between +1 and +12 points. | VERIFIED, preprint with code |
| Does it hold for extraction? | One workshop system (zero-shot nested extraction, Spanish text, Gemma 4 E4B and Qwen3-14B, 149 dev tasks): draft-then-decode micro-F1 0.7909 and 0.7953 against 0.7462 and 0.6440 for the local baseline. On the official test subset the best Gemma pipeline scored 0.7746 against an official baseline of 0.7895 (no gain), the best Qwen3 pipeline 0.8017 against 0.7805. | VERIFIED, single author, no seeds, one run per cell |
| Is a second call needed, or is a rationale inside one call enough? | In that same workshop paper a single-call visible-chain-of-thought variant came within 0.01 F1 of the two-phase one (0.7806 vs 0.7909 on Gemma 4 E4B; 0.7938 vs 0.7953 on Qwen3-14B). In "Thinking Before Constraining", an in-generation switch from free text to structure beat the two-step flow on 8-9B models in most cells (for example Gemma2-9B DDXPlus 50.1 vs 22.9; Llama3-8B GSM8K 77.9 vs 74.7), with no code yet. | VERIFIED, small samples; second paper has no released code |
| Field order | Reasoning-first beats answer-first by large margins on arithmetic at 4-8B (Structure Tax, 5 runs per cell, standard deviations 0.2-4.7). Reverse or neutral on low-reasoning tasks. | VERIFIED, prompted schemas |
| Rationale field in schema | Supported by the same field-order result (the rationale is the thing placed first). An earlier note's 20-examples-per-family result also points that way. No ablation on extraction fields found. | REASONED |
| Replication beyond sub-3B | Yes: Format Tax (3B-32B open weights), DCCD (1B-14B), In-Writing (1.7B-32B), Structure Tax (4B, 8B), Schema-key paper (1B-14B). All except the workshop paper are on math, logic, QA or writing. | VERIFIED |

## Candidates

| Name | What it is | Evidence (label, link, date) | Fit on this box | Verdict |
|---|---|---|---|---|
| Rationale-first schema | One constrained call; a free-text rationale key declared before the answer keys | Structure Tax, AACL 2026 proceedings (Nov 2026), prompted schemas; 5 runs per cell; VERIFIED | Free; adds tens to a few hundred output tokens per item | try (arm B) |
| Free text, then constrained packaging call | Two calls; second only copies values into the schema | Format Tax, preprint with code (2026-04); DCCD, preprint with code (2026-02); SEsml workshop paper (2026-09) | Doubles calls; second call is short; first call length drives latency | try (arm D) |
| DCCD code | Research implementation of draft-then-constrain | Repo last push 2026-02-07, no license, 7 stars, 1 open issue; single push on creation day | Research code on Hugging Face stacks, not Ollama; the method can be reproduced with two plain API calls | watch (use the idea, not the repo) |
| Format Tax code | Evaluation scripts for freeform vs formatted | Repo last push 2026-04-12, license field unset (NOASSERTION), 3 stars, 0 open issues | Reference for experiment design | watch |
| In-Writing (switch to structure on a trigger token) | Free text until a trigger token, then grammar | Preprint 2026-01-12; code promised "upon acceptance", not available when read | Would need engine support Ollama does not expose | watch |
| Schema-key wording as instruction | Put the instruction inside key names | Single-author AACL 2026 paper; sign flips by model | Free to try, high variance | skip until per-model measurement |

## Adjacent ideas

- **Check that the serving stack keeps schema key order.** Rationale-first only works if the grammar forces keys in declared order. I could not confirm this for Ollama or llama.cpp: search results discussed order handling for hosted APIs and an unverified blog on a key-order bug, none from the Ollama or llama.cpp docs. ASSUMED. The first step of the `next_step` is a ten-response check.
- **Prompt length matters more than elaboration for small models.** The workshop paper cut its prompt from about 1,060 to about 387 tokens over four versions and reported accuracy improved or held at each step; it is an informal development log, not a controlled ablation. Single source, treat as a hint.
- **Structural validity is not content accuracy.** A single-author preprint (0.6-4B models, 14 tasks, native vs two grammar engines) reports validity rising from 78.6-92.9% to 100% under constrained decoding while multi-step semantic failures remain. Abstract page read only.
- **Rule of thumb for what to compare.** Keep the prompt identical across arms and only change schema or call structure; the Format Tax authors report most of the cost enters through the prompt that requests the format, not through the decoder (constrained decoding raised format compliance from 55.7% to 92.2% without raising accuracy).

## Rejected

- **Treating the "up to 27% gain" from In-Writing as the expected gain:** it is the best single cell (Gemma2-9B DDXPlus, classification with a weak two-step baseline). Typical cells were a few points.
- **Treating the DCCD "+24 points" headline as general:** it is the 1B GSM8K cell; at 8B it is +2.1 and at 14B +8.7. Also no latency or token cost is reported in that paper.
- **Claims from search summaries that I could not open:** a chain-of-structured-thought paper aimed at small models (evaluated on long-document QA, not opened), three further extraction-task workshop papers (PDFs not read), and several forum posts about key order in hosted APIs (not opened). None is used as evidence.
- **Extended thinking as the fix:** helps reasoning tasks but significantly worsened 15% of comparisons in the Format Tax study and does not transfer to writing; also costs many tokens on a 10 GB card.

## Sources (opened 2026-12-20 unless noted)

- The Format Tax (arXiv 2604.03616, HTML): https://arxiv.org/html/2604.03616
- Format Tax repo, GitHub API: https://api.github.com/repos/ivnle/the-format-tax (pushed 2026-04-12, not archived, license unset, 3 stars, 0 open issues)
- Draft-Conditioned Constrained Decoding (arXiv 2603.03305, HTML v1, first 100k of about 105k characters): https://arxiv.org/html/2603.03305v1
- DCCD repo, GitHub API: https://api.github.com/repos/avinashreddydev/dccd (pushed 2026-02-07, not archived, no license, 7 stars, 1 open issue)
- Thinking Before Constraining / In-Writing (arXiv 2601.07525, HTML v1): https://arxiv.org/html/2601.07525v1
- Structure Tax: How Structured Output affects LLMs Performance (AACL 2026 long paper, pages 4620-4644; PDF read as page images, pages 1-6 of the PDF): https://aclanthology.org/2026.aacl-long.209.pdf
- Schema-Key Wording as an Instruction Channel in Structured Generation under Constrained Decoding (AACL 2026 long paper, pages 2523-2535; PDF read as page images, pages 1-5): https://aclanthology.org/2026.aacl-long.116.pdf
- SEsml: Schema-guided Extraction with Small Language Models (GenSIE 2026 workshop paper, published 2026-09-29; pages 1-2 and 11-14 read as images): https://ceur-ws.org/Vol-4273/GenSIE2026_paper5.pdf
- Constrained Decoding Eliminates Structural Failures in Small LLMs but Reveals a Scale-Dependent Semantic Gap (arXiv 2609.23742, abstract page only): https://arxiv.org/abs/2609.23742
- Its benchmark repo, GitHub API: https://api.github.com/repos/CruiseDevice/small-llm-structured-benchmark (pushed 2026-09-20, not archived, no license, 1 star, 0 open issues)
- Earlier note in this series (read 2026-12-20, for what was already covered): [2026-11-16 Reliable JSON extraction from small local models](2026-11-16-reliable-json-extraction-from-small-local-models.md)
