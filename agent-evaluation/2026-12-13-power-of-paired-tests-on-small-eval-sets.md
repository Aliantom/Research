<!-- Generated from the Obsidian vault (Machine/Research). Edit the vault note, not this file: mirror_research.py overwrites it. -->

# Power of paired tests on small eval sets

> **TL;DR:** A paired test needs about 300 items at 10% discordance and 620 at 20% to detect a 5-point gap at 80% power; at 50-300 items only gaps of roughly 5 to 23 points are detectable.
> **Source:** research-lane weekly run 2026-12-13; question: how many items and seeds a paired exact McNemar test or paired bootstrap needs to detect a 5-point accuracy gap on a 50-300 item eval set  ·  **Project:** finetune-lab  ·  **Updated:** 2026-12-13

## Bottom line

1. **On 50-300 items a 5-point accuracy gap is usually undetectable; plan for 8-16 points, or raise the item count.** The result depends on the *discordance rate* psi (share of items where exactly one of the two models is right), not on accuracy. Required items for a 5-point gap, 80% power, two-sided alpha 0.05: **about 307 at psi 0.10, 621 at psi 0.20, 935 at psi 0.30, 1,248 at psi 0.40** (REASONED from a formula in a source I read; the arithmetic is shown below). First step: measure psi on a pilot pair of models before fixing the eval size.
2. **Always pair.** Pairing cuts the needed items by 1/(1-rho) in the equal-margin case, with rho the within-item correlation of the two models' correctness; on 40 real model pairs the median saving was 2.15x (IQR 1.60-2.75, range 1.33-5.39) (VERIFIED, arXiv 2605.30315). Frontier-model question-score correlations of 0.3-0.7 are reported by Anthropic's evals post (VERIFIED); fine-tunes of the same base should correlate more (**ASSUMED**; measure it).
3. **Extra answer samples ("seeds" at inference) help only up to a ceiling.** Averaging K samples per item removes only the within-item sampling noise; the item-sampling noise stays. In Miller's uniform-difficulty example K=2 cuts the variance by 1/3, K=4 by 1/2, K=6 by 5/9, ceiling 2/3 (VERIFIED, arXiv 2411.00640 Sec 3.1). Do not buy power with samples per item when you can buy it with items. **Separate training seeds** (retraining the model) are a different noise source: I found no source with power numbers for them, so treat them as ASSUMED to add variance on top and pre-register a seed count of 3 or more with the comparison made on seed-averaged per-item correctness; the previous stability note has the 3-seed rationale.

## The formula and the table

Source formula (VERIFIED, arXiv 2605.30315): N* = (z_{1-alpha/2} + z_{1-beta})^2 * sigma_D^2 / (pA - pB)^2, where sigma_D^2 = pA qA + pB qB - 2 rho sqrt(pA qA pB qB), q = 1-p. I recomputed it in discordance terms (REASONED): per-item difference d = (A correct) - (B correct) takes values -1, 0, +1; E[d] = delta; Var(d) = psi - delta^2. So N* = 7.849 * (psi - delta^2) / delta^2 for alpha 0.05, power 0.80 (the z values sum to 1.960 + 0.842 = 2.802, squared 7.849).

Worked check: delta 0.05, psi 0.10: 7.849 * 0.0975 / 0.0025 = 306.1, so 307 items.

Approximate power of the normal-approximation test, delta = 5 points (REASONED, power = Phi(delta * sqrt(N) / sqrt(psi - delta^2) - 1.96)):

| items N | psi 0.10 | psi 0.20 | psi 0.40 |
|---|---|---|---|
| 50 | 0.20 | 0.12 | 0.08 |
| 100 | 0.36 | 0.20 | 0.12 |
| 300 | 0.79 | 0.50 | 0.28 |

Minimum detectable difference at 80% power, delta = sqrt(7.849 * psi / (N + 7.849)) (REASONED, solved from the formula above):

| items N | psi 0.10 | psi 0.20 | psi 0.40 |
|---|---|---|---|
| 50 | 11.7 points | 16.5 points | 23.3 points |
| 100 | 8.5 points | 12.1 points | 17.1 points |
| 300 | 5.1 points | 7.1 points | 10.1 points |

These were computed by hand, not simulated. They use the normal approximation, which is optimistic when discordant counts are small. The follow-up simulation in `next_step` is the check.

**Exact test at tiny counts (REASONED):** the two-sided exact McNemar p-value with b discordant pairs all in one direction is 2 * 0.5^b, which is 0.0625 for b = 5 and 0.031 for b = 6. So with fewer than 6 discordant items no result can reach p < 0.05, however lopsided. At N = 50 and psi 0.10 you expect only 5 discordant items.

## Candidates table (tests and tools)

| Name | What it is | Evidence | Fit | Verdict |
|---|---|---|---|---|
| Exact McNemar (conditional binomial on discordant items) | Binary correctness, paired | Standard; arXiv 2605.30315 says McNemar, exact conditional, mid-p and paired bootstrap largely agree on close pairs (VERIFIED, abstract-level claim restated in body) | CPU, trivial | **try** as the default; use mid-p when b+c is small |
| Paired bootstrap on per-item score difference | Graded scores or any metric | Recommended for graded metrics in 2605.30315 (VERIFIED); paired SE formula in Miller Eq. 7 (VERIFIED) | CPU | **try** for non-binary scores |
| Miller sample-size formula (Eq. 9) | Adds sampling-per-item variance terms; his example n about 969 questions for delta 0.03, omega^2 = 1/9 | VERIFIED, arXiv 2411.00640 (Nov 2024, single author, no code link on abstract page) | CPU | **try** when scoring uses K samples per item |
| llm-power package (2605.30315) | Computes required N, minimum detectable effect and a resolution ratio q = N/N* | Preprint plus ICML 2026 workshop per repo description; repo created and last pushed 2026-05-28, MIT, 0 stars, 1 open issue, not archived (VERIFIED via GitHub API) | CPU, pip | **watch**: new, one-person; re-derive the numbers independently first (the next step does) |
| Cluster-robust standard errors | Needed when items share a passage or source | Anthropic post (19 Nov 2024) says clustered SEs on popular evals can be over 3x naive ones (VERIFIED) | CPU | **try** if items come from shared documents or templates |

## Adjacent ideas

- **Report the resolution ratio, not only the p-value:** state the observed gap, its CI, the discordance rate and N/N* so a null result reads as "unresolved at this N" rather than "no difference" (2605.30315's framing).
- **Multiple comparisons:** several pairwise tests on one eval need Holm or Bonferroni; one 2026 preprint (arXiv 2608.22659) reports uncorrected pairwise tests flag differences that vanish after correction. Seen in search results only; not opened, so ASSUMED.
- **Rank stability.** A simulation write-up (a blog) reports the chance that the top model stays on top rises from about 45% at 30 questions to 96% at 2,000; seen in search results only, not opened, so not relied on.

## Rejected (do not re-research)

- The unpaired Cohen-h shortcut with a (1-rho) fix: 2605.30315 reports it underestimates required N by about 2x in the close-comparison regime (VERIFIED).
- Clinical-trial calculators (Connor 1987, Miettinen 1968, Machin 1997): their formulas were garbled or absent in the pages I opened (the PMC 1998 paper gives a noncentral-F power approximation, not a closed-form N), so I used the LLM-evaluation paper's formula instead. The two agree in structure but I did not cross-check numeric output.
- A paper using n=18 with minimum detectable effects of 19-25 points (arXiv 2601.19302): search summary only, not opened.

## Sources (read 2026-12-13)

- https://arxiv.org/html/2605.30315 (first 100k of 112k characters)
- https://arxiv.org/html/2411.00640v1 (Eqs. 7 and 9, Sec 3.1)
- https://arxiv.org/abs/2411.00640
- https://www.anthropic.com/engineering/statistical-approach-to-model-evals
- https://api.github.com/repos/akotawala10/llm-power
- https://pmc.ncbi.nlm.nih.gov/articles/PMC3898531 (opened; power approximation only, not used for the table)
