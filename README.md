# Startup Investment & Acquisition Analysis

Python/pandas analysis of a venture capital dataset — company funding rounds, employee/education records, and acquisition deals — for a financial firm exploring the startup investment market. ~40,700 companies analyzed across 7 raw source tables.

## Business questions

- Which columns can reliably join data across tables, and which look-alike columns (e.g. `network_username`) turn out to be unreliable join keys?
- How complete is the data on startup employees and their education, and does that vary with company size?
- What do $0 / $1 acquisition deals mean, and how should outliers in total funding be handled?
- How are acquisition price, startup category, and number of funding rounds related?
- What typical (not just average) funding amounts and round counts look like across company status and category?

## Data

Seven CSVs (companies & funding rounds, acquisitions, employees, education, degrees, funds, investment rounds), loaded directly from a public S3 bucket. Full analysis: [`startup_analysis.ipynb`](startup_analysis.ipynb).

## Methodology

1. **Join-key validation** — used Venn diagrams to check whether look-alike columns (`company_ID` vs `company_id`, `network_username` across three tables) actually overlap before relying on them to merge data, rather than assuming they do.
2. **Missing-data mapping** — quantified and visualized (via `missingno`) gaps across all 7 tables to decide what could be dropped vs. what needed careful handling.
3. **Outlier-robust statistics** — used median and percentile-based measures (not mean) throughout, since funding and deal-price distributions are heavily right-skewed with extreme outliers (funding ranges from $0 to $5.7B).
4. **Outlier bounds** — computed IQR-based and percentile-based (95th/99th) outlier thresholds for total funding, and compared how many companies each threshold would flag.
5. **Minimum-sample filtering** — excluded categories/groups with too few observations before ranking them, to avoid single-data-point artifacts skewing a "top 10" list.

## Key findings

- `network_username` looks like a join key across 3 tables but isn't one in practice — overlap between tables is minimal, so merging on it would silently drop most records.
- Smaller companies (1–3 employees) have far less complete employee-education data (36–38% missing) than large ones (26+ employees, 19% missing).
- Median total funding is $600K, but the mean is $10.1M — a 17x gap that makes mean-based reporting misleading for this kind of data.
- Startups acquired for $0/$1 despite having raised real funding are a distinct, identifiable segment — worth flagging as distressed-sale indicators rather than normal market activity.
- IPO-track companies go through significantly more funding rounds (median higher, mean 1.93) than acquired companies (median 0, mean 0.52) — round count is a useful early signal of company trajectory.

## Why this project

Directly relevant to fraud/risk analytics: validating whether a supposed identifier is actually a reliable join key before trusting it, quantifying and visualizing missing data before drawing conclusions from it, and choosing outlier-robust statistics so that a handful of extreme values don't distort a "typical case" narrative — the same due-diligence habits that matter when triaging transaction or account data for anomalies.

## Stack

Python · pandas · numpy · matplotlib / seaborn · missingno · matplotlib-venn

## Reproducing

```bash
pip install -r requirements.txt
jupyter notebook startup_analysis.ipynb
```

Run all cells — the notebook fetches all source CSVs directly from a public URL.

## Author

Valentin Shinkarenko
