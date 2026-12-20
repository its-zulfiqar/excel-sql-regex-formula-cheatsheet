# Essential Excel, Google Sheets, SQL & Regex Cheat Sheet (2026)

A curated reference of production-ready formulas, window functions, and regular expressions for data analysts and spreadsheet users.

## 1. Excel & Google Sheets
- **Multi-Criteria Lookup:** `=XLOOKUP(1, (A2:A100="North")*(B2:B100="Paid"), C2:C100, "Not Found")`
- **Date Range Sum:** `=SUMIFS(D2:D100, B2:B100, ">="&G1, B2:B100, "<="&G2)`
- **Running Total:** `=SUM($C$2:C2)`
- **Flag Duplicates:** `=IF(COUNTIF($A$2:A2, A2)>1, "Duplicate", "Unique")`

## 2. SQL Analytics & Deduplication
- **Find Duplicate Rows:** `SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;`
- **Rank Per Group:** `SELECT customer_name, country, spend, DENSE_RANK() OVER (PARTITION BY country ORDER BY spend DESC) AS rnk FROM customers;`

## 3. Regex Patterns
- **Email Validation:** `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`
- **ISO Date (YYYY-MM-DD):** `^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$`

---

### Interactive Sandbox & Live Formula Tester
Want to test these formulas on editable sample rows or generate custom Excel, SQL, DAX, Python, and Regex expressions in plain English?
- **Live Formula & SQL Sandbox:** [LiveFormulaLab](https://liveformulalab.com)
- **72 Formula, SQL & Regex Guides:** [LiveFormulaLab Formula Library](https://liveformulalab.com/library/)
- **Interactive Regex Tester:** [Live Regex Tester](https://liveformulalab.com/regex-tester/)

### Featured Tutorials & Guides
- [5 Essential Excel, SQL & Regex Patterns That Save Hours Every Week (DEV Community)]([https://dev.to](https://dev.to/zulfiqar_llmrush/5-essential-excel-sql-regex-patterns-that-save-hours-every-week-mg7))

