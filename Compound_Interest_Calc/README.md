# Compound Interest Calculator

[Español](README_ES.md)

Python notebook that projects how an investment grows with compound interest and compares it with the same money saved without interest.

## What it does
- Asks for an initial amount, an annual interest rate, a time horizon and an annual contribution
- Validates the inputs
- Builds a year-by-year projection, starting at year 0
- Exports the table to `output.csv`
- Plots both scenarios (with and without interest)

## Model
- Interest is compounded annually; the rate is entered as a percentage
- The contribution is added at the **end** of each year, so it starts earning interest the following year
- "Without interest" is the initial amount plus the sum of the contributions
- The difference between both is the interest earned

## Results
Example run: initial amount 200, 5% annual rate, 10 years and 40 contributed per year.

| | Amount |
|---|---|
| With interest | 828.89 |
| Without interest | 600.00 |
| Interest earned | 228.89 |

Interest accounts for about 28% of the final amount, and the gap widens every year because interest is earned on a growing balance.

## Limitations
- Constant interest rate and annual contributions only (no monthly contributions)
- No inflation, fees or taxes
- Educational project, not financial advice

## Planned improvements
- Interactive interface with Streamlit
- Option to choose when contributions are made (start or end of the year)

## Libraries
`pandas`, `matplotlib`

## How to run
1. Requires Python 3.12+
2. `pip install -r requirements.txt`
3. Open `Compound_Interest_Calc.ipynb` in Jupyter (or `Compound_Interest_Calc_ES.ipynb` for the Spanish version)
4. Run all cells and answer the prompts

## Inputs
| Input | Description |
|---|---|
| Initial amount | Starting capital (0 or more) |
| Interest rate | Expected annual rate in % (0 or more) |
| Time | Years to project (whole number, greater than 0) |
| Annual contribution | Amount added each year (0 or more) |
