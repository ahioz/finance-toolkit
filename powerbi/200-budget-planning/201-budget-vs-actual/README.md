# 201 · Budget vs actual vs prior year (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/200-budget-planning/201-budget-variance-analysis/)

> Revenue: +3.6% vs budget. EBITDA: −22.7%. Same company, same 11 months.

Actual against budget and the same months last year, for the month, the year to date or the full year. Every variance is in profit terms, so positive is always favourable, and a dot marks the lines big enough to explain. An optional page splits the gross profit gap into volume, mix, selling prices and unit costs.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard shows your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Budget-vs-Actual.pbix`](Budget-vs-Actual.pbix) and open it. It comes with sample data for a fictional company, so every page works straight away.

### Use your own numbers (about 15 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Budget-vs-Actual.pbix`](Budget-vs-Actual.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/200-budget-planning/201-budget-vs-actual/Budget-vs-Actual.pbix), the dashboard
- [`Budget-Data-Template.xlsx`](Budget-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/200-budget-planning/201-budget-vs-actual/Budget-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Budget-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Budget-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Your company name, currency, display unit (units, thousands or millions), the month your financial year starts, and when a variance is big enough to explain (for example 5% and 50,000) |
| Actuals | Delete the sample rows, then paste your income statement accounts: code in column A, name in B, cost centre in C (optional), and one column per month after that |
| Budget | The budget for the same accounts, one column per month. Type every amount as a **positive** number, income and costs alike |
| Mapping | List each account once and choose its line (Revenue, Cost of sales, Selling and distribution...) from the dropdown. The *Reporting Lines* tab explains every choice |
| Volumes | **Optional.** Units, revenue and cost of sales by product and month, for budget and actual. Fill it in to see price, volume and mix; leave it empty and everything else still works |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Budget-vs-Actual.pbix`, then click **Refresh** on the Home tab at the top. After a few seconds every page shows your numbers. Page 6, *Data checks*, should say **All checks passed**.

**Every month after that:** paste the new month into the next empty column of the Actuals tab, save the Excel file, open the dashboard and click **Refresh**. The dashboard moves to the new month by itself.

### What to paste on the Actuals tab

Most accounting systems (ERPs) have a report called "trial balance by period" or "trial balance, net change". Export it to Excel and copy the numbers across.

- **Each month's movement, not the closing balance.**
- **Debits positive, credits negative**, as the ERP exports them. If your report has separate debit and credit columns, type `=debit-credit` in each cell.
- **Full amounts, not thousands.** The *Settings* tab decides how they are shown.
- **You can paste the full trial balance.** Map balance sheet accounts to *Balance sheet account (not used)* and they are left out.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Budget-Data-Template.xlsx`. Browsers sometimes name a second download `Budget-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| Revenue shows as a cost in the budget | Budget amounts are positive numbers. Remove the minus signs on the Budget tab |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

Every page has the same three controls: **Month / Year to date / Full year**, the **reporting month** (the latest month by default) and the **cost centre**.

| Page | What it answers |
|---|---|
| 1 Overview | Revenue, gross profit, operating expenses, EBITDA and net profit against budget and prior year, an EBITDA bridge from budget to actual, cumulative net profit with the full-year outlook, and a written summary |
| 2 Income statement | The income statement with actual, budget, variance, %, status and prior year. A dot marks a line above both materiality limits |
| 3 Accounts and cost centres | Every account, most unfavourable variance first, and EBITDA by cost centre |
| 4 Monthly trend | Revenue and EBITDA month by month: actual, budget and prior year |
| 5 Price volume mix | From the optional Volumes sheet: how much of the gross profit gap came from volume, mix, selling prices and unit costs, by product |
| 6 Data checks | Is the Excel file complete? Months loaded, accounts not mapped, budget months, cost centres used |

![Income statement](images/02-income-statement.png)
![Price volume mix](images/05-price-volume-mix.png)
![Data checks](images/06-data-checks.png)

## What Power BI adds over the Excel version

- **Your own chart of accounts.** The Excel version works on products and cost lines you type in; this one reads your trial balance and budget account by account.
- **Three views, one click.** Month, year to date and full year. In the full-year view, actual is the outlook: actual to the reporting month plus budget for the rest of the year.
- **Cost centres.** Filter every page by branch, department or project.
- **Prior year beside budget**, from the same Actuals sheet.
- **A summary that writes itself**: the verdict, the biggest drag and help, price-volume-mix, operating costs and the full-year outlook.

## Data model

| Table | Role |
|---|---|
| `Facts` | Actual and budget amounts by month, account and cost centre, unpivoted from the Actuals and Budget sheets by Power Query, with a profit-signed column (income +, costs −) |
| `Accounts` | Your accounts with the reporting line from the Mapping sheet |
| `Cost Centres` | Cost centres used on the Actuals and Budget sheets |
| `Volumes` | Optional units, revenue and cost of sales by product and month |
| `Settings` | Company, currency, display unit, financial-year start and materiality limits |
| `DimDate` | Calendar in whole financial years |
| `Reporting Month`, `View` | The two period controls |
| `PL Layout`, `EBITDA Bridge`, `PVM Bridge`, `Insights` | Row order and helper tables for the statement, the waterfalls and the summary |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Budget-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample data the template was filled from.

## Notes

- Sample data for a fictional Saudi food distributor with three product lines and three cost centres: actuals Jan 2025 to Nov 2026, budget for 2026, for illustration only.
- Price-volume-mix: volume at the budget's average gross profit per unit; mix as each product's budget margin against that average; price and unit cost on actual units. The four effects add up to the gap exactly.
- Variances are not split by cost centre on the price-volume-mix page, because the Volumes sheet is by product for the company as a whole.

---

<div dir="rtl">

## الموازنة مقابل الفعلي مقابل السنة السابقة (Power BI)

> الإيرادات أعلى من الموازنة بـ 3.6%. والـ EBITDA أقل منها بـ 22.7%. نفس الشركة، نفس الـ 11 شهراً.

الفعلي مقابل الموازنة ونفس الشهور من السنة السابقة، للشهر أو من أول السنة أو السنة كاملة. كل انحراف محسوب بأثره على الربح، فالموجب دائماً في صالحك، ونقطة بجانب البنود التي تحتاج تفسيراً حسب حد الأهمية النسبية. وصفحة اختيارية تفصّل فرق مجمل الربح إلى الكمية والمزيج وأسعار البيع وتكلفة الوحدة.

**لبياناتك:** نزّل `Budget-vs-Actual.pbix` و`Budget-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. الصق الفعلي الشهري من ميزان المراجعة، والموازنة بأرقام موجبة، واربط كل حساب ببند من القائمة المنسدلة، ثم افتح الـ pbix واضغط Refresh. كل شهر: الصق الشهر الجديد واضغط Refresh.

</div>
