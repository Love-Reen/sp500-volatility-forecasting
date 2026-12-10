# Can We Forecast the Stock Market? (S&P 500, 2013–2022)

**In one sentence:** No model I built could predict whether the S&P 500 would go **up or down** tomorrow, but I *could* predict **how much it was likely to move**, and that is what risk managers actually need.

👉 **[Try the live demo](https://love-reen.github.io/sp500-volatility-forecasting/demo/)**: add a market crash or a rally and watch the model's forecast for tomorrow change.

---

## The question

The S&P 500 is an index of 500 large US companies, the usual yardstick for "the stock market". Investors and risk managers want to know two things about tomorrow:

| | Question | Answer |
|---|---|---|
| 📈 | Will the market go **up or down**? | **No.** Every model did worse than simply guessing "no change". |
| 🌊 | How **big** a move should we expect (how *volatile* will it be)? | **Yes.** Calm and stormy periods last, so they can be forecast. |

![S&P 500 price 2013–2022](images/sp500_price.png)

---

## What I did, in plain words

1. **Got the data:** daily S&P 500 closing prices from 2013 to 2022 (Yahoo Finance).
2. **Looked at daily changes, not prices.** Prices drift upwards over time, which confuses most models. Daily percentage changes ("returns") hover around zero, which is easier to model.
3. **Spotted two patterns:**
   - **Storms cluster.** A wild day is usually followed by more wild days, and calm follows calm.
   - **Extreme days happen more often than a "normal" bell curve suggests.**
4. **Built a two-part model:**
   - Part 1 guesses tomorrow's **direction** (a simple statistical model called MA(2), and a machine-learning model called LightGBM).
   - Part 2 guesses tomorrow's **size of move** (GARCH, and EGARCH, which lets bad news count more than good news).
5. **Trained on 2013–2021 and tested on 2022**, a year the models had never seen and a rough one for markets.

---

## Results

### 1. Direction: not predictable
Neither model beat the lazy guess of "no change tomorrow", and both called up or down correctly **less than half the time**. This is what economists expect: if past prices could predict tomorrow, traders would already have used that up (the *efficient market hypothesis*).

### 2. Size of move: predictable
The forecast range (orange) widens when the market gets stormy and narrows when it calms down:

![2022 returns inside the forecast range](images/forecast_range_2022.png)

About **93% of days** in 2022 landed inside the range, close to the 95% target.

### 3. Bad news matters more than good news
In the best model (EGARCH), **a fall raised expected future volatility about 13 times more than a rise of the same size**. You can see this in November 2022: after a huge +5.4% rally, EGARCH's forecast barely moved, while GARCH's jumped.

![Volatility forecasts of the four models in 2022](images/volatility_forecasts_2022.png)

### 4. Machine learning didn't help
LightGBM fitted the past data better but did **not** forecast 2022 better. With noisy data like this, a more complex model mostly learns noise.

### The winner: MA(2)-EGARCH
It gave the most accurate volatility forecasts of the four models tested.

---

## What the model is useful for, and where it falls short

**Value at Risk (VaR)** answers: *"What's the most we could lose tomorrow, on all but the worst days?"*

| Measure | What it means | 2022 test |
|---|---|---|
| 99% VaR | A loss this large should happen on about 1 day in 100 | ✅ **Passed**: 4 breaches, about 2.5 expected |
| 95% VaR | A loss this large should happen on about 1 day in 20 | ❌ **Failed**: 29 breaches, about 12.6 expected |

So the model is good at sizing **extreme** losses but **underestimated everyday losses** in 2022.

**Limitations**
- Only one test year (2022, an unusual bear market).
- The model learned a small average daily gain from the rising 2013–2021 market, which was wrong for falling 2022.
- It only uses past prices, not news, interest rates or economic data, so it can't see shocks coming.

---

## The live demo

The [demo](https://love-reen.github.io/sp500-volatility-forecasting/demo/) runs the **exact models fitted in the notebook** in your browser, loaded from `demo/model.json`. You can:
- add days (a crash, a rally, calm days) and see tomorrow's expected move and Value at Risk update
- compare EGARCH with GARCH
- see the "bad news matters more" effect side by side

The days you add are hypothetical what-if scenarios, not real market data. Educational only, not investment advice.

---

## What's in this project

| File | What it is |
|---|---|
| `SP500_Volatility_Forecasting.ipynb` | The full analysis: data, tests, models, forecasts and Value at Risk |
| `demo/index.html` | The interactive what-if demo |
| `demo/model.json` | The deployed model: the fitted MA(2), GARCH and EGARCH parameters the demo runs |
| `images/` | Charts used in this README |

## For technical readers

**Tools:** Python, pandas, NumPy, statsmodels, arch, LightGBM, SciPy, yfinance, matplotlib, seaborn

**Method:** daily log returns (%), stationarity confirmed by ADF and KPSS; volatility clustering confirmed by Ljung-Box on squared returns and ARCH-LM; fat tails confirmed by Jarque-Bera. Mean models: MA(2) (chosen by AIC) and a regularised LightGBM on lagged-return features. Volatility models on the mean-model residuals: GARCH(1,1) and EGARCH(1,1), both with Student-t errors. Train 2013–2021, test 2022 (251 days), one-day-ahead forecasts with parameters fixed. Evaluation: RMSE, MAE, directional accuracy, volatility MSE and QLIKE, ±2σ coverage (binomial test), and VaR backtests at 95% and 99%.

| Model | Return RMSE | Direction | Volatility MSE | QLIKE |
|---|---|---|---|---|
| Zero-return benchmark | **1.523** | n/a | n/a | n/a |
| ARIMA-GARCH | 1.568 | 47.8% | 13.810 | 1.925 |
| **ARIMA-EGARCH** | 1.568 | 47.8% | **13.707** | **1.907** |
| LightGBM-GARCH | 1.531 | 45.0% | 13.775 | 1.939 |
| LightGBM-EGARCH | 1.531 | 45.0% | 13.738 | 1.929 |

**Run it yourself:**
```bash
pip install numpy pandas matplotlib seaborn statsmodels arch lightgbm scipy yfinance jupyter
jupyter notebook SP500_Volatility_Forecasting.ipynb
```

**Next steps:** rolling evaluation over several years, adding economic data and announcement dates, and re-estimating the models regularly.
