<!-- Generated from the Obsidian vault (Machine/Research). Edit the vault note, not this file: mirror_research.py overwrites it. -->

# Overfitting controls for small-sample backtests (tens to a few hundred trades)

> **TL;DR:** DSR with an honest trial count, CSCV-PBO and Holm/BHY haircuts are CPU-cheap; at 100 trades and 20 trials a per-trade Sharpe near 0.37 is needed, so small backtests are screens only.
> **Source:** research-lane weekly run 2026-12-06; question: multiple-testing and overfitting controls for small-sample backtests and the sample sizes they need  ·  **Project:** Trading brain  ·  **Updated:** 2026-12-07

Scope: paper-only research on a single RTX 3080 10 GB / 16 GB RAM workstation. Everything below is CPU-only arithmetic on a return series; no GPU and no spending.

## Bottom line

1. **Deflated Sharpe ratio (DSR) with an honest trial count. Try first.** DSR is the probabilistic Sharpe ratio (PSR) evaluated against a benchmark Sharpe raised to the expected maximum over N independent trials. It needs only the winner's per-period Sharpe, sample length T, skew, kurtosis, the variance of the trial Sharpes and N. First step: log every configuration ever tried (including discarded ones), estimate effective N from the average pairwise correlation of trial return series (N_eff = rho + (1 - rho) * M), and report DSR next to the raw Sharpe. VERIFIED (Bailey and Lopez de Prado, Eq. 1, 2 and 9, read in the paper).
2. **Holm or BHY p-value haircuts on the same trial list. Try second.** They need only the t-statistic (Sharpe times square root of years) of every trial. Holm controls the chance of any false discovery; BHY controls the expected share of false discoveries and is less strict. Harvey and Liu recommend BHY for strategy evaluation. VERIFIED (formulas read in the Harvey and Liu article).
3. **Probability of backtest overfitting (PBO) by CSCV. Try only with enough trials and data.** It needs a synchronous T x N matrix of per-period results and N well above 10. With only tens of trades per candidate it is too coarse to be informative (see sizes below). Use daily mark-to-market P&L, not per-trade lists. VERIFIED (paper, Section 2.2, 4 and 5).
4. **Treat every result at this sample size as a screen, not evidence.** Section "What sample sizes do they need" shows the arithmetic. None of these controls repairs a flawed backtest (costs, look-ahead, bad data): the PBO paper says so directly. VERIFIED.

## Method summaries (with the numbers a night worker needs)

**PSR and DSR** (Bailey and Lopez de Prado, Journal of Portfolio Management, 2014; the version read is dated 2014-07-31). With per-period (not annualized) Sharpe SR, sample length T, skewness g3 and kurtosis g4 (normal = 3):

- DSR = Z[ (SR - SR0) * sqrt(T - 1) / sqrt(1 - g3*SR + (g4 - 1)/4 * SR^2) ], where Z is the standard normal CDF.
- SR0 = sqrt(V) * ( (1 - gamma) * Zinv(1 - 1/N) + gamma * Zinv(1 - 1/(N*e)) ), gamma = 0.5772 (Euler-Mascheroni), V = variance of the trials' Sharpe estimates. VERIFIED.
- The paper's worked example: N = 100, V = 1/2 (annualized), T = 1250 daily observations, g3 = -3, g4 = 10, best annualized SR 2.5 gives SR0 about 0.1132 per day and DSR about 0.9004, below 0.95. With only N = 46 trials DSR would be 0.9505; with normal returns it clears 0.95 up to N = 88. VERIFIED (read in the paper; I also recomputed SR0 = 0.1132 by hand, REASONED).
- N must count independent trials. The paper's Appendix A.3 gives N_eff = rho + (1 - rho) * M from the equal-weighted average correlation rho of M trials. VERIFIED. Guided searches count as one trial per converged search, not per intermediate step (PBO paper, Section 5.2). VERIFIED.
- Caveat: the formula assumes the trial Sharpes are roughly normal with a class-wide mean and variance, and that skew and kurtosis are known; the sample versions of both are noisy at small T. The glossary page I opened states the same PSR formula but is a secondary source. ASSUMED that the noise matters most below roughly 100 observations; a simulation would check it.

**Minimum track record length (MinTRL).** The DSR paper lists it as a keyword but the part I read does not print the formula. Inverting the PSR expression gives the number of observations needed for PSR to reach confidence 1 - a against a benchmark SR*: n = 1 + (1 - g3*SR + (g4 - 1)/4 * SR^2) * (z_a / (SR - SR*))^2. REASONED (algebra on the verified Eq. 2; the original MinTRL paper was not opened).

**Probability of backtest overfitting (PBO via CSCV)** (Bailey, Borwein, Lopez de Prado, Zhu, Journal of Computational Finance; the copy read is the 2015-02-27 revision). Steps: build the T x N performance matrix; split rows into an even number S of equal blocks; for each of C(S, S/2) combinations use half the blocks as in-sample, pick the best trial, find its relative out-of-sample rank w = rank / (N + 1), take the logit ln(w / (1 - w)); PBO is the share of logits at or below zero. VERIFIED.
- S = 16 gives C(16, 8) = 12,870 splits (the paper's text prints 12,780, a typo; 12,870 is the binomial value, REASONED). The paper recommends S = 16 for most cases, and requires N much greater than 10 (a logit has only N possible values; to resolve PBO below 0.1 you need well over 10 distinct ranks). T should be about double what you would use to choose a model, because only T/2 is used to pick. VERIFIED.
- Limits stated by the authors: needs the full list of trials (hiding trials understates overfitting); does not judge whether the backtest itself is correct; a high PBO can also arise when all trials are equally skilful; strong autocorrelation can be damaged by the block split. VERIFIED.
- Its authors state PBO is not a substitute for the DSR: PBO assesses the selection process, DSR assesses one selected Sharpe. REASONED from both papers.

**Multiple-testing haircuts** (Harvey and Liu, "Evaluating Trading Strategies", Journal of Portfolio Management, 2014). t = Sharpe x sqrt(years). Bonferroni divides the significance level by M; Holm uses threshold alpha / (M + 1 - k) for the k-th smallest p-value and stops at the first failure; BHY compares p_k with k * alpha / (M * c(M)) starting from the largest p-value, with c(10) = 2.93. Worked example in the article: an annual Sharpe of 0.92 over about 10 years (t = 2.91, p = 0.4%) after 200 tested strategies needs t of at least 3.66 under Bonferroni, so it fails; the haircut Sharpe is about 0.08. VERIFIED (read in the article). The article's examples use annual data over a decade; small-sample behaviour is not studied there. ASSUMED that p-values from tens of trades are too unstable for fine-grained ranking; a bootstrap check would test it.

**Reality Check and SPA** (White 2000; Hansen 2005). Both bootstrap the loss difference of many candidate rules against a benchmark. The `arch` library documents a studentized version with the stationary bootstrap (default), 1000 replications, a block size that defaults to sqrt(T), and three p-values (lower, consistent, upper) that differ in when poor models are re-centred. VERIFIED (library docs). The papers themselves were not opened; the claim that SPA is more powerful and less affected by poor candidates comes from search summaries only, so it is ASSUMED. The docs do not state the null hypothesis or small-sample size distortions; the stationary bootstrap is sensitive to block length, so treat p-values from tens of observations as rough. REASONED from the docs' own advice to tune block size.

## What sample sizes do they need (derived; check with a simulation first)

All values below use per-trade (per-period) Sharpe, not annualized. I computed them by hand from the verified formulas, so they are REASONED, not measured.

- **Trials to benchmark.** Expected maximum of N standard normals (Eq. 1 approximation): N = 10: 1.57; N = 20: 1.90; N = 50: 2.28; N = 100: 2.53. Multiply by sqrt(V) to get SR0.
- **A 100-trade series.** If the trial Sharpes are noise, V is about 1/(T - 1) = 0.0101, so sqrt(V) = 0.10. With N = 20 independent trials SR0 is about 0.19 per trade. To reach DSR = 0.95 with normal returns the winner's per-trade Sharpe must be about 0.36-0.37 (solving (SR - 0.191) * sqrt(99) / sqrt(1 + SR^2/2) = 1.645). A per-trade Sharpe of 0.37 is large for most option or equity rules.
- **MinTRL against SR* = 0, 95% one-sided, normal returns** (n = 1 + (1 + SR^2/2) * (1.645 / SR)^2): per-trade SR 0.5 needs about 14 trades; 0.3 about 33; 0.2 about 70; 0.1 about 273. With negative skew (g3 = -1) and fat tails (g4 = 10) at SR 0.2 it rises to about 89. These ignore trial count; with N trials they are floors, not targets.
- **PBO feasibility.** With S = 16 each block holds T/16 observations: 100 trades give 6 per block, too few for a stable block Sharpe. Use daily P&L (a year is about 250 observations, about 15 per block) and at least roughly 20-50 candidates. ASSUMED as a rule of thumb from the paper's N >> 10 and per-block-size arguments; a simulation on random-walk candidates would calibrate it (PBO should sit near 0.5 on pure noise; the paper's Figure 2 shows 0.74 on an overfit example and 0.04 on a real strategy).

## Candidates table

| Name | What it is | Evidence | Fit | Verdict |
|---|---|---|---|---|
| Deflated Sharpe ratio | Sharpe significance after N trials, skew and kurtosis | Peer-reviewed paper with example and code snippet for the expected maximum (Journal of Portfolio Management 2014; paper read 2026-12-06) | CPU, a few lines of numpy/scipy, no extra install beyond what the box has | try |
| Holm and BHY haircuts | p-value corrections over all tried strategies | Practitioner journal article with formulas and worked example (2014; read 2026-12-06) | CPU, trivial | try |
| PBO via CSCV | Rank-based probability that the in-sample winner is below the out-of-sample median | Peer-reviewed (Journal of Computational Finance, 2015 revision read 2026-12-06) | CPU; 12,870 splits at S = 16 over an N-column matrix is seconds in numpy | try when N is at least about 20 and a daily series exists |
| `mrbcuda/pbo` (R, MIT per CRAN readme) | Reference CSCV with Omega ratio | GitHub API 2026-12-06: last push 2022-05-26, not archived, license field NOASSERTION, 6 open issues, 52 stars | R, not on the box's Python stack | watch (use only to cross-check a Python port) |
| `fynance` research.overfit module | Numpy CSCV (n_blocks default 16, even, max 16) | Documentation page read 2026-12-06; the page shows no license or version | Python, no scipy | watch (read as a reference implementation; maintenance and license not verified) |
| `skfolio` CombinatorialPurgedCV | Combinatorial purged cross-validation for time series | GitHub API 2026-12-06: last push 2026-12-04, BSD-3-Clause, 45 open issues, 2706 stars; docs page read | Python, scikit-learn style; this is cross-validation for models, not a Sharpe test | watch (useful if a model-fit strategy appears) |
| `arch` SPA / Reality Check | Bootstrap data-snooping test | GitHub API 2026-12-06: last push 2026-12-06, not archived, license NOASSERTION, 37 open issues, 1711 stars; class docs read | Python, CPU | try for rule-universe tests once there are hundreds of observations per rule |

## Adjacent ideas

- **Pre-register the trial count.** The DSR paper suggests planning trials ahead and gives an optimal-stopping rule of thumb: sample 1/e (about 37%) of the justifiable configurations, then take the first one that beats all earlier ones. VERIFIED (read). It is a heuristic, not a statistical guarantee.
- **Holdout alone does not fix this.** Repeating a holdout 20 times at 95% confidence gives about one false pass by chance (DSR paper, section on the holdout method). VERIFIED.
- **Covariance-penalty correction** (Koshiyama and Firoozye, 2019 preprint, abstract only read) adjusts a risk metric for parameter count and data amount, tested on 1,300+ assets. Claims only; no code link seen. Watch.

## Rejected

- Third-party "DSR calculator" repositories surfaced by GitHub search: all were pushed days ago with zero stars and zero or no license in two cases; not reviewed for correctness and not worth trusting when the formulas are three lines. Skip.
- Using per-trade Sharpe annualized by the usual square-root rule: not needed here and it hides the sample length. Skip.
- Citing the glossary page as a MinTRL source: it printed no MinTRL formula. Skip.

## Sources (all read 2026-12-06 unless noted)

- Bailey and Lopez de Prado, The Deflated Sharpe Ratio, version dated 2014-07-31: https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf (pages 1-14 read as page images)
- Bailey, Borwein, Lopez de Prado, Zhu, The Probability of Backtest Overfitting, 2015-02-27 revision: https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf (pages 1-3 and 10-24 read as page images)
- Harvey and Liu, Evaluating Trading Strategies, Journal of Portfolio Management 2014 (university-hosted copy; pages 1-7 read): https://www.stat.berkeley.edu/~aldous/157/Papers/harvey.pdf
- arch SPA class documentation: https://bashtage.github.io/arch/multiple-comparison/generated/arch.bootstrap.SPA.html
- arch repository API: https://api.github.com/repos/bashtage/arch
- skfolio CombinatorialPurgedCV documentation: https://skfolio.org/generated/skfolio.model_selection.CombinatorialPurgedCV.html
- skfolio repository API: https://api.github.com/repos/skfolio/skfolio
- pbo R package readme: https://archive.linux.duke.edu/cran/web/packages/pbo/readme/README.html
- pbo repository API: https://api.github.com/repos/mrbcuda/pbo
- fynance overfit module documentation: https://fynance.readthedocs.io/en/master/_modules/fynance/research/overfit.html
- PSR formula glossary (secondary): https://tradingstrategy.ai/glossary/probabilistic-sharpe-ratio
- Koshiyama and Firoozye, covariance penalties (abstract only): https://arxiv.org/abs/1905.05023
