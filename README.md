# U.S. Auto Loan Interest Tax Deduction (IRS Schedule 1-A) & 50-State Car Sales Tax Benchmark — 2026

[![DOI](https://zenodo.org/badge/github/1481856701.svg)](https://doi.org/10.5281/zenodo.24774295)

Open, machine-readable dataset covering **50 popular 2026 U.S. vehicles** (final-assembly status, U.S. assembly plants, VIN WMI/plant codes, and estimated Year-1 Schedule 1-A interest tax savings) and **all 51 U.S. jurisdictions** (50 states + Washington, D.C. auto sales tax rates, trade-in tax credit rules, and Section 179 heavy-SUV limits).

- **DOI (Zenodo Archive)**: [10.5281/zenodo.24774295](https://doi.org/10.5281/zenodo.24774295)
- **Interactive Deduction Calculator & Live NHTSA VIN Checker**: [https://carfinancelab.com/](https://carfinancelab.com/)
- **Open Data Hub & Methodology**: [https://carfinancelab.com/open-data/](https://carfinancelab.com/open-data/)
- **50-State Sales Tax & Trade-In Matrix**: [https://carfinancelab.com/sales-tax/](https://carfinancelab.com/sales-tax/)
- **License**: [CC BY 4.0](LICENSE)

---

## What's Included

| File | Records | Description |
| :--- | ---: | :--- |
| `data/us-auto-loan-deduction-eligible-cars-2026.csv` | 50 vehicles | 2026 models across 18 makes: average MSRP, typical 60-month loan & APR, Year-1 interest estimate, assembly status (`us_only`, `mixed_vin_required`, `mostly_imported`), U.S./non-U.S. plants, VIN 1st/11th codes, and direct simulator URL. |
| `data/us-auto-loan-deduction-eligible-cars-2026.json` | Full schema | Structured JSON benchmark including statutory IRS Schedule 1-A limits, Section 179 rules, all 50 vehicles, and all 51 state tax profiles. |
| `data/us-50-state-car-sales-tax-trade-in-2026.csv` | 51 jurisdictions | All 50 states + D.C.: state base rate, average combined rate, trade-in credit rule (`full_credit`, `no_credit`, `capped_credit`), trade-in/sales tax caps, rebate taxability, and $45k car / $15k trade-in benchmark tax savings. |

## Key Statutory Parameters (Tax Years 2025–2028)

- **IRS Schedule 1-A Annual Deduction Cap**: Up to **$10,000/year** in qualified passenger-vehicle loan interest (new personal-use vehicles under 14,000 lbs GVWR with **final assembly in the United States**).
- **MAGI Phase-Out Thresholds**: $100,000–$150,000 (Single) / $200,000–$250,000 (Married Filing Jointly), phasing out at $200 per $1,000 over threshold.
- **2026 Section 179 Heavy SUV Limit**: $32,000 cap (for vehicles >6,000 lbs GVWR) + 100% Bonus Depreciation eligibility where applicable.

## Quick Start (Python)

```python
import pandas as pd

cars = pd.read_csv("data/us-auto-loan-deduction-eligible-cars-2026.csv")
us_only = cars[cars["assembly_status"] == "us_only"]
print(
    us_only[["make", "model", "category", "est_year1_interest_usd", "est_year1_tax_savings_if_us_built_22pct_usd"]]
    .sort_values("est_year1_tax_savings_if_us_built_22pct_usd", ascending=False)
    .head(10)
    .to_string(index=False)
)
```

## Citation

If you use this dataset in research, journalism, or automotive finance modeling, please attribute **CarFinanceLab** (CC BY 4.0) or use the `CITATION.cff` file in this repository:

> CarFinanceLab (2026). *U.S. Auto Loan Interest Deduction (Schedule 1-A) & 50-State Car Sales Tax Benchmark Dataset (2026)*. Available at https://carfinancelab.com/open-data/

## Disclaimer

Informational benchmark dataset only; not individualized tax, legal, or lending advice. Always verify a specific vehicle's final assembly location via its 17-character VIN using the U.S. DOT NHTSA vPIC database and consult a qualified CPA.
