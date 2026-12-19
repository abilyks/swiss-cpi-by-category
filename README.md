# Swiss inflation by spending category (Landesindex der Konsumentenpreise)

## Question

Which spending categories (Ausgabengruppen) contributed most to Swiss inflation in 2026, and how did their prices develop since 1982?

## Data

- Source: Federal Statistical Office (BFS), Landesindex der Konsumentenpreise (LIK / CPI), detailed results since 1982, basket structure 2025, base December 2025 = 100.
- Dataset page: https://statistik.admin.ch/en/asset/37071037
- Terms of use: BFS data may be used freely, including commercially, if the source is given (OPEN BY: author, title, link to the dataset): https://www.bfs.admin.ch/de/nutzungsbedingungen
- Attribution: Federal Statistical Office (BFS), "Landesindex der Konsumentenpreise (LIK), detailed results since 1982, basket structure 2025", https://statistik.admin.ch/en/asset/37071037, downloaded December 2026.
- Used sheets: `INDEX_m` (monthly index), `CONTR_m` (monthly contributions), `Weights` (basket weights).
- The original Excel file is included as a snapshot (`su-e-05.02.66.xlsx`, downloaded in December 2026, data up to November 2026). BFS updates the file monthly, so the current version on the dataset page may differ.

## Method

- Python (pandas) reads the Excel file, reshapes it from wide to long format and writes four tables to SQLite: `category`, `cpi_index`, `cpi_contribution`, `cpi_weight`.
- BFS marks missing values as `...`; they are stored as `NULL`.
- Six SQL queries with window functions (`SUM() OVER`, `RANK() OVER`, `LAG() OVER`, `FIRST_VALUE() OVER`) and joins over three tables.
- Three charts with matplotlib.
- To reproduce: open the notebook in Google Colab, upload `su-e-05.02.66.xlsx` to the file panel and run all cells.
- Query numbering in the notebook starts at 2: query 1 is the row-count check inside the setup cell.

## Key findings

Jan-Nov 2026 (compared with Dec 2025 = 100):

- The total index rose by 1.41 percentage points.
- Housing and energy (Wohnen und Energie) contributed +0.590 pp (41.8% of the move) and Transport +0.425 pp (30.1%): together about 72%.
- Healthcare has the second-largest basket weight (17.4%), but its prices fell by 0.35%, so it pulled the index down (-0.060 pp). Restaurants and hotels also pulled it down (-0.071 pp).

1982-2026 (Dec 1982 = 100):

- Total index: +71.4% (about 1.23% per year).
- Rent of main residence: +148.9% (2.10% per year); Housing and energy: +138.0%.
- Healthcare (+52.7%) and Transport (+62.6%) rose less than the total; Information and communication fell by 53.5%.
- In 22 of 27 Novembers (2000-2026) the rent index rose faster than the total index.

These results are descriptive: they show how prices and contributions moved, not why.

![Weight vs contribution](chart1_weight_vs_move.png)
![Long history](chart2_long_history.png)
![Monthly contributions 2026](chart3_contributions_2026.png)

## Limitations

- Weights and contributions are available only for 2026 (Jan-Nov), so the project cannot show how category shares changed over time.
- Shares are sensitive: the total move is small, and negative contributions push other shares above their weights.
- Two positions (Imputed rent from Dec 2015, Insurance and financial services from May 2000) have no earlier values and are excluded from the 1982-2026 comparison.
- Early index values are used as published in the current BFS file; possible recalculation by BFS was not checked.
- Monthly contributions of the total sum to 1.406 pp, while the index changed by 1.411 pp; the 0.005 pp gap was not investigated.
- The rent comparison uses November vs November only.
- No causes are claimed.

## Files

- `swiss_cpi_by_category.ipynb`: notebook with code, outputs and conclusions
- `su-e-05.02.66.xlsx`: source file from BFS (snapshot, December 2026)
- `swiss_cpi.db`: SQLite database built by the notebook
- `chart1_weight_vs_move.png`, `chart2_long_history.png`, `chart3_contributions_2026.png`: charts

## Tools

Python (pandas, matplotlib), SQLite, Google Colab, GitHub.

Independent portfolio project, not affiliated with BFS.
