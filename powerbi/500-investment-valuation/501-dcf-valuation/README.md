# 501 · DCF valuation (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/500-investment-valuation/501-dcf-valuation/)

> 71% of this company's value comes from cash flows after year 5. One point on the WACC moves the value per share by 13% to 17%.

What a company is worth from its free cash flow: five forecast years in three scenarios, a terminal value by perpetuity growth and by exit multiple, a WACC built from CAPM, sensitivity tables, and a football field that sets the DCF next to what listed peers trade at. Change the scenario, the WACC, the terminal growth or the exit multiple from the lists at the top, and every number moves at once.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard values your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`DCF-Valuation.pbix`](DCF-Valuation.pbix) and open it. It comes with sample data for a fictional company, so every page works straight away. Try the Bear scenario, or a WACC one point higher, from the lists at the top.

### Use your own numbers (about 20 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`DCF-Valuation.pbix`](DCF-Valuation.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/500-investment-valuation/501-dcf-valuation/DCF-Valuation.pbix), the dashboard
- [`DCF-Data-Template.xlsx`](DCF-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/500-investment-valuation/501-dcf-valuation/DCF-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `DCF-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\DCF-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas. Rates go in as percentages (6% for 6%).

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company, currency, display unit, valuation date, tax rate, shares outstanding, today's share price, debt, cash, minority interest, terminal growth rate, exit EV/EBITDA multiple, and whether to use mid-year discounting |
| WACC | Risk-free rate, equity risk premium, unlevered beta, target debt to equity, country and size premiums, and pre-tax cost of debt. The WACC is worked out for you, or type your own in *WACC override* |
| History | The last three years: revenue, EBITDA, depreciation, capex, working capital and net income |
| Forecast | Five years for each scenario (Base, Bull, Bear): revenue growth, EBITDA margin, and depreciation, capex and working capital as a % of revenue |
| Peers | **Optional.** EV/EBITDA and P/E of listed companies like yours |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `DCF-Valuation.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

### Good to know

- **The forecast starts the year after the last History year**, growing from its revenue and working capital.
- **Full amounts, not thousands.** The Settings tab decides how they are shown; value per share is always in full currency.
- **Terminal growth must be below the WACC**, or the perpetuity value is infinite. The Checks tab flags it.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\DCF-Data-Template.xlsx`. Browsers sometimes name a second download `DCF-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| The value looks far too high or too low | Check that rates went in as percentages and that the forecast has five years for each scenario |
| The peer bars are empty | Fill in at least one peer on the Peers tab |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

Pages 1 to 5 have the same four lists at the top: **Scenario** (Base, Bull, Bear), **WACC change** (−2 to +2 points), **Terminal growth change** (−1 to +1 point) and **Exit multiple change** (−2x to +2x).

| Page | What it answers |
|---|---|
| 1 Overview | Enterprise value, equity value, value per share against today's price, WACC, terminal value share and the implied exit multiple, with free cash flow by year, the football field and a written summary |
| 2 Forecast | History and the five forecast years, line by line from revenue to free cash flow, with discount factors and present values |
| 3 Valuation | From enterprise value to value per share with both terminal value methods side by side, and how the WACC is built |
| 4 Sensitivity | Value per share for five WACCs by five terminal growth rates, and by five exit multiples (green above today's price, red below), and the three scenarios side by side |
| 5 Peers and football field | The DCF ranges next to the peer EV/EBITDA and P/E ranges, and the value each peer's multiple implies |
| 6 Data checks | Is the Excel file complete? Years of history, forecast rows, peers, and terminal growth below WACC |

![Forecast](images/02-forecast.png)
![Valuation](images/03-valuation.png)
![Sensitivity](images/04-sensitivity.png)
![Peers and football field](images/05-peers-football-field.png)

## How the numbers are worked out

**Free cash flow** = EBIT × (1 − tax) + depreciation − capex − increase in working capital, where EBIT = EBITDA − depreciation and working capital = revenue × its %.

**Discounting.** Each year's cash flow is divided by (1 + WACC)^t, with t − 0.5 under mid-year discounting. The terminal value is discounted from the end of year 5.

**Terminal value.** Perpetuity growth: year-5 free cash flow × (1 + g) ÷ (WACC − g). Exit multiple: year-5 EBITDA × the exit multiple.

**WACC.** Relevered beta = unlevered beta × (1 + (1 − tax) × debt/equity). Cost of equity = risk-free rate + beta × equity risk premium + country and size premiums. WACC = cost of equity × E/(D+E) + pre-tax cost of debt × (1 − tax) × D/(D+E).

**Equity value** = enterprise value − debt + cash − minority interest. **Value per share** = equity value ÷ shares.

**Cross-checks.** The implied exit multiple is the perpetuity terminal value ÷ year-5 EBITDA; the implied growth is the rate at which the exit-multiple terminal value would be a perpetuity. Peer values apply each peer's EV/EBITDA to last year's EBITDA (less net debt) and its P/E to last year's net income.

## Data model

| Table | Role |
|---|---|
| `Forecast` | Five years per scenario: drivers, revenue, EBITDA, depreciation, EBIT, NOPAT, capex, working capital and free cash flow, built in Power Query |
| `History` | The years from the History tab |
| `Years` | History and forecast years, labelled A and F |
| `Peers` | Peer multiples |
| `Settings` | Every setting and the WACC build, from the Settings and WACC tabs |
| `Sens Growth Grid`, `Sens Multiple Grid` | Value per share for 5 × 5 WACC and growth or multiple, for every scenario, worked out in Power Query |
| `Scenarios`, `WACC Change`, `Growth Change`, `Multiple Change` | The lists at the top of the pages |
| `Lines`, `Bridge`, `WACC Lines`, `Methods`, `Scenario Compare`, `Insights` | Row order for the forecast, the bridge, the WACC build, the football field, the scenario table and the summary |

The valuation itself is one DAX pattern, so the lists at the top change every page at once. The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\DCF-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample inputs the template was filled from.

## Notes

- Sample data for the same fictional Saudi food distributor as projects 302 and 401, valued at 31 December 2026, for illustration only. The share price and peer multiples are invented.
- A DCF is only as good as its assumptions: use the sensitivity tables and the football field to show the range, not a single number.

---

<div dir="rtl">

## تقييم الشركات بالتدفقات النقدية المخصومة DCF (Power BI)

> 71% من قيمة هذه الشركة تأتي من التدفقات بعد السنة الخامسة. نقطة واحدة في الـ WACC تحرك قيمة السهم بين 13% و17%.

قيمة الشركة من تدفقها النقدي الحر: خمس سنوات توقعات في ثلاثة سيناريوهات، وقيمة نهائية بطريقة النمو الدائم وبمضاعف الخروج، ومعدل خصم WACC محسوب بنموذج CAPM، وجداول حساسية، ومخطط football field يقارن التقييم بمضاعفات الشركات المشابهة. غيّر السيناريو أو الـ WACC أو النمو أو المضاعف من القوائم أعلى الصفحة فتتغير كل الأرقام فوراً.

**لبياناتك:** نزّل `DCF-Valuation.pbix` و`DCF-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات، ومدخلات الـ WACC، وآخر ثلاث سنوات، ومحركات التوقعات للسيناريوهات الثلاثة، واختيارياً الشركات المشابهة، ثم افتح الـ pbix واضغط Refresh.

</div>
