# 302 · Receivables aging and collection forecast (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/300-cash-working-capital/302-ar-aging-collection-forecast/)

> DSO is 75 days against a best possible 44. Customers pay 31 days late on average, and that ties up SAR 4.1M of cash.

Who owes you, how late they are, how much you may never collect, and what comes in over the next 12 weeks. Paste the open invoices from your ERP: each one is aged, given an expected credit loss (IFRS 9) and placed in the week it is likely to be paid. Every customer gets a rating from A to D and the next action for the collections team.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard shows your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Receivables-Dashboard.pbix`](Receivables-Dashboard.pbix) and open it. It comes with sample data for a fictional company, so every page works straight away. Use the filters at the top of pages 2, 3 and 5 to look at one customer or one age band.

### Use your own numbers (about 15 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Receivables-Dashboard.pbix`](Receivables-Dashboard.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/300-cash-working-capital/302-receivables-collection/Receivables-Dashboard.pbix), the dashboard
- [`AR-Data-Template.xlsx`](AR-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/300-cash-working-capital/302-receivables-collection/AR-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `AR-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\AR-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company name, currency, display unit, the report date (usually the month end), credit sales of the last 12 months for DSO, default payment terms, and the expected loss rate for each age band |
| Invoices | One row per open invoice from your ERP's open items or aging report: customer, invoice, invoice date, due date, amount and paid so far. Type **Yes** in the Disputed column for disputed invoices. Age and age band are worked out for you |
| Customers | **Optional.** Credit limit, payment terms and how many days late each customer usually pays. Customers not listed use the default terms and are assumed to pay on the due date |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Receivables-Dashboard.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

**Every month after that:** change the report date, paste the new open invoices, save the Excel file and click **Refresh**.

### Good to know

- **Only open invoices.** Leave fully paid invoices out. Part-paid invoices go in with the amount paid so far.
- **No due date?** Leave it empty: the dashboard uses the invoice date plus the customer's payment terms.
- **Full amounts, not thousands.** The Settings tab decides how they are shown.
- **The loss rates are a starting point.** Set them from your own write-off history, adjusted for the outlook.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\AR-Data-Template.xlsx`. Browsers sometimes name a second download `AR-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| A loss rate shows 0% on page 6 | The age band names on the Settings tab were changed or a rate is empty. Keep the band names as they are |
| DSO is empty | Type the credit sales of the last 12 months on the Settings tab |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Open receivables, overdue, over 90 days, expected credit loss, DSO and collections expected in 4 weeks, with charts and a written summary |
| 2 Aging | Each customer by age band, and the provision matrix: open amount, loss rate and expected loss for each band |
| 3 Customers | Who to chase first: rating A to D, next action, overdue, oldest invoice, credit limit used |
| 4 Collection forecast | Collections expected week by week for 12 weeks, and a table ready to export to the [13-week cash flow (301)](../301-cash-flow-13-week/) |
| 5 Invoices | Every open invoice with its age, band and expected loss, oldest first |
| 6 Data checks | Is the Excel file complete? Settings read, invoices and customers read, and the loss rate read for each band |

![Aging](images/02-aging.png)
![Customers](images/03-customers.png)
![Collection forecast](images/04-collection-forecast.png)

## How the numbers are worked out

**Age bands.** Days past due at the report date: not due, 1–30, 31–60, 61–90, 91–180, 181–365 and over 365 days.

**Expected credit loss (IFRS 9 simplified approach).** Open amount × the loss rate of its age band. Disputed invoices use the disputed rate instead (50% by default).

**DSO.** Open receivables ÷ credit sales of the last 12 months × 365. *Best possible DSO* counts only invoices not yet due, so the difference is how many days late customers pay on average.

**Rating and next action.**

| Rating | When | Next action |
|---|---|---|
| A | Up to 30 days late | Send a reminder (no action if nothing is overdue) |
| B | 31 to 90 days late | Call this week |
| C | Over 90 days late, or over the credit limit | Hold new orders |
| D | Over 180 days late | Legal or collection agency |

**Collection forecast.** Each invoice is expected on its due date plus the days the customer usually pays late, at its open amount less the expected loss. If that date has already passed, it moves to a later week depending on how late the invoice is: week 1 for 1–30 days late, up to week 8 for 181–365 days. Disputed invoices and invoices over 365 days are left out.

## Use it in the 13-week cash flow

Page 4 has a table in the same columns as the *Receivables* tab of the [13-week cash flow](../301-cash-flow-13-week/): customer, invoice, due date, amount, probability (1 minus the loss rate) and extra days late. Hover over the table, click the three dots (…) and choose **Export data**, then paste the rows into `Cash-Data-Template.xlsx`.

## Data model

| Table | Role |
|---|---|
| `Invoices` | Every open invoice: open amount, days past due, age band, loss rate, expected loss, expected date and week |
| `Customers` | One row per customer: credit limit, terms, usual days late, segment. Customers only on the Invoices tab are added with the defaults |
| `Age Bands` | The 7 bands and the loss rate for each, from the Settings tab |
| `Weeks` | The 12 weeks after the report date |
| `Settings` | Company, currency, unit, report date, credit sales, default terms and disputed rate |
| `Insights` | Row order for the written summary |

Aging, loss rates and expected weeks are worked out in Power Query, so the DAX stays simple. The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\AR-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample data the template was filled from.

## Notes

- Sample data for a fictional Saudi food distributor with 16 customers and 184 open invoices, aged at 30 Nov 2026, for illustration only.
- The loss rates are illustrative. IFRS 9 expects them to reflect your own history and forward-looking information.

---

<div dir="rtl">

## أعمار الديون وتوقع التحصيل (Power BI)

> متوسط أيام التحصيل 75 يوماً، والأفضل الممكن 44. العملاء يدفعون متأخرين 31 يوماً في المتوسط، وهذا يحبس 4.1 مليون ريال من النقدية.

من مدين لك، ومتأخر كم يوماً، وكم قد لا يُحصَّل أبداً، وما المتوقع تحصيله في الـ 12 أسبوعاً القادمة. كل فاتورة مفتوحة تُصنَّف حسب عمرها، ويُحسب لها مخصص الخسائر الائتمانية المتوقعة (IFRS 9)، وتنزل في الأسبوع المتوقع تحصيلها فيه. كل عميل يأخذ تقييماً من A إلى D والإجراء المطلوب معه.

**لبياناتك:** نزّل `Receivables-Dashboard.pbix` و`AR-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات ونسب الخسارة لكل شريحة عمر، والصق الفواتير المفتوحة من نظامك، ثم افتح الـ pbix واضغط Refresh. كل شهر: غيّر تاريخ التقرير والصق الفواتير الجديدة واضغط Refresh.

</div>
