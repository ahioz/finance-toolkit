# 502 · Feasibility study (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/500-investment-valuation/502-feasibility-study/)

> The café earns a 19% return on paper. The bank would still say no in year 1, and a 10% price cut makes the whole project unfeasible.

Will a new project pay back? Five years of operation from your investment, sales and costs: profit, cash flow, NPV, IRR, payback, break-even and the loan the bank will lend, with a clear verdict. Every what-if case you list (price, units, unit cost, fixed costs, investment) is run through the whole plan, so you can see how much can go wrong.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard studies your project. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Feasibility-Study.pbix`](Feasibility-Study.pbix) and open it. It comes with sample data for a fictional café, so every page works straight away. Pick another case from the list at the top.

### Use your own numbers (about 20 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Feasibility-Study.pbix`](Feasibility-Study.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/500-investment-valuation/502-feasibility-study/Feasibility-Study.pbix), the dashboard
- [`Feasibility-Data-Template.xlsx`](Feasibility-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/500-investment-valuation/502-feasibility-study/Feasibility-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Feasibility-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Feasibility-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas. Rates go in as percentages (7.5% for 7.5%).

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Project name, currency, display unit, first year, working days, sales ramp-up in years 1 and 2, growth, price increase, cost inflation, tax or zakat, required return, payback target, the bank's minimum DSCR, the loan (share, rate, term, grace period) and an optional exit value |
| Investment | Each item before opening: amount, useful life and type (fixed asset, pre-operating, inventory) |
| Sales | Each product: units per day at full capacity, price and unit cost |
| Costs | Fixed costs per month, and costs that are a % of sales |
| Cases | The what-if cases: a % change in price, units, unit cost, fixed costs or investment. Keep the first row as Base at 0% |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Feasibility-Study.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Feasibility-Data-Template.xlsx`. Browsers sometimes name a second download `Feasibility-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| Payback says "over 5 years" | Operating cash flow does not pay back the investment within five years; the exit value is not counted in payback |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | The verdict and why, investment, NPV, project and owners' IRR, payback, debt service cover in year 1 and break-even sales per day, with cash flow by year, NPV by case and a written summary |
| 2 Projection | The five years line by line: revenue, costs, EBITDA, depreciation, interest, net profit, project and owners' cash flow, and the loan |
| 3 Funding and loan | What the money is spent on, the loan schedule, and the debt service cover each year against the bank's minimum |
| 4 What-if cases | Every case side by side: NPV, IRR, payback, cover and verdict |
| 5 Sales and costs | The products and costs the plan is built on |
| 6 Data checks | Is the Excel file complete? Items, products, costs and cases read |

![Projection](images/02-projection.png)
![Funding and loan](images/03-funding-loan.png)
![What-if cases](images/04-what-if-cases.png)

## How the numbers are worked out

**Sales.** Units per day at full capacity × working days × ramp-up (year 1 and year 2, then 100%, then growing from year 4) × price, rising each year. Unit costs and fixed costs rise with inflation.

**Cash flow.** Project cash flow = EBITDA − tax on operating profit, plus the exit value in year 5. The investment is paid at the start. Owners' cash flow is after interest, loan repayments and tax, with the equity paid at the start.

**Loan.** The loan share of the investment, with interest only during the grace period and equal repayments after it.

**Returns.** NPV at the required return. IRR found by bisection. Payback and discounted payback from operating cash flow, without the exit value.

**Debt service cover (DSCR)** = EBITDA ÷ (interest + repayment) of the year.

**Break-even sales per day** = year-3 fixed costs ÷ contribution margin ÷ working days.

**Verdict.** *Not feasible* if NPV is zero or negative. *Feasible* if NPV is positive, payback is within the target and the cover never falls below the bank's minimum. Otherwise *Feasible with conditions*, with the reasons.

All the maths runs in Power Query when you click Refresh, so the pages only pick the case to show.

## Data model

| Table | Role |
|---|---|
| `CaseYears` | Every case, year by year: the projection, cash flows and loan |
| `CaseResults` | Every case: investment, funding, NPV, IRRs, payback, cover, break-even and verdict |
| `Investment`, `Products`, `Costs` | The inputs, as read from Excel |
| `Case Picker` | The list at the top of the pages |
| `Years`, `Lines`, `Insights`, `Settings` | Year labels, projection rows, the summary and the settings |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Feasibility-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample inputs the template was filled from.

## Notes

- Sample data for a fictional specialty café and roastery in Riyadh opening in 2027, for illustration only.
- A feasibility study is a decision tool, not a forecast: test the cases that would hurt most before you commit.

---

<div dir="rtl">

## دراسة الجدوى (Power BI)

> الكافيه يحقق عائداً 19% على الورق، لكن البنك سيرفض في السنة الأولى، وخفض السعر 10% يجعل المشروع كله غير مجدٍ.

هل سيسترد المشروع الجديد أمواله؟ خمس سنوات تشغيل من الاستثمار والمبيعات والتكاليف: الربح والتدفق النقدي وصافي القيمة الحالية ومعدل العائد الداخلي وفترة الاسترداد ونقطة التعادل وقدرة المشروع على سداد القرض، مع حكم واضح. وكل حالة "ماذا لو" تمر على الخطة كلها لترى كم يمكن أن يسوء الوضع.

**لبياناتك:** نزّل `Feasibility-Study.pbix` و`Feasibility-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات والاستثمار والمنتجات والتكاليف وحالات "ماذا لو"، ثم افتح الـ pbix واضغط Refresh.

</div>
