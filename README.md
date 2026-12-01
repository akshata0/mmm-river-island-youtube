# Can a Marketing Mix Model find what last-click hides?
### A Bayesian MMM inspired by Fospha's River Island YouTube case study

## The question

Last-click attribution gives almost all the credit for a sale to the last thing a customer clicked, usually paid search. Channels that build demand earlier, like YouTube, look almost worthless.

In a [public case study](https://www.fospha.com/case-studies/river-island-case-study), Fospha found that YouTube was driving **254x more revenue** for River Island than had previously been reported. River Island then scaled YouTube spend by +500% in Q4 2024.

That made me want to answer one question myself:

> **If last-click badly undervalues a channel, can a Marketing Mix Model (MMM), using only weekly spend and revenue, recover that channel's true contribution? And where does it go wrong?**

## Why I simulated the data

Real retailer data is not public, and even if it were, nobody knows the *true* contribution of each channel, so there is no way to check whether a model is right.

So I simulated two years (104 weeks, 2023-2024) of weekly data for a UK fashion retailer, calibrated to the River Island case:

- **Four channels:** YouTube, Meta, Google Search and Email.
- **YouTube** spend low in 2023, then scaled up sharply in Q4 2024, with a slow, long-lasting effect (long adstock carryover) and room to grow (late saturation).
- **Search** with a short, immediate effect; **Email** small, cheap and spiking around sales.
- Baseline sales, an upward trend, Black Friday and Christmas peaks, and random noise.
- A **"true contribution"** column for every channel (the answer key), and a **"last-click"** column where YouTube receives about **1/254** of its true value.

The model only ever sees `week_start`, the four spend columns and `total_actual_revenue`. The true and last-click columns are used only at the end, to score the model.

> **Note:** all data is simulated and inspired by the public Fospha x River Island case study. It is not River Island's real data.

## Method

- **Library:** PyMC-Marketing 1.5 (Bayesian MMM), in Google Colab / VS Code with an AI coding assistant.
- **Adstock:** geometric (`l_max = 8` weeks) to capture carryover.
- **Saturation:** logistic, to capture diminishing returns.
- **Seasonality:** yearly Fourier terms.
- **Sampling:** 2 chains x 1,000 draws (2,000 tuning steps, `target_accept = 0.95`).
- **Checks:** divergences, r-hat and effective sample size, then comparison against the true contributions.

I built three models, each one fixing a problem I found in the previous one.

| Model | What changed | Why |
|---|---|---|
| **1** | Spend + revenue only | Baseline MMM |
| **2** | + Black Friday, Christmas and trend controls | Model 1 was crediting holiday sales to Email and Search |
| **3** | + spend-share priors on channel effects | Every channel started with the same prior, so tiny Email spend could claim a large effect |

## Results

Total revenue credited to each channel over two years:

| Channel | Last-click | Model 1 | Model 2 | **Model 3** | **Truth** |
|---|---|---|---|---|---|
| YouTube | £0.02m | £6.9m | £2.7m | **£2.7m** | **£5.5m** |
| Meta | £17.1m | £15.4m | £10.2m | **£10.6m** | **£15.7m** |
| Search | £12.2m | £35.3m | £22.0m | **£18.5m** | **£8.3m** |
| Email | £1.3m | £50.8m | £29.5m | **£9.4m** | **£1.0m** |

![Last-click vs MMM vs truth](images/channel_comparison.png)

### What I found

1. **Last-click hid YouTube almost completely.** It credited YouTube with £22k against a true £5.5m, the same ~254x gap as the River Island case.
2. **The MMM recovered YouTube's value.** Model 1 estimated £6.9m (within about 25% of the truth). Even the final model credits YouTube with about 125x more than last-click.
3. **Model 1 fooled itself on Email.** Email spend spikes at Black Friday and Christmas, exactly when sales jump anyway. With no way to know it was Christmas, the model credited Email with £50.8m against a true £1.0m (about 49x too high).
4. **Fixing it step by step worked, but only partly.** Holiday controls and spend-share priors brought Email's over-credit down from about 49x to 9x, and Search from about 4x to 2x.
5. **There is a trade-off.** In models 2 and 3, YouTube dropped to about half its true value. The model estimated YouTube's carryover at about 0.28, against a true value of 0.7 in my simulation, so it under-credits YouTube's slow, long-lasting effect.

### What I would recommend to a marketing team

Based on model 3 alone, I would **not** move budget into Email or Search, because the model clearly over-credits channels that peak with the season. The strongest, most consistent signal across all three models is that **YouTube is worth far more than last-click reports**. Before scaling it, I would run a **geo test** (switching YouTube off in some regions and comparing sales) and use the result to calibrate the MMM. That is how teams validate MMMs in practice.

## Where AI helped, and where it got things wrong

I wrote this project with an AI coding assistant and checked its output against the PyMC-Marketing documentation. Two mistakes I caught and fixed:

- It imported `GeometricAdstock` from `pymc_marketing.mmm.transformers`, which no longer works in the current version. The correct import is from `pymc_marketing.mmm`.
- It called `fit(target=..., media=...)`, arguments that do not exist. The correct call is `fit(X, y)`.

## Limitations

- **Simulated data:** real data is noisier and has more confounders, such as promotions, pricing and competitors.
- **Only 104 weeks for four channels:** the posteriors are wide, and the model finds long carryover hard to detect.
- **57 divergences** remained in models 2 and 3 (about 3% of draws), so the results should be read with caution.
- **Holiday controls** are simple week flags and do not exactly match the simulated peaks.
- **No experimental calibration:** in real work I would use geo tests or holdouts to calibrate the model.

## Next steps

- Add an informative adstock prior for YouTube (slow-building channels usually carry over for longer).
- Calibrate the model with a simulated geo-test result.
- Turn the notebook into a tested Python package with CI (GitHub Actions).

## How to run

```bash
pip install pymc-marketing pandas matplotlib arviz
jupyter notebook
```

Open the notebook and run the cells in order. The simulated data is included in this repository.

---
*Akshata Atpadkar - [LinkedIn](https://www.linkedin.com/in/akshata25) - [GitHub](https://github.com/akshata0)*
