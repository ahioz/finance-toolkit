# 601 · Zakat calculator (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/600-zakat-tax-ksa/601-zakat-calculator/)

> Equity is 26.8m, but the zakat base is only 9.3m. A Gregorian year still costs 7,227 more than 2.5%, and the books are 39,792 short before closing.

How much zakat is due this year, and is the provision in the books right? The zakat base is built from the year-end balance sheet under the Implementing Regulations (1445H): the liabilities added, the deductions, the minimum and maximum limits, and the rate for the days in the year. This year and last year are shown side by side.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard works out your zakat. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Zakat-Calculator.pbix`](Zakat-Calculator.pbix) and open it. It comes with sample data for a fictional manufacturing company, so every page works straight away. Pick the year from the list at the top.

### Use your own numbers (about 15 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Zakat-Calculator.pbix`](Zakat-Calculator.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/600-zakat-tax-ksa/601-zakat-calculator/Zakat-Calculator.pbix), the dashboard
- [`Zakat-Data-Template.xlsx`](Zakat-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/600-zakat-tax-ksa/601-zakat-calculator/Zakat-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Zakat-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Zakat-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company name, currency, display unit, this and last zakat year, year type (Hijri or Gregorian), days in the year, and the zakat booked in the accounts for each year |
| Balance Sheet | Every closing balance with its zakat code (1 to 7), this year and, if you have it, last year |
| Profit | Book net profit after zakat and tax, and each adjustment: +1 to add (fines, unsupported expenses) or -1 to deduct (dividends already zakated) |
| Codes | What each zakat code means and how it is treated |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Zakat-Calculator.pbix`, then click **Refresh** on the Home tab at the top. Page 5, *Data checks*, should say **All checks passed**.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Zakat-Data-Template.xlsx`. Browsers sometimes name a second download `Zakat-Data-Template (1).xlsx`: rename it |
| Page 5 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| "Out of balance" is not zero | Assets should equal liabilities plus equity. Look for a missing line or a liability coded as an asset |
| Only one year in the list | Last year is optional: fill the *Last year* column to compare the two years |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Zakat due against zakat booked and the top-up (or release), the zakat base, equity, the rate and the extra days, the bridge from equity to the base, this year against last year and a written summary |
| 2 Step by step | The base exactly as the regulations build it, line by line, for both years |
| 3 Balance sheet | Every balance with its zakat code and treatment, and the totals by code |
| 4 Profit adjustments | Book net profit, each adjustment and the adjusted net profit |
| 5 Data checks | Is the Excel file complete? Lines read, codes, balance and last year |

![Step by step](images/02-step-by-step.png)
![Balance sheet](images/03-balance-sheet.png)
![Profit adjustments](images/04-profit-adjustments.png)

## How the numbers are worked out

**Zakat codes.** Each balance is equity and equivalents (1), a non-current or current liability (2, 3), or a non-current or current asset that is deducted (4, 6) or not deducted (5, 7).

**Liabilities added (Art. 25 and 29).** Non-current liabilities, plus any excess of current liabilities over current assets, less the share that finances non-current assets that are not deducted. Current liabilities are added in proportion to the deducted current assets. The total is capped at the deducted assets.

**Zakat base (Art. 21 to 26)** = equity and equivalents + liabilities added + (adjusted − book net profit) − deducted assets.

**Minimum and maximum (Art. 27 and 28).** If the base is below adjusted net profit, a minimum applies. The base can never exceed equity plus the profit adjustments, and never goes below zero.

**Rate (Art. 15).** 2.5% for a Hijri year; 2.5% ÷ days in the Hijri year × days in the zakat year for a Gregorian year (2.5777% for 365 days).

**Provision.** Zakat due less zakat booked: positive means book more before closing, negative means the provision can be released.

All the maths runs in Power Query when you click Refresh, so the pages only pick the year to show.

## Data model

| Table | Role |
|---|---|
| `Results` | Each year: the totals by code, liabilities added, base, rate, zakat, provision and status |
| `StepList`, `StepValues` | The step-by-step lines and their amounts for each year |
| `BalanceLines`, `Adjustments` | The inputs, as read from Excel |
| `Year Picker` | The list at the top of the pages |
| `Bridge`, `Compare`, `Insights`, `Settings` | The chart rows, the comparison rows, the summary and the settings |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Zakat-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample inputs the template was filled from.

## Notes

- Sample data for a fictional manufacturing company, for illustration only.
- A planning tool, not a zakat return: confirm the treatment of each line with your adviser before filing.

---

<div dir="rtl">

## حاسبة الزكاة (Power BI)

> حقوق الملكية 26.8 مليون، لكن الوعاء الزكوي 9.3 مليون فقط. والسنة الميلادية تكلّف 7,227 زيادة عن 2.5%، والمخصص في الدفاتر ناقص 39,792 قبل الإقفال.

كم الزكاة المستحقة هذا العام، وهل المخصص في الدفاتر صحيح؟ الوعاء الزكوي يُبنى من الميزانية الختامية وفق اللائحة التنفيذية (1445هـ): الالتزامات المضافة والحسميات والحد الأدنى والأعلى ونسبة الزكاة حسب أيام السنة، مع مقارنة هذا العام بالعام الماضي.

**لبياناتك:** نزّل `Zakat-Calculator.pbix` و`Zakat-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات وأرصدة الميزانية مع كود الزكاة لكل بند وتعديلات صافي الربح، ثم افتح الـ pbix واضغط Refresh.

</div>
