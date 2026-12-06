---
type: weekly-synthesis
week: 2026-W49
dates: 2026-12-01 to 2026-12-06
tags: [daily, weekly]
---
# Week 2026-49 synthesis (1–6 Dec)

The brain's first week. Six papers, all 📚 classics from [[reading_queue]], because no new paper in the 14-day windows scored ≥ 3.
Daily logs: [[2026-12-01]] · [[2026-12-02]] · [[2026-12-03]] · [[2026-12-04]] · [[2026-12-05]] · [[2026-12-06]]

| Day | Paper | ★ | TL angle |
|---|---|---|---|
| Tue 1 | [[2026-12-01_sirignano_universal-features-of-price-formation\|Sirignano & Cont 2019]], universal LSTM | 5 | cross-asset |
| Wed 2 | [[2026-12-02_zhang_deeplob\|Zhang et al. 2019]], DeepLOB | 5 | cross-asset |
| Thu 3 | [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting\|Ntakaris et al. 2018]], FI-2010 | 4 | none |
| Fri 4 | [[2026-12-04_prata_lob-based-deep-learning-benchmark\|Prata et al. 2024]], LOBCAST | 4 | cross-market |
| Sat 5 | [[2026-12-05_wallbridge_transformers-for-limit-order-books\|Wallbridge 2020]], TransLOB | 3 | pretraining |
| Sun 6 | [[2026-12-06_cont_price-impact-of-order-book-events\|Cont, Kukanov & Stoikov 2014]], order flow imbalance | 3 | cross-asset |

## Themes of the week
1. **"Universal" keeps showing up, at every level of model.** A linear rule (OFI ÷ depth, 2014), a pooled LSTM on ~500 stocks (2019) and DeepLOB on 5 → 5 LSE stocks (2019) all report structure shared across stocks. But each tests it differently: shared functional form with per-stock fits, zero-shot on unseen stocks, or a small held-out set without a target-trained baseline. None of the three uses the same protocol, so the evidence for cross-asset transfer is real but not comparable.
2. **The benchmark can't measure what the thesis needs.** [[FI-2010]] pools 5 stocks over 10 days in both train and test. [[LOBCAST]] shows its rankings don't survive on new Nasdaq data (top model −20 F1 points). [[TransLOB]] fell from a reported 88.7 to 59.4 F1 when re-run. In-domain FI-2010 numbers say little about transfer.
3. **Preprocessing is doing hidden adaptation work.** Rolling per-stock z-scores (DeepLOB), previous-day z-scores (TransLOB), ~13 F1 points from normalisation on FI-2010, and now a mechanism-based alternative (divide order flow by depth). Normalisation is the cheapest [[Domain Adaptation]] in the brain, and nobody has ablated it under a transfer split.
4. **Pre-training is proposed but untested.** TransLOB called for "self-supervision as pretraining" in 2020. LOBCAST suspects more data would help. The recent foundation-model papers that the searches keep returning (2611.14117, 2610.28753, 2610.20104) are outside the 14-day window, so the brain has no pre-trained LOB model in it yet.

## How the brain changed
- **Papers:** 0 → 6 (all in open PRs #24–#28 plus today's).
- **Concepts:** 8 on `main` → 27, including [[Universal Model]], [[DeepLOB]], [[TransLOB]], [[LOBCAST]], [[Mid-Price Labelling]], [[Feature Normalisation]], [[Self-Supervised Learning]], [[Order Flow Imbalance]], [[Price Impact]] and [[NYSE TAQ]].
- **Maps:** all three MOCs now have paper sections. The Transfer Learning MOC has cross-asset, cross-market, pre-training and cross-regime sections. The Datasets MOC has a "papers by dataset" table that shows where transfer has and hasn't been tested.
- **[[Research Gaps]]:** 0 → 23 (4 / 4 / 4 / 5 / 3 / 3 per day).
- **Canvas:** 41 nodes, 110 edges, three clusters.
- **Reading queue:** all 6 classics read, so the queue is empty. Three foundation-model papers are listed as agent suggestions for Christon to approve.

## Top 3 open questions
1. **Does pre-training close the transfer gap?** Take one backbone (e.g. TransLOB-style causal Transformer), train it from scratch and pre-trained on multi-asset data, and test both on held-out stocks and a later regime (e.g. LOBCAST's July 2021 → Feb 2022). This joins the TransLOB, LOBCAST and Sirignano & Cont gaps. ([[2026-12-05_wallbridge_transformers-for-limit-order-books]] · [[2026-12-04_prata_lob-based-deep-learning-benchmark]] · [[2026-12-01_sirignano_universal-features-of-price-formation]])
2. **What is the right floor?** Report every transfer result against a majority-class baseline and a one-parameter depth-scaled OFI model, in one metric convention (macro-F1, repeated seeds). Without this, "universal features" can't be told apart from "OFI plus label imbalance". ([[2026-12-06_cont_price-impact-of-order-book-events]] · [[2026-12-04_prata_lob-based-deep-learning-benchmark]] · [[2026-12-02_zhang_deeplob]])
3. **Which normalisation transfers?** Global vs per-asset, past-only vs full-period, z-score vs depth scaling, ablated on a leave-one-stock-out split. It's the cheapest experiment in the brain and touches four papers. ([[2026-12-02_zhang_deeplob]] · [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] · [[2026-12-06_cont_price-impact-of-order-book-events]] · [[2026-12-05_wallbridge_transformers-for-limit-order-books]])

## 💭 Suggested blog topic
**"Universal features in order books: what actually transfers?"** Start with the 2014 linear rule (order flow ÷ depth explains two-thirds of 10-second moves across 50 stocks). Then the 2019 claims of universal deep features (Sirignano & Cont, DeepLOB). Then the reality check: FI-2010 can't test transfer, and LOBCAST and the TransLOB re-run show how fragile in-domain leaderboards are. Close with the open bet: does pre-training on many assets turn "universal" from a claim into a measurable result? It draws on all six papers and sets up the pre-training chapter.

## Next week
- Get Christon's go-ahead on the reading queue (2611.14117 first), so the fallback has something to read.
- Read the first pre-trained LOB model, so the brain gets its first direct test of theme 4.
