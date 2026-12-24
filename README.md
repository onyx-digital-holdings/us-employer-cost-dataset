# US Employer Cost Dataset 2026-2027 (Hiring Cost Atlas)

What does an employee really cost a US employer, on top of pay? This dataset collects, for all 50 states, the District
of Columbia, 12 cities with their own rules and the federal level, every official input needed to answer that:

- Federal payroll taxes: Social Security (rate and wage base, 2026 and 2027), Medicare, FUTA and credit-reduction states.
- State unemployment insurance (SUTA): new-employer rate and taxable wage base.
- State employer-paid programs: paid family and medical leave, temporary disability (employer shares and size thresholds).
- State unemployment insurance by industry: new-employer rates by sector (NAICS) where the state sets them.
- Workers' compensation: state premium index per $100 of payroll.
- Employer health coverage: average premiums and employee contributions by state (single and family).
- Paid sick leave mandates: accrual rate and yearly caps by employer size.
- Minimum wage: state and city rates for 2026 and the 2027 rates already announced.
- City rules: local payroll taxes and charges (e.g. NYC MCTMT, Denver OPT, Jersey City payroll tax, Portland TriMet).

Use it to look up the minimum wage by state or city, the SUTA wage base and new-employer rate of every state, the
FICA and FUTA parameters, or to model what an employee costs in each state.

**840 values, 64 jurisdictions. Every value has its official source URL, the publishing agency, the effective date and
the date it was last verified.** 62 of them are 2027 rows no agency has
announced yet: their value is empty, never estimated.

Interactive version, calculator and methodology: **[Hiring Cost Atlas by LeadChange Group](https://leadchangegroup.com/research/hiring-cost-atlas/)**
· Employee cost calculator: https://leadchangegroup.com/tools/employee-cost-calculator/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23587547.svg)](https://doi.org/10.5281/zenodo.23587547)

Also on [Kaggle](https://www.kaggle.com/datasets/leadchangegroup/us-employer-cost-2026-2027-hiring-cost-atlas),
[Hugging Face](https://huggingface.co/datasets/leadchangegroup/us-employer-cost-2026-2027) and
[Zenodo](https://doi.org/10.5281/zenodo.23587547). API specs (OpenAPI 3.1), Postman collections and the 2027 payroll
calendar: [us-payroll-compliance-data](https://github.com/onyx-digital-holdings/us-payroll-compliance-data).

Years covered: 2024–2027 · version 2026.12.24

## Files

| File | Content |
|---|---|
| `CHANGELOG.md` | What changed in each version |
| `us-employer-cost-2026-2027.csv` | One row per value (long format) |
| `us-employer-cost-2026-2027.json` | Same data with column descriptions, license and citation |
| `datapackage.json` | Frictionless Data descriptor |

## Columns

| Column | Description |
|---|---|
| `jurisdiction` | State (two-letter code), city or `US` |
| `jurisdiction_type` | `federal`, `state` or `city` |
| `year` | Calendar year the value applies to |
| `measure` | What the value is (e.g. `sui_new_employer_rate`, `minimum_wage`, `social_security_wage_base`) |
| `value` | The number |
| `unit` | `percent`, `usd`, `usd_per_100_payroll`, `usd_per_hour`, `usd_per_month`, `hours`, `employees` |
| `effective` | Date the value applies from (or the survey or study edition) |
| `carried_from_prior_year` | `1` when the 2027 value is not announced yet and the 2026 value is in `value_2026_in_effect` |
| `carried_from_2026` | Same as `carried_from_prior_year`, under the column's earlier name |
| `source_url` | Official page the value comes from |
| `publisher` | Agency that publishes it |
| `verified_at` | Day the value was last checked against its source |
| `state_fips` | Two-digit FIPS code of the state, as text (`00` = United States) |
| `status_2027` | On 2027 rows: `announced`, `set_by_law` or `not_announced` (value left empty, never estimated) |
| `value_2026_in_effect` | On a `not_announced` 2027 row: the 2026 value in force |

## Who each rate applies to

Each row holds one general rate, and its `measure` name does not show every condition. These are the main
ones that change what an employer owes, checked on December 24, 2026:

- **State minimum wage, small employers.** In the [U.S. Department of Labor's table](https://www.dol.gov/agencies/whd/minimum-wage/state) the state rate
  applies to employers with 2 or more employees in Michigan and Vermont, 4 or more in Arkansas, Illinois and
  Nebraska, and 6 or more at one location in West Virginia. Montana and Ohio list a lower rate for some businesses
  under a yearly sales limit.
- **New York and Oregon.** New York's state row ($16.00 in 2026 and 2027) leaves out New York City, Long Island and
  Westchester, where [the rate is $17.00](https://dol.ny.gov/minimum-wage-0). Oregon's is the standard rate: the Portland metro area and the
  non-urban counties have their own.
- **Saint Paul and Chicago.** Saint Paul's 2027 row ($17.02) is for businesses with 101 or more employees; from January 1
  to June 30, 2027 the city sets [$16.37 for 6 to 100 employees and $14.25 for 5 or fewer](https://www.stpaul.gov/news/announcing-city-saint-paul-minimum-wage-rates-2027). Chicago's rate is for
  employers with 4 or more employees.
- **Minnesota Paid Leave.** The 0.22% row (`mn_paid_leave_employer_rate_1_30_employees`) needs two things: 30 or fewer
  employees, and an average wage at or below 150% of the state average
  ([Minn. Stat. § 268B.14](https://www.revisor.mn.gov/statutes/cite/268B.14)). If either fails, the employer's minimum share is 0.44%.
- **State unemployment rates.** A `sui_new_employer_rate` row whose source is the U.S. Department of Labor is the base rate, and
  some states add an assessment on the same wages: [0.55% in South Dakota](https://dlr.sd.gov/ra/businesses/), 0.2% in the District of Columbia and
  0.16% in Maine. Rows with a `sui_surcharge_` measure already list theirs apart.

## Load it

```python
import pandas as pd

df = pd.read_csv("us-employer-cost-2026-2027.csv", dtype={"state_fips": str})
mw = df[(df.measure == "minimum_wage") & (df.year == 2027)].dropna(subset=["value"])
print(mw.nlargest(5, "value")[["jurisdiction", "value", "effective", "source_url"]])
```

## Updates

Values are re-checked against their official sources on a schedule and the live version updates when an agency
changes a figure (2027 rates are added as states announce them). The most current data is always at
https://leadchangegroup.com/research/hiring-cost-atlas/data.csv and through the free read-only API at
https://leadchangegroup.com/api/hiring-cost-atlas/v1/states/.

## Need it in your product or updated automatically?

The data in this dataset stays free under CC BY 4.0 (commercial use included, with credit). If you need the same
sourced values inside your software or kept current for you, LeadChange Group sells them separately:

- **[Data API](https://leadchangegroup.com/data/api/?utm_source=github&utm_medium=dataset&utm_campaign=open-data&utm_content=us-employer-cost-dataset)**: minimum wages (state and city), payroll tax parameters, paid-leave rates, the payroll
  calendar and rule changes, as JSON with `source_url` and `verified_at`. Free sandbox · Builder $49/month ·
  Pro $199/month (adds change webhooks).
- **[2027 State & Local Payroll Tax Rates File](https://leadchangegroup.com/2027-payroll-rates-file/?utm_source=github&utm_medium=dataset&utm_campaign=open-data&utm_content=us-employer-cost-dataset)**: for accounting firms and employers, the state and
  local payroll values that change on Jan. 1, 2027, in Excel and CSV with the source and check date on every row.
  $149 (employer, or a firm with up to 10 clients) or $490 (accounting firm, up to 100), one-time.
- **[Compliance Alerts](https://leadchangegroup.com/employer-law-alerts/?utm_source=github&utm_medium=dataset&utm_campaign=open-data&utm_content=us-employer-cost-dataset)**: an email when a minimum wage or payroll tax rule changes where you have
  staff. Free for one location; $29/month for 3 work locations.
- **Commercial licensing**: [API license and terms](https://leadchangegroup.com/data/api/license/?utm_source=github&utm_medium=dataset&utm_campaign=open-data&utm_content=us-employer-cost-dataset); for production use or redistribution agreements,
  write to hello@leadchangegroup.com.

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use, share and adapt, including commercially, with
attribution. Please cite as:

> LeadChange Research Team, "Hiring Cost Atlas", LeadChange Group, 2026, https://leadchangegroup.com/research/hiring-cost-atlas/ (DOI: 10.5281/zenodo.23587547)

Estimates for planning only; not tax or legal advice. Found an error? Tell us through the correction link on the
atlas page.
