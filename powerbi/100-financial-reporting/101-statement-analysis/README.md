# 101 · Financial statement analysis (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/100-financial-reporting/101-financial-statement-analysis/)

> Net income is up 30% in four years, but operating cash flow is down 70%: profit is stuck in receivables and inventory.

How healthy is the company? Five years of income statement, balance sheet and cash flow become 26 ratios, a 0 to 100 health score across six pillars, 13 red-flag rules and a DuPont breakdown of return on equity. Pick any year from a list and every page moves to it, compared with the year before.

**Use it with your own statements:** fill in one Excel file, click Refresh, and the dashboard analyses your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Statement-Analysis.pbix`](Statement-Analysis.pbix) and open it. It comes with sample data for an illustrative industrial company, so every page works straight away.

### Use your own numbers (about 20 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Statement-Analysis.pbix`](Statement-Analysis.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/101-statement-analysis/Statement-Analysis.pbix), the dashboard
- [`Statements-Data-Template.xlsx`](Statements-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/101-statement-analysis/Statements-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Statements-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Statements-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company name, currency, the unit of your figures and the latest fiscal year |
| Statements | Five years of income statement, balance sheet and cash flow, oldest on the left. Expenses as positive numbers; cash outflows as negatives. Subtotals are worked out for you |
| Thresholds | Optional: the Good and Weak level of each ratio, the weight of each pillar and the red-flag limits. Adjust them to your sector |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Statement-Analysis.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Statements-Data-Template.xlsx`. Browsers sometimes name a second download `Statements-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab, fix the rows marked FIX, save, then click Refresh again |
| The balance check fails | Total assets must equal total liabilities plus equity in every year |
| The cash check fails | Closing cash in the cash flow must equal cash on the balance sheet in every year |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Revenue, EBITDA margin, return on equity, net debt / EBITDA, operating cash against net income and the cash conversion cycle; health by pillar, profit against cash, and a written summary |
| 2 Health score | The score of each pillar with its weight and status, the overall score by year, and the pillar scores by year |
| 3 Ratios | All 26 ratios: this year, the year before, the Good and Weak levels, the score, the trend and the status |
| 4 Red flags | The rules that fire for the year, with what happened; the working capital cycle in days; DuPont by year |
| 5 Statements | The five years as entered, with the subtotals, and the common size view |
| 6 Data checks | Is the Excel file complete, does the balance sheet balance and does the cash tie? |

![Health score](images/02-health-score.png)
![Ratios](images/03-ratios.png)
![Red flags](images/04-red-flags.png)

## How the numbers are worked out

**Ratios.** 26 ratios in six pillars: growth (3), profitability (7), liquidity (3), efficiency (5), leverage and solvency (4) and cash flow quality (4). Balance sheet ratios use year-end figures; days use 365 days.

**Score of a ratio.** 100 at or beyond the Good level, 0 at or beyond the Weak level, in a straight line between them. It works both ways, so for days and debt a lower number scores higher.

**Pillars and overall score.** Each pillar is the average of its ratios. The overall score weights the pillars (10% growth, 25% profitability, 15% liquidity, 15% efficiency, 15% leverage, 20% cash flow quality by default). 75 and above is healthy, 50 to 74 stable, 25 to 49 under pressure, below 25 distressed. The first year has no year before it, so it is not scored.

**Red flags.** 13 rules compare the year with the year before or with the first year: profit up while cash falls, operating cash below net income for two years, receivables or inventory growing faster than sales, a longer cash cycle, a lower gross margin, negative free cash flow, debt growing faster than revenue, net debt / EBITDA too high, interest cover or current ratio too low, falling revenue and statements that do not balance.

**DuPont.** Return on equity = net margin × asset turnover × equity multiplier (total assets ÷ equity).

**Common size.** Each income statement line as a share of revenue, and each balance sheet line as a share of total assets.

The ratios, scores and flags are worked out in Power Query when you click Refresh; the year list only chooses which year the pages show.

## Data model

| Table | Role |
|---|---|
| `YearFacts`, `Lines` | The statements by year, with the subtotals, and every line for the statements page |
| `RatioList`, `RatioValues` | The 26 ratios with their thresholds, and their value and score for each year |
| `PillarList`, `PillarScores` | The six pillars with their weights, and their score for each year |
| `FlagList`, `FlagValues` | The 13 rules, and whether each fires in each year with what happened |
| `DuPont`, `InsightRows` | The return on equity breakdown and the written summary |
| `Year Picker`, `Settings`, `DataChecks` | The year list (latest first), the settings and the data checks |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Statements-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample inputs the template was filled from.

## Notes

- Sample data for an illustrative industrial company, figures in SAR millions, for illustration only.
- The numbers match the [Excel version](../../../excel/100-financial-reporting/101-financial-statement-analysis/) of this tool ratio by ratio.
- The Good and Weak levels are general starting points. Set them to your sector before you read the score.

---

<div dir="rtl">

## تحليل القوائم المالية (Power BI)

> صافي الربح زاد 30% خلال أربع سنوات، لكن التدفق النقدي التشغيلي نزل 70%: الربح محبوس في المدينين والمخزون.

ما مدى سلامة الشركة مالياً؟ خمس سنوات من قائمة الدخل والميزانية والتدفقات النقدية تتحول إلى 26 نسبة مالية، ودرجة صحة من 0 إلى 100 على ستة محاور، و13 قاعدة إنذار، وتحليل DuPont للعائد على حقوق الملكية. اختر أي سنة من القائمة فتنتقل كل الصفحات إليها مقارنة بالسنة السابقة.

**لبياناتك:** نزّل `Statement-Analysis.pbix` و`Statements-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات والقوائم المالية لخمس سنوات (وعدّل حدود النسب وأوزان المحاور لو حابب)، ثم افتح الـ pbix واضغط Refresh.

</div>
