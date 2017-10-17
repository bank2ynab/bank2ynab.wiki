YNAB documentation: [File Based Importing](https://www.youneedabudget.com/fbi/):

* QFX and OFX (recommended)
* QIF
* CSV (last resort!)

## CSV import

We're going to choose CSV because only some banks might offer QFX or QIF formats while most banks offer CSV either as default or as fallback.

Suggestion: Let's sort this alphabetically by country, then alphabetically by bank name.

**Note:** Column headers in YNAB are named `date, payee, category, memo, outflow, inflow`. Use the same labels for the import columns, and use `skip` or anything else for irrelevant columns.

Country | Bank name | Bank export file pattern | Bank export format | col1 | col2 | col3 | col4 | col5 | col6 | col7 | col8 | col9 | col10 | col11 | col12 | col13 | col14 | col15 | col16 | col17 | col18 | col19
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
Austria | Raiffeisen Konto | elbi_umsaetze_*.csv | Date | Payee | skip | Amount | skip | Timestamp
Austria | Raiffeisen VISA | finstatus_*.csv | csv | Date | Payee | Outflow | Inflow | skip
Germany | ["SpaKa" from heysl](https://github.com/heysl/csv-camt2ynab/blob/master/csv-camt2ynab.py) | ? | csv | Auftragskonto | Buchungstag | Valutadatum | Buchungstext | Verwendungszweck | Beguenstigter/Zahlungspflichtiger | Kontonummer | BLZ | Betrag | Waehrung | Info
Ireland (Republic)| [Bank of Ireland](https://github.com/nocalla/transaction_csv_cleanup/blob/master/transaction_csv_cleanup.py) | TransactionExport.csv | csv | Date | Payee | Outflow | Inflow | Running Balance
Nederland | [Rabobank from canassa](https://github.com/canassa/rabobank-ynab/blob/master/convert.py) | ? | csv | iban | currency | interest_date | by_af_code | amount | against_bill | to_name | book_date | book_code | filler | desc_1 | desc_2 | desc_3 | desc_4 | desc_5 | desc_6 | end_to_end_id | id_to_account | mandate_id
USA | Simple.com from [spuder](https://github.com/spuder/simple-ynab/blob/master/tests/sample-data.csv) | ? | csv | Date | Timestamp | skip | Amount | skip | skip | Raw description | Description | skip | skip

