# US stock market weekly report with n8n

A ready-to-import [n8n](https://n8n.io) workflow that, every Monday morning, collects market data on the **50 largest S&P 500 companies**, calculates indicators **with code**, has an AI model write a summary **in plain English**, and emails you:

- a **Word report**: the week in brief, the S&P 500 / Nasdaq / Dow Jones explained simply, biggest movers, most traded stocks, **company profiles**, sectors (GICS), market news, "what to watch", glossary, quality control;
- a **formatted Excel file**: market summary, **one row per company with ~25 indicators over a rolling month**, **week-by-week changes over 5 weeks (S, S-1, S-2, S-3, S-4)**, sectors, daily closes, and a "Read me" sheet explaining each column.

> 🇫🇷 Version française : [README.fr.md](README.fr.md) · Sample outputs: [`examples/`](examples/)

> ⚠️ **For information only — not investment advice.** The report never tells the reader to buy, sell or hold anything; a safeguard removes advice-like wording. Always talk to a licensed adviser before investing.

## How it works

```
Monday 7:30 → S&P 500 member list + market values → daily prices (1 year) + news feeds
→ calculations in code → AI news filter → AI writing (plain English)
→ automatic checks → Word report + Excel file → email
```

- **All figures are computed by code**, never by the AI. The AI only writes sentences from the data it is given.
- **Automatic checks**: every number written by the AI is compared with the data; mismatches are listed in the quality-control section. Advice-like sentences are removed.
- Share classes of the same company (e.g. Alphabet A and C) are merged using the SEC CIK identifier, so each company appears once.

## Data sources

| Data | Source |
|---|---|
| S&P 500 members, GICS sector and sub-industry, headquarters, SEC CIK | Wikipedia "List of S&P 500 companies" |
| Market values and S&P 500 weights (used to pick the 50 largest) | stockanalysis.com S&P 500 list (fallback: Nasdaq stock screener) |
| Daily prices and volumes (1 year), dividends, 52-week high / low | Yahoo Finance |
| Market news | CNBC, MarketWatch, Nasdaq and Investing.com RSS feeds |

Yahoo Finance, stockanalysis.com and the Nasdaq screener are **unofficial** interfaces: they can change or become unavailable. Failures are reported in the quality-control section. Check each site's terms of use for your own usage. The Nasdaq screener fallback can lag one day and be wrong right after a stock split; a warning is added when it is used.

## Excel indicators

**"Weekly trend" sheet**: for each company and index, the change in each of the last 5 weeks (S = report week, S-1 … S-4), the change over the 5 weeks and the value traded each week. The "Summary" sheet also sums up the market week by week (S&P 500, Nasdaq, Dow Jones, size-weighted change, companies up and down, value traded).

**"Companies" sheet**: rank · price · change this week / 1 month / since January 1 · market value · share of the group · weight in the S&P 500 · value traded (week, month, daily average) · daily volatility · best and worst day · 52-week high and low · gap to the 52-week high · position in the 52-week range · dividends over the last 12 months and yield · GICS sector and industry · headquarters · SEC CIK.

## Installation

1. **Run n8n** (Docker): `docker compose up -d`, then open <http://localhost:5678> and create your owner account.
2. **Import the workflow**: *Workflows → Import from file* → [`workflows/us-stock-market.json`](workflows/us-stock-market.json).
3. **OpenRouter key** (free): create an account and a key at <https://openrouter.ai/keys>.
   - In OpenRouter *Settings → Privacy*, allow free model endpoints (otherwise free models return *"No endpoints found… ZDR"*).
   - In n8n, on the **Relevance filter** and **Write with LLM** nodes, create a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_KEY` (with a space after `Bearer`).
4. **Email (SMTP)** on the **Send email** node. Gmail example: host `smtp.gmail.com`, port `465`, SSL on, user = your address, password = a Gmail **app password** (requires 2-step verification). Leave **Client Host Name empty** (an email address there makes Gmail close the connection).
5. **Configuration**: in the **Config** node, set `emailFrom` (your Gmail address) and `emailTo`, and optionally the model and `topN` (number of companies).
6. **Test**: click *Execute workflow* (this sends a real email), check the result, then switch the workflow to **Active**.

The computer and Docker must be running on Monday at 7:30 (time zone set by `GENERIC_TIMEZONE` in `docker-compose.yml`).

## Free model quotas

Without purchased credits, OpenRouter limits free models to **50 requests per day** (reset at midnight UTC). One report uses about 7 requests. To avoid being blocked (repeated tests, other workflows), buy a small credit on OpenRouter, which raises the free quota a lot, or pick a paid model (a few cents per report).

## Configuration

| Setting | Where | Default |
|---|---|---|
| AI model / fallback models | Config | `nvidia/nemotron-3-ultra-550b-a55b:free` / `google/gemma-4-31b-it:free` |
| Number of companies | Config → `topN` | 50 |
| Sender / recipient | Config | placeholders |
| Schedule | Every Monday 7:30 | Monday 7:30 |

## Known limitations

- Free AI models can be slow, rate-limited or withdrawn. The workflow uses a fallback model and a large answer budget (reasoning models can otherwise spend their whole budget "thinking").
- Market values are those published by the source at run time; the weekly report covers the last completed Monday-to-Friday week.
- AI-written texts should still be reviewed by a human.

## Disclaimer

Provided "as is", for educational and informational purposes. Not investment advice. Market data may be delayed, incomplete or wrong; always check the original sources.
# n8n-us-stock-market-
