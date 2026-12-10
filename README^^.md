# Accounting & Financial Analytics Portfolio
![Accounting Journal Entries](https://www.lifeder.com/wp-content/uploads/2018/12/Asientos-de-diario-696x435.jpg)
**Python | Pandas | NumPy | Matplotlib | Seaborn | Plotly | Excel | ReportLab**

## Project Overview

This repository contains two Python-based accounting analytics dashboards developed to automate accounting data processing, financial analysis, journal entry validation, and accounting controls.

The project combines traditional bookkeeping principles with Python programming and financial data analysis.

The main objective is to demonstrate practical accounting knowledge and the ability to transform accounting records into structured financial reports and automated control procedures.

---

# 1. Balance Sheet Analysis

## Overview

The Balance Sheet Analysis dashboard processes company accounting data imported from Excel and performs account balance calculations, financial statement analysis, and accounting consistency checks.

### Implemented Features

- Excel accounting data import.
- Chart of Accounts normalization.
- Parent and detail account identification.
- Opening and closing balance verification.
- Debit and Credit turnover analysis.
- APCR account classification.
- Revenue and expense calculation.
- Net profit calculation.
- Assets and liabilities analysis.
- VAT credit and debit verification.
- Bank account balance monitoring.
- CSV report generation.

### Implemented Accounting Calculations

**Account Balance**

Closing Balance = Opening Balance + Debit Turnover − Credit Turnover

**Revenue**

Revenue = Credit Turnover − Debit Turnover

**Expenses**

Expenses = Debit Turnover − Credit Turnover

**Net Profit**

Net Profit = Revenue − Expenses

**VAT Position**

Net VAT = Output VAT − Input VAT

### Planned Financial Analysis Extensions

- Trial Balance generation by individual account.
- Gross Profit and Gross Margin analysis.
- Working Capital calculation.
- Current Ratio.
- Net Profit Margin.
- Financial performance indicators.

### Project Objective

To demonstrate how Python can support general accounting, financial statement analysis, account balance verification, and financial reporting automation.

---

# 2. Journal Entries Analysis

## Overview

The Journal Entries Analysis dashboard focuses on accounting transaction inspection, journal entry controls, duplicate detection, and automated accounting reports.

It uses Python and Pandas to process journal entry data imported from Excel.

### Implemented Features

- Excel journal entry import.
- Accounting data inspection.
- Account code identification.
- Document number analysis.
- Registration date analysis.
- Duplicate value detection.
- Potential duplicate row identification.
- Progressive registration analysis.
- Counting different registration progressives by document and account code.
- PDF accounting report generation.

### Implemented Accounting Controls

**Duplicate Value Detection**

Identifies repeated values within accounting data columns.

**Potential Duplicate Transaction Detection**

Identifies records sharing the same document date and amount.

**Progressive Registration Analysis**

Counts the number of different registration progressives associated with each document and account code.

### Planned Accounting Control Extensions

- Debit and Credit validation per journal entry.
- Document-level accounting balance verification.
- Advanced duplicate transaction detection.
- Missing document and progressive number detection.
- Unusual posting date analysis.
- Bank reconciliation.
- Accounting exception reporting.

### Project Objective

To demonstrate how Python can automate bookkeeping controls, identify potential accounting inconsistencies, and support journal entry validation and audit procedures.

---

# 3. Future Development

The project will progressively incorporate additional accounting and financial analytics features:

| Area | Planned functionality |
|---|---|
| Financial Analysis | Profitability and liquidity ratios |
| General Ledger | Trial Balance and account reconciliation |
| Journal Entries | Automated accounting validation |
| Audit Analytics | Duplicate and anomaly detection |
| Bank Reconciliation | Bank statement matching |
| Accounts Receivable | Customer aging and DSO |
| Accounts Payable | Supplier aging and outstanding liabilities |

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Streamlit
- ReportLab
- Excel / OpenPyXL

