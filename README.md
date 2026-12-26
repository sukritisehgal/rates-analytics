# Rates Analytics: SOFR curve, swap pricing, key-rate risk and hedging

A small interest-rate analytics project in Python, built in one notebook:

1. **Builds a USD SOFR yield curve** from 12 market swap quotes, in QuantLib and with a from-scratch bootstrapper.
2. **Prices interest rate swaps** off that curve (value, par rate, PV01).
3. **Measures interest-rate risk** (parallel DV01 and key-rate DV01) by bump-and-reprice.
4. **Finds the hedge**: the trades in four benchmark swaps that flatten a portfolio's key-rate risk, using ridge-regularized least squares.

Everything is in [`rates_analytics.ipynb`](rates_analytics.ipynb). GitHub renders it with all charts and tables, so you can read the results without running anything.

> Personal learning project. The market quotes are illustrative (realistic in shape, not live data). Not affiliated with any employer.

---

## Results

### The curve

![USD SOFR zero and forward curve](charts/curve.png)

- Every one of the 12 input swaps reprices to its quoted rate within **0.1bp**. This is the main test of a correct bootstrap.
- The from-scratch bootstrapper agrees with QuantLib within **3–8bp** in zero rate at every year from 1Y to 30Y. The gap is explained under [Validation](#validation).

### Pricing and risk of a single swap

For a $10mm, 10-year swap paying fixed at the 3.60% market rate:

| Measure | Value |
| --- | --- |
| Value today (NPV) | $0 (struck at par) |
| PV01 (value of 1bp of fixed rate) | −$8,426 |
| Parallel DV01 (rates fall 1bp) | −$8,426 |
| Key-rate DV01 | all of it in the 10Y bucket |

### Hedging a portfolio

Sample portfolio (off-market rates, so it has value as well as risk):

| Trade | Notional | Fixed rate | Side |
| --- | --- | --- | --- |
| 7Y SOFR swap | $50mm | 3.50% | Receive fixed |
| 12Y SOFR swap | $25mm | 3.70% | Pay fixed |
| 25Y SOFR swap | $10mm | 3.90% | Receive fixed |

Portfolio value: **+$169,462**. Parallel DV01: **+$22,954** (it gains about $23k for every 1bp fall in rates).

Optimal hedge (penalty alpha = 0.01), in benchmark par swaps:

| Hedge swap | Notional ($mm) | Side |
| --- | --- | --- |
| 2Y | 0.44 | Pay fixed |
| 5Y | 41.79 | Pay fixed |
| 10Y | 8.94 | Receive fixed |
| 30Y | 5.77 | Pay fixed |

Key-rate DV01 ($ per bp) before and after the hedge:

| Key rate | Before | After |
| --- | --- | --- |
| 2Y | 110 | 24 |
| 5Y | 20,136 | 946 |
| 10Y | −7,643 | −110 |
| 30Y | 10,352 | 34 |

**Total key-rate risk is reduced by 96%.**

![Key-rate DV01 before and after hedge](charts/krd_hedge.png)

Trade-off between hedge size and leftover risk:

| alpha (penalty) | Gross hedge notional ($mm) | Risk reduction |
| --- | --- | --- |
| 0 | 59.3 | 100.0% |
| 0.01 | 56.9 | 96.0% |
| 0.1 | 43.0 | 71.8% |

With no penalty the hedge is exact. A larger penalty means smaller trades (lower transaction cost) in exchange for some leftover risk.

---

## How to run

```bash
git clone https://github.com/sukritisehgal/rates-analytics.git
cd rates-analytics
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open `rates_analytics.ipynb` and choose **Kernel → Restart Kernel and Run All Cells**. The last cell prints `All checks passed`.

## Repository layout

```
rates-analytics/
├── README.md
├── requirements.txt
├── data/sofr_ois_quotes.csv     # 12 SOFR OIS par swap rates, 1M–30Y
├── charts/                      # PNGs saved by the notebook
└── rates_analytics.ipynb        # sections 0–6: imports, curve, pricing, risk, hedge, charts, checks
```

---

## Method

**1. Curve construction.** A discount factor DF(t) is today's value of $1 paid at time t. The curve is bootstrapped from SOFR OIS par swap quotes, shortest maturity first, so that every quoted swap is worth exactly zero. QuantLib's `PiecewiseLogCubicDiscount` interpolates log discount factors with a cubic spline, which keeps forwards smooth. A separate from-scratch bootstrapper solves the par-swap identity directly:

    DF_n = (1 − S_n · Σ_{i<n} DF_i) / (1 + S_n)

**2. Swap pricing.** Spot-starting, annual-pay fixed vs compounded SOFR swaps (`ql.OvernightIndexedSwap`), using the same calendar and conventions as the curve's rate helpers, discounted on the same curve (single-curve SOFR framework).

**3. Risk.** Bump-and-reprice with central differences. The quotes are live QuantLib `SimpleQuote` objects, so changing one rebuilds the curve automatically.
- *Parallel DV01*: every quote moves 1bp.
- *Key-rate DV01*: one key rate (2Y, 5Y, 10Y, 30Y) moves 1bp in a tent shape: the full 1bp at its tenor, falling linearly to zero at the neighbouring keys. The tents add up to a parallel shift, so the key-rate DV01s add up to the parallel DV01.

**4. Hedge optimization.** With p the portfolio's key-rate DV01 vector and H the key-rate DV01s of $1mm of each hedge swap, choose notionals n:

    minimize ‖p + H·n‖² + λ‖n‖²   →   n* = −(HᵀH + λI)⁻¹ Hᵀp

The ridge term λ (scaled by the trace of HᵀH, so alpha has no units) stops the solver from picking large offsetting trades, and stands in for transaction cost.

## Validation

The notebook's last section asserts:

1. Every input swap reprices to its quoted rate within 0.1bp.
2. The from-scratch bootstrap is within 10bp of QuantLib (actual: 3–8bp).
3. Key-rate DV01s sum to the parallel DV01 within 1%.
4. A pay-fixed swap loses value when rates fall (sign check).

**Why the two bootstraps differ by a few bp.** The from-scratch version simplifies three things: it uses a year fraction of exactly 1.0 instead of Actual/360 accrual (SOFR swaps accrue about 1.4% more per year, which accounts for most of the gap); it ignores the 2-business-day spot lag; and it interpolates par rates linearly instead of log discount factors with a cubic spline.

## Limitations

- Illustrative market data, not a live feed.
- Single SOFR curve. No Treasury curve, basis or cross-currency effects.
- First-order (DV01) risk only. No convexity or gamma.
- Vanilla annual-pay swaps only. No options (swaptions, caps).
- Bump-and-reprice is simple but slow (2 repricings per bucket). Production systems use algorithmic differentiation (AAD).

## Next steps

- Port the pricer and risk engine to Java as a low-latency service.
- Add gamma/convexity and a second-order hedge.
- Use Treasury futures as hedge instruments alongside swaps.
- Add SOFR futures at the short end and compare interpolation methods' effect on forwards.

## Tools

Python · QuantLib · NumPy · pandas · Matplotlib · JupyterLab 
