# Replication of Lemmon, Roberts & Zender (2008): Capital Structure Persistence

This repository contains a Python notebook that replicates a small part of the empirical analysis from **Lemmon, Roberts and Zender (2008)**, *Back to the Beginning: Persistence and the Cross-Section of Corporate Capital Structure*.

The project was completed as part of a Research Methodology. It focuses on two replication tasks:

* To replicate Table 1, which reports summary statistics for the full sample of firms and for a subsample of survivor firms.
* To replicate Figure 1, which shows the evolution of leverage portfolios over event time.

## Research background

Lemmon, Roberts and Zender (2008) study how corporate capital structures evolve over time. Their main finding is that leverage ratios are highly persistent: firms with high leverage tend to remain highly levered for many years, while firms with low leverage tend to remain less levered. The paper shows that a large part of the variation in leverage is explained by firm-specific, time-invariant factors that are not fully captured by standard observable determinants such as firm size, profitability, tangibility, market-to-book ratio, or industry leverage.

This project reproduces the descriptive part of the paper using Compustat data.

## Repository content

```text
.
├── projet.ipynb      # Main notebook containing data extraction, cleaning, variable construction and replication
└── README.md         # Project documentation
```

## Data source

The data are downloaded from **Compustat** through **WRDS** using Python.

The main Compustat table used is:

* `comp.funda`: annual fundamentals data

Additional firm information is retrieved from:

* `comp.company`: company-level information, including SIC code, company name and location

The sample follows the paper as closely as possible:

* Years: **1965–2003**
* Firms: **non-financial firms**
* Accounting format: `datafmt = 'STD'`
* Consolidation status: `consol = 'C'`
* Firms with missing `gvkey`, `fyear`, or total assets are removed
* Observations with non-positive total assets are removed
* Duplicate firm-year observations are handled by keeping the most complete row
* Only firms located in the United States are kept

> Note: The notebook requires access to WRDS. The user must provide their own WRDS credentials.

## Variables used

The notebook constructs the following variables.

| Variable                      | Definition                                                                                                                       |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Book leverage                 | `(short-term debt + long-term debt) / total assets`                                                                              |
| Market leverage               | `(short-term debt + long-term debt) / (short-term debt + long-term debt + market equity)`                                        |
| Market equity                 | `fiscal-year-end stock price × common shares outstanding`                                                                        |
| Log sales                     | Natural logarithm of sales                                                                                                       |
| Market-to-book                | `(market equity + short-term debt + long-term debt + preferred stock - deferred taxes and investment tax credit) / total assets` |
| Profitability                 | `operating income before depreciation / total assets`                                                                            |
| Tangibility                   | `net property, plant and equipment / total assets`                                                                               |
| Cash flow volatility          | Rolling firm-level standard deviation of profitability, requiring at least three years of data                                   |
| Median industry book leverage | Median book leverage by fiscal year and two-digit SIC industry                                                                   |
| Dividend payer                | Indicator equal to 1 if dividends are positive, 0 otherwise                                                                      |
| Intangible assets             | `intangible assets / total assets`                                                                                               |

Leverage variables are clipped to the interval `[0, 1]`. Other ratio variables are winsorized at the 1st and 99th percentiles to limit the influence of outliers.

## Replication of Table 1

The notebook first creates two samples:

1. **All Firms**: all eligible non-financial U.S. Compustat firm-year observations between 1965 and 2003.
2. **Survivors**: firms with at least 20 years of non-missing book leverage data.

For each sample, the notebook reports:

* mean
* median
* standard deviation
* number of observations

The resulting table is intended to be compared with Table 1 in Lemmon, Roberts and Zender (2008). Small differences from the published paper are expected because of possible differences in data access, Compustat updates, missing values, variable definitions, filters and data-cleaning choices.

## Replication of Figure 1

The notebook also replicates the four panels of Figure 1 from the paper.

The procedure is the following:

1. For each calendar year, firms are sorted into four portfolios according to their leverage ratio.
2. The four portfolios are labelled:

   * Low
   * Medium-Low
   * Medium-High
   * Very High
3. Portfolio composition is fixed at the formation year.
4. Each portfolio is followed over the next 20 years.
5. Average leverage is computed for each portfolio and each event year.
6. The process is repeated for every possible formation year.
7. The final event-time averages are plotted.

The notebook produces four panels:

* Panel A: Book leverage portfolios for all firms
* Panel B: Book leverage portfolios for survivor firms
* Panel C: Market leverage portfolios for all firms
* Panel D: Market leverage portfolios for survivor firms

The main expected finding is that leverage portfolios converge over time, but only partially. Firms that start with high leverage remain relatively highly levered even many years later, while firms that start with low leverage remain relatively less levered. This illustrates the persistence of capital structure.

## Installation

Install the required Python packages:

```bash
pip install pandas numpy matplotlib wrds
```

## How to run the notebook

1. Clone this repository.
2. Open `projet.ipynb` in Jupyter Notebook, JupyterLab or VS Code.
3. Install the required packages.
4. Enter your WRDS credentials in the WRDS connection cell:

```python
db = wrds.Connection(wrds_username='your_username', wrds_password='your_password')
```

5. Run the notebook from top to bottom.
6. Check the summary statistics and generated figures.

## Methodological notes

This replication may differ from the original paper for several reasons:

* Compustat data may have been revised since the publication of the paper.
* WRDS access may provide slightly different data availability.
* Some variable definitions may not exactly match the authors' original construction.
* The treatment of missing values, duplicates and outliers may differ.
* Industry classification is approximated using two-digit SIC codes.
* Cash flow volatility is constructed using available historical profitability data and may differ from the original paper's implementation.
* The original paper may use additional filters that are not fully observable from the published table.

## Reference

Lemmon, M. L., Roberts, M. R., & Zender, J. F. (2008). Back to the Beginning: Persistence and the Cross-Section of Corporate Capital Structure. *The Journal of Finance, 63*(4), 1575–1608.
