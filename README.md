# Personal spending forecasting

My Main Challenge explores whether historical spending can help forecast next week's purchases. The longer-term aim is to support realistic budgeting and savings planning. This first iteration forecasts spending only; it does not calculate an account balance or savings.

## First iteration

The initial dataset was provided by my stakeholder, my boyfriend. The private bank export contains 2,097 transactions. All 351 incoming credits remain in the local cleaned data, but the model target includes only outgoing card and iDEAL/Wero debit purchases. It represents gross purchases before refunds, not all expenses. Uncertain transfers are flagged for review.

I aggregate purchases into 104 complete Monday-Sunday weeks. The model uses weekly spending indexed by date, with no external predictors. This notebook contains data source, preparation, a small EDA, one ARIMA(1,0,0) trial and evaluation against a historical-mean baseline.

The first 83 weeks form the initial training history; the later 21 weeks are evaluated with rolling one-week forecasts. ARIMA achieved 3.5% lower MAE than the baseline in this retrospective run. Both methods miss large spending peaks. This one-person experiment does not establish performance for other people.

## Files

- `Iteration_1_Personal_spending_forecasting.ipynb`: notebook with code, explanations, EDA graphs and evaluated outputs.
- `Iteration_1_Personal_spending_forecasting.html`: downloadable HTML preview; download and open locally to view it.
- `Data_Preparation_Report.pdf`: separate explanation of the dataset checks and preparation changes.
- `requirements.txt`: Python packages used for this iteration.

## Private data and reproduction

The bank export, cleaned transaction files, transfers for review and euro-valued financial outputs are not included. Displayed spending and errors are indexed using the training mean = 100. Indexed charts still show relative spending patterns; they are not anonymised individual-level research data.

To rerun with authorised access to the original export:

1. Install Python 3.12 and run `python -m pip install -r requirements.txt`.
2. Put the semicolon-separated bank export at `data/raw/transactions.csv` relative to the notebook.
3. The required columns are `Date` (YYYYMMDD), `Amount (EUR)` (decimal comma), `Debit/credit` and `Code`. The notebook's coverage and week boundaries are specific to this export and must be reviewed for another dataset.
4. Open the notebook with Jupyter and run the cells in order. It writes private prepared CSV files under `data/processed/`, which Git ignores.

The saved outputs can be read without the private CSV. The original experiment cannot be independently rerun from this repository alone because its data is private. No synthetic data is presented as real stakeholder data.

## Next steps

Review transfers, refunds and excluded payments with my stakeholder, expand the dataset, and continue the Domain Understanding research before deciding whether extra predictors are useful.

I used AI support for code and explanations.