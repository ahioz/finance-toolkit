# 105 · CFO dashboard: three statements and DuPont (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md)

One page for the year, then the income statement, balance sheet and cash flow statement, all built from **one balanced general ledger**, plus a DuPont tree that explains what moved return on equity. Because every number comes from the same double-entry ledger, the balance sheet balances and the cash flow ties to cash by construction.

![Overview](images/01-overview.png)

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Revenue, net profit, EBITDA, operating and free cash flow and ROE for the year against the prior year, with cash and net debt by month and a written summary |
| 2 Income statement | P&L by function with EBITDA as a memo line, margins by month |
| 3 Balance sheet | Year-end against prior year-end, liquidity and leverage ratios, working-capital days (DSO, DIO, DPO) and the cash conversion cycle, with a balance check row |
| 4 Cash flow | Indirect method derived from balance sheet movements, and a bridge from opening to closing cash |
| 5 DuPont | ROE = net margin × asset turnover × equity multiplier, and net margin = zakat burden × interest burden × EBIT margin, with a waterfall of what moved ROE and a last-twelve-month trend |

![DuPont](images/05-dupont.png)
![Balance sheet](images/03-balance-sheet.png)

## What Power BI adds over the Excel version

- **Three statements from one ledger.** No linking sheets: profit flows into retained earnings and every cash flow line is the change in one balance sheet account, so the statements cannot drift apart.
- **Change the year, everything moves.** Every page, ratio and comparison follows one year slicer; the prior year is computed from the same ledger.
- **DuPont as a tree, not a table.** Each row multiplies to the box above it, and a waterfall shows how much each driver added to or took from ROE.
- **Rolling views.** Working-capital days and ROE/ROA on a last-twelve-month basis at every month-end.
- **A summary that writes itself** ("What the numbers say") from DAX measures.

## Data model

Sample data for a fictional building-materials distributor, monthly, 2023–2026, in millions.

| Table | Role |
|---|---|
| `GL` | Monthly balanced postings (debit +, credit −), including opening balances |
| `Accounts` | Chart of accounts with the income statement, balance sheet and cash flow mapping |
| `DimDate` | Calendar |
| `IS Layout`, `BS Layout`, `CF Layout` | Row order and subtotals for each statement |
| `DuPont`, `ROE Bridge`, `Cash Bridge`, `Insights` | Helper tables for the DuPont tree, the waterfalls and the summary |

The CSV files in [`data/`](data/) are the same data the model uses.

## How to use

1. Download `CFO-Dashboard.pbix` and open it in Power BI Desktop (free).
2. Pick the financial year at the top: every page updates.
3. To use your own data, post your trial balance movements in the same `GL` layout and map your accounts in the `Accounts` table.

## Notes

- Sample data only, for illustration.
- Averages in the ratios use opening and closing balances of the year. Zakat in the sample is 2.5% of the higher of the zakat base and adjusted profit, accrued monthly.

---

<div dir="rtl">

## داشبورد المدير المالي: القوائم الثلاث وتحليل دوبونت (Power BI)

صفحة واحدة للسنة، ثم قائمة الدخل والمركز المالي والتدفقات النقدية، كلها من دفتر أستاذ واحد متوازن، فالميزانية متوازنة والتدفق النقدي بيطابق رصيد النقدية تلقائياً. وصفحة دوبونت بتفصّل العائد على حقوق الملكية لهامش الربح ودوران الأصول والرافعة المالية، وبتوضح إيه اللي حرّك العائد عن السنة اللي قبلها. ومعاها أيام رأس المال العامل ودورة التحويل النقدي.

البيانات تجريبية لشركة افتراضية، للتوضيح فقط.

</div>
