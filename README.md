# Pentathlon — Next-Product-to-Buy (NPTB) Personalization

A marketing-personalization case study: for a multi-category sports retailer, predict
**which promotional e-mail message (or no message) to send each customer** to maximize
expected profit. Because an interim policy had randomly assigned customers to
department-themed e-mail groups plus a no-message control, the data was effectively
experimental — perfect for learning per-customer message effectiveness.

> **Team case study (Group 35)** built on a Kellogg teaching case. The case document and
> dataset are copyrighted course material and are **not included**; the full solution
> notebook is also omitted. This repo presents the analysis approach, charts, and results
> — see [`Pentathlon_NPTB_Personalization.pdf`](Pentathlon_NPTB_Personalization.pdf) for
> the full write-up.

---

## Approach

Worked in the **NPTB framework** on a large customer–message dataset (70/30 train/test).
For each candidate message, built a **two-stage model**:

1. a classifier for the probability a customer purchases within two days, and
2. a regression for order size given a purchase.

Combined with a 60% COGS assumption, these give an **expected profit per customer per
message**; each customer is then assigned the message (or no-message) with the highest
expected profit.

Trained and tuned four model families — **logistic regression, neural networks, random
forests, and XGBoost** (each tuned on ≥2 hyperparameters) — and selected the final model
on test-set fit (AUC, RMSE, gains curves).

![Gains curve — logistic](images/gains_logistic.png)
![Gains curve — XGBoost](images/gains_xgboost.png)

## Results

The profit-maximizing message varied widely across customers — endurance-themed messaging
was best for a large share, several departments captured meaningful segments, and a small
segment was best served no message at all. Personalizing the message beat every benchmark:

| Personalization vs. | Expected-profit improvement |
|---------------------|------------------------------|
| Best single message (sent to everyone) | ~14% |
| Random message assignment (status quo) | ~24% |
| No message (control) | substantially higher |

Because these are per-customer percentage gains, they scale directly to a full
promotional blast (on the order of 5M customers), translating into a large absolute
profit improvement over the uniform and random-assignment approaches.

## Tools

Python · pandas · scikit-learn · statsmodels · XGBoost · logistic regression · neural
networks · random forests · gains/AUC model evaluation · expected-profit optimization

## Note

Built on a public/simulated teaching dataset; no proprietary or personal data. The
copyrighted case and full solution notebook are intentionally excluded — this is a
results-and-methods showcase of team coursework.
# Pentathlon-Personalization
