# 01 Credit Underwriting and Risk Rating (Default Prediction)

Use cases: credit underwriting, risk rating models. Typical ask: a default-prediction model trained on 10-20 years of loan history, with back-testing.

## 1. Problem framing

- **Scorer (ML):** probability of default (PD) per borrower or facility, later LGD/EAD. Tabular data: application fields, bureau (eCIB), repayment history, financial-statement ratios.
- **Underwriting agent (AG + DOC):** reads financial statements and projections, computes ratios, drafts the credit memo, cites the PD score and its drivers. Human credit officer decides.
- **Regulatory constraint:** the scorer must be explainable and back-tested. Through-the-cycle validation over the full history (out-of-time splits) matters more than one AUC number.

## 2. SOTA summary

Gradient-boosted trees (XGBoost, LightGBM, CatBoost) remain the production standard for tabular credit data. Tabular foundation models (TabPFN v2, TabICL) are the main new direction: they beat tuned baselines on small datasets but the evidence on large, imbalanced credit portfolios is mixed. LLMs are used for the memo and document reading, not for the PD number.

## 3. Recommended approach

1. Baseline: LightGBM or CatBoost with monotonic constraints, SHAP explanations, out-of-time validation by vintage year.
2. Challenger: TabPFN v2 on segment-level models (SME, agri, small portfolios), where data is small.
3. Logistic-regression scorecard kept as the regulator-friendly benchmark.
4. Agent layer: financial-statement extraction (see [folder 08](https://github.com/msshahzaib777/banking-ai-sota-08-document-ai-onboarding-and-loan-docs)) + ratio tool + memo drafting with citations. The agent never changes the score.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | Baesens, Goethals, Lessmann, De Vos et al., "Tabular Foundation Models for Credit Risk Prediction: A Dedicated Review and Empirical Comparison", [arXiv 2605.18147](https://arxiv.org/abs/2605.18147). Abstract also at [Edinburgh CRC](https://crc.business-school.ed.ac.uk/sites/crc/files/2025-11/Foundation-Models-for-Credit-Risk-Prediction_-Game-Changer-or-False-Hope_-abstract.pdf) | Benchmarks TabPFN-style models for PD and LGD. Strong on smaller datasets; unclear whether they match tuned baselines across portfolios | [V] |
| 2026 | Kostrzewa et al., "V4FinBench: Benchmarking Tabular Foundation Models, LLMs, and Standard Methods on Corporate Bankruptcy Prediction", [arXiv 2605.10896](https://arxiv.org/abs/2605.10896) | Reported: with imbalance-aware fine-tuning, TabPFN matches or beats gradient boosting at longer horizons | [V] |
| 2025 | "Are Foundation Models Useful for Bankruptcy Prediction?" (TabPFN and Llama-3.3-70B), NeurIPS 2025 GenAI in Finance workshop, [arXiv 2511.16375](https://arxiv.org/abs/2511.16375) | Negative result: TabPFN AUC drops from 0.987 (h=0) to 0.771 (h=4), below standard ML at most horizons; LLM also weaker | [V] |
| 2025 | "Class-Imbalanced-Aware Adaptive Dataset Distillation for Scalable Pretrained Model" (TabPFN for credit scoring), [arXiv 2501.10677](https://arxiv.org/abs/2501.10677) | Scales TabPFN to larger credit datasets | [V] |
| 2025 | Hollmann et al., "Accurate predictions on small data with a tabular foundation model", Nature 637, 319-326 | TabPFN v2 | [V] |
| 2022 | Grinsztajn et al., "Why do tree-based models still outperform deep learning on tabular data?", [arXiv 2207.08815](https://arxiv.org/abs/2207.08815) | Why GBTs stay the default | [F] |
| 2017 | Lundberg and Lee, "A Unified Approach to Interpreting Model Predictions" (SHAP), [arXiv 1705.07874](https://arxiv.org/abs/1705.07874) | Explanations for adverse-action reasons | [F] |

Practitioner read: Mission Lane, ["TabICL Under the Microscope: Benchmarking Tabular Foundation Models for Enterprise Credit Risk"](https://medium.com/mission-lane-tech-blog/tabicl-under-the-microscope-benchmarking-tabular-foundation-models-for-enterprise-credit-risk-ad8315f9bec4) [V].

## 5. Case studies

- No bank-published, audited PD-model case study found in this pass.

## 6. POC metrics

AUC / Gini, KS, Brier score and calibration by decile, out-of-time stability (PSI), back-test by vintage, SHAP top drivers per decision. Memo agent: field extraction accuracy, ratio correctness, reviewer edit rate.

## 7. Risks and open questions

- Data quality across many years (system migrations, definition of default changes).
- SBP model-risk expectations: confirm validation standard with the bank's Risk function.
- Reject inference: history only has approved loans.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
