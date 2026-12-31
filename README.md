## Rajvardhan Jadhav

MS in Quantitative Finance and Risk Management at Temple University (Fox), May 2027. B.Tech in Computer Science, NIT Warangal.

I test ideas on free data and report what holds up, including when nothing does. I also rank in the top 10% of six quant contests set by CFM, QRT and Crédit Agricole Assurances. Every number in these READMEs is written by code in the repo, and CI fails if the page and the results disagree.

**Start here.** [behavioral-pricing-kernel](https://github.com/rxj0102/behavioral-pricing-kernel) for research: four hypotheses written down before any estimation, a log of every specification run, all four reported as not supported, and a later audit that caught a Monte Carlo flaw reversing its own model ranking. [Portfolio-VaR](https://github.com/rxj0102/Portfolio-VaR) for risk: ten models re-estimated on past data only and scored on 25 years they had not seen, next to the in-sample shortcut that makes them look better than they are.

**Full write-ups.** [Quanter](https://quanter-site.vercel.app) has case studies that cover why I chose each question, the data, the problems I ran into and what it achieved. Start with [what happens if you only chase the highest return](https://quanter-site.vercel.app/research/highest-return).

### Competitions

Public leaderboards of Challenge Data (ENS, Paris), entered solo, read on December 31, 2026. [How each entry works, and what to be careful about](https://quanter-site.vercel.app/competitions).

| Contest | Set by | Rank |
|---|---|---|
| Insurance premium prediction | Crédit Agricole Assurances | 2 of 426 |
| Liquid asset performance | QRT | 7 of 514 |
| Auction volume prediction | CFM | 6 of 234 |
| Guess the stock | CFM | 15 of 236 |
| End-of-day stock moves | CFM | 22 of 305 |
| Volatility prediction | CFM | 2 of 24 |

### Open source

| Project | Merged fix |
|---|---|
| [NautilusTrader](https://github.com/nautechsystems/nautilus_trader/pull/5844) | Kalshi data adapter: market refreshes no longer stall live WebSocket data |
| [edgartools](https://github.com/dgunning/edgartools/pull/2102) | SEC filings: XBRL.from_directory() now parses only XBRL instance files |

### Research

| Repo | Question | Answer |
|---|---|---|
| [behavioral-pricing-kernel](https://github.com/rxj0102/behavioral-pricing-kernel) | Is the option-implied pricing kernel behavioral? | Pre-registered on 815 densities: none of four hypotheses supported; a later audit found a simulation flaw, and once fixed, loss-dependent risk aversion beats probability weighting |
| [Portfolio-VaR](https://github.com/rxj0102/Portfolio-VaR) | Which VaR models survive a walk-forward backtest? | GJR-GARCH-t at lag one; none under the Dynamic Quantile test, over 6,474 days |
| [Alpha-Engine](https://github.com/rxj0102/Alpha-Engine) | Does a machine learning forecast beat equal weight across 13 assets? | No: Sharpe ratio 0.56 against 0.60 over 30 years out of sample. The ranking skill was real (t 2.4) but trading costs used it up and it faded after 2010 |
| [var-confidence-audit](https://github.com/rxj0102/var-confidence-audit) | Do banks' trading VaR models hold their stated confidence? | 106 bank-years of 10-K backtests: far too cautious on average, about 2.5 times too many 99% exceptions in 2007, 2008 and 2020 |
| [index-drift-alpha](https://github.com/rxj0102/index-drift-alpha) | Can you trade a stock joining the S&P 400? | It opens 6.6% above the market the next morning (t 17.6, since 2020), and nothing is left to trade after that open |
| [13f-timestamp-alpha](https://github.com/rxj0102/13f-timestamp-alpha) | Do hedge funds hide their best ideas in confidential 13F filings? | No: hidden and shown positions earn the same (t 0.10) |
| [congressional-trading-alpha](https://github.com/rxj0102/congressional-trading-alpha) | Can outsiders profit by copying Congress members' disclosed trades? | No: 37,096 House trades from official filings earn nothing after disclosure (t -0.8) and late filings point the wrong way; 7,850 Senate trades show nothing that survives a multiple-testing correction |
| [options-vol-surface](https://github.com/rxj0102/options-vol-surface) | Does VIX overstate the volatility that follows? | Yes: above realized volatility in 84% of 21 day periods since 1995, by 4.1 vol points on average, yet no worse a forecast than GARCH |
| [factor-research](https://github.com/rxj0102/factor-research) | How much does survivorship bias inflate factor returns? | Rebuilding S&P 500 membership cuts the size spread from 12.5% to 5.7% a year |

### Finance and investing

| Repo | What it is | Evidence |
|---|---|---|
| [corporate-fpa-toolkit](https://github.com/rxj0102/corporate-fpa-toolkit) | Excel model of Five Below from its 10-Ks: three statements, DCF, comparables, credit view and a one-page memo | Ties to the filings every year; a separate Python version matches it to the cent |
| [buyout-underwriting-toolkit](https://github.com/rxj0102/buyout-underwriting-toolkit) | LBO in Excel and Python, synthetic target | The two versions agree year by year; the stress case loses about 83% of the equity |
| [structured-credit-cashflow-model](https://github.com/rxj0102/structured-credit-cashflow-model) | Loan pool, tranche waterfall and loss simulation, synthetic data | Letting loans pay down cuts the mezzanine expected loss from about 45% to 12% |
| [retail-analytics-dashboard](https://github.com/rxj0102/retail-analytics-dashboard) | SQL cleaning and reporting on messy sales data, synthetic | Finds a one-week store outage that monthly totals hide |

### Systems

| Repo | What it is | Evidence |
|---|---|---|
| [hft](https://github.com/rxj0102/hft) | C++20 tick-to-trade engine | Back-to-back replay understates latency: a quiet tick takes 94 ns back to back and 531 ns at 1 ms spacing. On a real Nasdaq ITCH day its book matches a separate Python rebuild from the raw feed at every update |
| [limit-order-book-matching-engine](https://github.com/rxj0102/limit-order-book-matching-engine) | C++20 order book and replay | A full real Nasdaq ITCH day: top of book identical to a separate Python rebuild from the raw feed at 2.6 million updates |
| [sentinel](https://github.com/rxj0102/sentinel) | Signal platform with a locked holdout | None of four locked signals confirmed out of sample |
| [alphaledger](https://github.com/rxj0102/alphaledger) | Research integrity layer for AI agents that search for alpha: every test goes through a gateway into a signed ledger, with a hidden holdout and Sharpe ratios deflated for what was tried | On 40 synthetic markets, a blind agent testing 100 signals got a real edge certified on 50% of the markets that had one, against 95% for 6 hypotheses written down in advance, and nothing was certified on noise |

### Libraries

Pricing and volatility libraries (stochastic, rough and local volatility, rates, exotic Monte Carlo), checked against closed forms and published benchmarks such as Hull's tables.

### How I use AI

Most of this code was written with Claude Code, and the commits say so. I set the question, the data and the pass or fail rule before results exist, and every README number is written by code that CI checks. Checking the output against closed forms, benchmarks and second implementations found and fixed over 20 real bugs, each in its own pull request with before and after numbers.

**Contact.** Looking for risk, quant analytics, investment and financial analyst roles from May 2027. [rajvardhanjadhav124@gmail.com](mailto:rajvardhanjadhav124@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rajvardhan-jadhav-03b201228) · [rxj0102.github.io](https://rxj0102.github.io)
