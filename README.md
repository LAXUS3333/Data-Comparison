# Payment Reconciliation Tool

A small browser-based CSV reconciliation app for comparing a master transaction ledger against payment gateway exports.

## What it does

The app lets you upload:

- `master.csv` - the full internal transaction list
- `bkash.csv` - bKash gateway report
- `nagad.csv` - Nagad gateway report
- `rocket.csv` - Rocket gateway report
- `visa.csv` - VISA gateway report

It compares each gateway report against the matching `Payment Mode` in the master file and shows the transactions that are present in the gateway file but missing from `master.csv`.

If everything matches, the result is shown as a professional `Perfect Match` status.

## How the comparison works

- Master rows are grouped by `Payment Mode`
- Each gateway file is matched against the corresponding payment mode in the master file
- Matching is based on `Transaction ID` in `master.csv`
- Gateway files use `Trnx ID` or `Transaction ID` depending on the exported CSV headers

## CSV format

### `master.csv`

Expected columns:

- `Date`
- `Time`
- `Payment Mode`
- `Transaction ID`
- `Merchant`
- `Amount`

### Gateway files

Expected columns:

- `Date`
- `Time`
- `Trnx ID`
- `Amount`

## How to use

1. Open `index.html` in a web browser.
2. Upload all five CSV files.
3. Click `Compare Files`.
4. Review the summary cards for each gateway.
5. If a gateway has missing entries, click `Show Details` to see the exact unmatched rows.
6. Use `Reset` to clear everything and start again.

## Notes

- This project runs entirely in the browser.
- No backend or build step is required.
- The app uses [Papa Parse](https://www.papaparse.com/) from a CDN to read CSV files.

## Files in this project

- `index.html` - the full UI and comparison logic
- `master.csv` - sample master ledger
- `bkash.csv` - sample gateway export
- `nagad.csv` - sample gateway export
- `rocket.csv` - sample gateway export
- `visa.csv` - sample gateway export
- `prompt.txt` - original product description and requirements
