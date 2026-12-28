# 105 · CFO dashboard: three statements and DuPont (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md)

One page for the year, then the income statement, balance sheet and cash flow statement, all built from **one balanced trial balance**, plus a DuPont tree that explains what moved return on equity. Because every number comes from the same double-entry data, the balance sheet balances and the cash flow ties to cash by construction.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard shows your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`CFO-Dashboard.pbix`](CFO-Dashboard.pbix) and open it. It comes with sample data for a fictional company, so every page works straight away.

### Use your own numbers (about 15 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`CFO-Dashboard.pbix`](CFO-Dashboard.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/105-cfo-dashboard/CFO-Dashboard.pbix), the dashboard
- [`Data-Template.xlsx`](Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/105-cfo-dashboard/Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Your company name, currency (USD, EUR, SAR...), whether to show amounts in units, thousands or millions, and the month your financial year starts |
| Trial Balance | Delete the sample rows, then paste your accounts: code in column A, name in column B, opening balance in column D, and one column per month after that |
| Mapping | List each account once and choose where it belongs (Revenue, Inventories, Trade payables...) from the dropdown. The *Reporting Lines* tab explains every choice |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `CFO-Dashboard.pbix`, then click **Refresh** on the Home tab at the top. After a few seconds every page shows your numbers. Page 6, *Data checks*, should say **All checks passed**.

**Every month after that:** paste the new month into the next empty column of the Trial Balance tab, save the Excel file, open the dashboard and click **Refresh**. You only map new accounts.

### What to paste on the Trial Balance tab

Most accounting systems (ERPs) have a report called "trial balance by period" or "trial balance, net change". Export it to Excel and copy the numbers across.

- **Each month's movement, not the closing balance.** The movement is debit minus credit for that month.
- **Debits positive, credits negative.** If your report has separate debit and credit columns, type `=debit-credit` in each cell.
- **Full amounts, not thousands.** The *Settings* tab decides how they are shown.
- **Leave out the year-end closing entry** (often called period 13): the dashboard moves profit into equity by itself.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Data-Template.xlsx`. Browsers sometimes name a second download `Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Revenue, net profit, EBITDA, operating and free cash flow and ROE for the year against the prior year, with cash and net debt by month and a written summary |
| 2 Income statement | P&L by function with EBITDA as a memo line, margins by month |
| 3 Balance sheet | Year-end against prior year-end, liquidity and leverage ratios, working-capital days (DSO, DIO, DPO) and the cash conversion cycle, with a balance check row |
| 4 Cash flow | Indirect method derived from balance sheet movements, and a bridge from opening to closing cash |
| 5 DuPont | ROE = net margin × asset turnover × equity multiplier, and net margin = tax burden × interest burden × EBIT margin, with a waterfall of what moved ROE and a last-twelve-month trend |
| 6 Data checks | Is the Excel file complete? Months loaded, empty months, accounts not mapped, and a month-by-month check that the trial balance adds up and the balance sheet balances |

![DuPont](images/05-dupont.png)
![Balance sheet](images/03-balance-sheet.png)
![Data checks](images/06-data-checks.png)

## What Power BI adds over the Excel version

- **Three statements from one trial balance.** No linking sheets: profit flows into retained earnings and every cash flow line is the change in one balance sheet line, so the statements cannot drift apart.
- **Change the year, everything moves.** Every page follows one *Financial year* slicer, which opens on the latest year. If the latest year is not finished, it is compared with the same months a year earlier.
- **Any financial year.** Pick the starting month in Settings; years are named after the calendar year they end in.
- **DuPont as a tree, not a table.** Each row multiplies to the row above it, and a waterfall shows how much each driver added to or took from ROE.
- **Rolling views.** Working-capital days and ROE/ROA on a last-twelve-month basis at every month-end.
- **A summary that writes itself** ("What the numbers say") from DAX measures.

## Data model

| Table | Role |
|---|---|
| `GL` | Monthly movements and opening balances, unpivoted from the Trial Balance sheet by Power Query (debit +, credit −) |
| `Accounts` | Your accounts with the reporting line from the Mapping sheet |
| `Reporting Lines` | The 28 standard lines and how each one feeds the income statement, balance sheet and cash flow |
| `Settings` | Company, currency, display unit and financial-year start, from the Settings sheet |
| `DimDate` | Calendar in whole financial years, built from the months loaded |
| `IS Layout`, `BS Layout`, `CF Layout` | Row order and subtotals for each statement |
| `DuPont`, `ROE Bridge`, `Cash Bridge`, `Insights` | Helper tables for the DuPont tree, the waterfalls and the summary |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample ledger the template was filled from.

## Notes

- Sample data for a fictional building-materials distributor, 2023–2026, for illustration only. Its tax line is Saudi zakat; map income tax accounts to the same *Income tax and zakat* line.
- Averages in the ratios use opening and closing balances of the period.
- Finance costs are classified in operating cash flow; dividends are the movement in retained earnings other than profit.

---

<div dir="rtl">

## داشبورد المدير المالي: القوائم الثلاث وتحليل دوبونت (Power BI)

صفحة واحدة للسنة، ثم قائمة الدخل والمركز المالي والتدفقات النقدية، كلها من ميزان مراجعة واحد متوازن، فالميزانية متوازنة والتدفق النقدي بيطابق رصيد النقدية تلقائياً. وصفحة دوبونت بتفصّل العائد على حقوق الملكية لهامش الربح ودوران الأصول والرافعة المالية.

**لبياناتك:** نزّل `CFO-Dashboard.pbix` و`Data-Template.xlsx`، وحط ملف الإكسل في فولدر `C:\FinanceToolkit\`. الصق ميزان المراجعة الشهري، واربط كل حساب ببند من القائمة المنسدلة، وبعدين افتح الـ pbix واضغط Refresh. كل شهر: الصق الشهر الجديد واعمل Refresh.

</div>
