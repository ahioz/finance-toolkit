# 301 · 13-week cash flow forecast (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/300-cash-working-capital/301-cash-flow-13-week/)

> Same company, same sales. Customers pay 2 weeks late, and the full SAR 3M facility is no longer enough.

Week by week from today: cash in, cash out, the facility drawn to keep your minimum cash, and the weeks where it gets tight. Open customer invoices and supplier bills land in the week they are due by themselves, and three buttons show what happens if customers pay late, sales fall or suppliers are paid later.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard shows your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Cash-Flow-13-Week.pbix`](Cash-Flow-13-Week.pbix) and open it. It comes with sample data for a fictional company, so every page works straight away. Click the buttons at the top to try the stress test.

### Use your own numbers (about 20 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Cash-Flow-13-Week.pbix`](Cash-Flow-13-Week.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/300-cash-working-capital/301-cash-flow-13-week/Cash-Flow-13-Week.pbix), the dashboard
- [`Cash-Data-Template.xlsx`](Cash-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/300-cash-working-capital/301-cash-flow-13-week/Cash-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Cash-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Cash-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in. **Every amount is a positive number:** the cash line decides whether money comes in or goes out.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company name, currency, display unit, the first day of week 1, cash in the bank today, the minimum cash you want to keep, and your overdraft or revolving facility limit |
| Forecast | Everything not yet invoiced, week by week: collections on new sales, purchases, payroll, rent, VAT and zakat, loan instalments, capex. Pick the cash line from the dropdown |
| Receivables | Open customer invoices from your aging report: customer, invoice, due date, amount, and how likely it is to be paid (100% if sure). Each one lands in the week it is due |
| Payables | Open supplier bills: supplier, bill, due date, amount, and a "pay on" date if you plan to pay on another day |
| Actuals | **Optional.** What really came in and went out each week, in the same layout as the Forecast tab, to see how accurate the forecast was |
| Cash Lines | The list of cash lines and what goes on each one |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Cash-Flow-13-Week.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

**Every week after that:** move the first day of week 1 forward on the Settings tab, paste the new open invoices and bills, update the forecast, save the Excel file and click **Refresh**.

### Good to know

- **Do not forecast the overdraft or revolving facility.** The dashboard draws it to keep your minimum cash and repays it as soon as cash allows.
- **Overdue invoices and bills count in week 1.** If a customer is unlikely to pay, lower its collection probability rather than deleting the invoice.
- **Full amounts, not thousands.** The Settings tab decides how they are shown.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Cash-Data-Template.xlsx`. Browsers sometimes name a second download `Cash-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| A cost shows as money in | Every amount is positive; check the cash line picked for that row |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

Pages 1 to 3 have the same three buttons: **Customers pay** (on time, 1, 2 or 4 weeks late), **Sales** (as forecast, −10%, −20%) and **Pay suppliers** (on time, 1 or 2 weeks later). Every number and chart moves at once, without a Refresh.

| Page | What it answers |
|---|---|
| 1 Overview | Opening cash, the lowest week-end cash, peak facility use, weeks on the facility, any funding gap and cash at week 13, with charts and a written summary |
| 2 Weekly cash flow | Every cash line week by week, then opening cash, money in and out, facility drawn or repaid, closing cash and headroom |
| 3 Stress test | Base case against the stress test, week by week and side by side |
| 4 Receivables and payables | Open invoices and bills by the week they fall due, overdue amounts, and what may not come in |
| 5 Forecast vs actual | From the optional Actuals tab: forecast against actual by week and by cash line, with forecast accuracy |
| 6 Data checks | Is the Excel file complete? Rows read from each tab and cash lines not recognised |

![Weekly cash flow](images/02-weekly-cash-flow.png)
![Stress test](images/03-stress-test.png)
![Receivables and payables](images/04-receivables-payables.png)

## What Power BI adds over the Excel version

- **Open invoices and bills place themselves** in the week they are due, weighted by the chance of collection.
- **Stress test with one click**, on every page, instead of three fixed scenarios.
- **Forecast vs actual by cash line**, not just in total.

## How the facility works

Each week-end, the dashboard works out the cash you would have without the facility, then draws just enough to keep the minimum buffer, up to the limit. When cash recovers, the facility is repaid first. If even the full limit is not enough, the shortfall shows as a **funding gap**. The facility is not forecast by hand, so it can never be double-counted.

## Data model

| Table | Role |
|---|---|
| `Facts` | Every weekly amount: forecast and actual lines, plus open invoices and bills within 13 weeks (probability-weighted), with a signed column (in +, out −) |
| `Open Items` | All open invoices and bills with due dates, probabilities and the week they land in |
| `Weeks` | The 13 weeks from the first day of week 1 |
| `Cash Lines` | The 12 cash lines: in or out, and which ones the stress buttons move |
| `Settings` | Company, currency, unit, week 1, opening cash, buffer and facility, from the Settings tab |
| `Collection Delay`, `Sales Change`, `Supplier Timing` | The three stress buttons |
| `Position Layout`, `Stress Compare`, `Insights` | Row order and helper tables for the cash position, the comparison and the summary |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Cash-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample data the template was filled from.

## Notes

- Sample data for a fictional Saudi wholesale food distributor: forecast made on 15 Nov 2026 for 13 weeks, actuals for the first 3 weeks, for illustration only.
- Sales −10% reduces customer receipts only; supplier payments stay as forecast, which is the prudent view.
- Cash pushed past week 13 by a delay drops out of the 13 weeks.

---

<div dir="rtl">

## التدفقات النقدية لـ 13 أسبوعاً (Power BI)

> نفس الشركة ونفس المبيعات. لو تأخر العملاء أسبوعين فقط، لا يكفي التسهيل البنكي بالكامل (3 ملايين ريال).

النقدية أسبوعاً بأسبوع من اليوم: الداخل والخارج، والتسهيل المسحوب للحفاظ على الحد الأدنى للنقدية، والأسابيع الحرجة. فواتير العملاء والموردين المفتوحة تنزل وحدها في أسبوع استحقاقها، وثلاثة أزرار توضح أثر تأخر العملاء أو انخفاض المبيعات أو تأجيل الدفع للموردين.

**لبياناتك:** نزّل `Cash-Flow-13-Week.pbix` و`Cash-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات، والفواتير المفتوحة للعملاء والموردين، وباقي البنود أسبوعياً بأرقام موجبة، ثم افتح الـ pbix واضغط Refresh. كل أسبوع: حرّك أول يوم في الأسبوع الأول وحدّث الفواتير واضغط Refresh.

</div>
