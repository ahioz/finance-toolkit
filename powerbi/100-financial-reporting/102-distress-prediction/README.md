# 102 · Financial distress prediction (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/100-financial-reporting/102-financial-distress-prediction/)

> In FY2021 only one model signalled distress. By FY2025 seven of nine do, the Altman Z-score has fallen from 3.51 to 1.02, and the composite risk index stands at 78/100.

Is the company at risk of failing? Nine published distress models run side by side on five years of statements: Altman (Z, Z' or Z''), Springate, Taffler, Grover, Zmijewski, Ohlson, Fulmer, Sherrod and Kida. Their votes are combined into one 0 to 100 risk index. Piotroski F-Score checks financial strength, Beneish M-Score screens for earnings manipulation, and four scenarios show what would move the result. Pick any year from a list and every page moves to it.

**Use it with your own statements:** fill in one Excel file, click Refresh, and the dashboard runs every model on your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Distress-Prediction.pbix`](Distress-Prediction.pbix) and open it. It comes with sample data for an illustrative industrial company, so every page works straight away.

### Use your own numbers (about 20 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Distress-Prediction.pbix`](Distress-Prediction.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/102-distress-prediction/Distress-Prediction.pbix), the dashboard
- [`Distress-Data-Template.xlsx`](Distress-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/102-distress-prediction/Distress-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Distress-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Distress-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company name, currency, the unit of your figures, the latest fiscal year, whether the company is listed and its sector (these two pick the Altman version), the exchange rate to USD and the tax or zakat rate |
| Statements | Five years of income statement, balance sheet, cash flow and market data, oldest on the left. Expenses, capital expenditure and dividends as positive numbers. Unlisted company: leave the share price at zero |
| Models | Optional: the cut-off of each model and its weight in the risk index. The defaults come from the original papers |
| Scenarios | Optional: the assumptions of the four what-if scenarios |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Distress-Prediction.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Distress-Data-Template.xlsx`. Browsers sometimes name a second download `Distress-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab, fix the rows marked FIX, save, then click Refresh again |
| Altman Z looks far too low for a private company | Set *Publicly listed?* to No: the dashboard then uses Z', which needs no share price |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | The risk index, how many models signal distress, Altman, Piotroski, Beneish and operating cash flow; the index and the vote by year, and a written summary |
| 2 Altman | The five ratios behind the score, the score against its cut-offs by year, the three versions side by side, and what it takes to reach the safe zone |
| 3 Models | Every model's score by year, coloured by its verdict; the cut-off and weight of each; the vote and the risk index by year |
| 4 Piotroski and Beneish | The nine yes/no tests of financial strength and the eight earnings manipulation indices, by year |
| 5 Scenarios | Four what-if scenarios with their effect on profit, ratios and four models, and the effect of revenue from -30% to +30% on the Altman score |
| 6 Data checks | Is the Excel file complete? |

![Altman](images/02-altman.png)
![Models](images/03-models.png)
![Scenarios](images/05-scenarios.png)

## How the numbers are worked out

**Altman.** Z = 1.2 X1 + 1.4 X2 + 3.3 X3 + 0.6 X4 + 1.0 X5 (safe above 2.99, distress below 1.81) for listed manufacturers, with X4 at market value of equity. Z' (private, safe above 2.9, distress below 1.23) and Z'' (non-manufacturing, safe above 2.6, distress below 1.1) use book equity. X1 working capital, X2 retained earnings, X3 EBIT, X5 sales, each over total assets; X4 equity over total liabilities.

**The other models.** Springate S (distress below 0.862), Taffler T (safe above 0.3, distress below 0.2), Grover G (safe from 0.01, distress at or below -0.02), Zmijewski (probit, distress above 50%), Ohlson O-score (logit, distress above 50%, needs the year before), Fulmer H (distress below 0), Sherrod (five classes, 4 and 5 are distress), Kida (distress below 0). Each equation is the one in the original paper.

**Composite risk index.** Each model scores safe 0, grey 50 and distress 100. The index is their weighted average: Altman counts twice, Kida not at all by default because it flags distress for most healthy companies too. Below 33 is low risk, 33 to 67 medium, above 67 high.

**Piotroski F-Score.** Nine yes/no tests against the year before: return on assets, operating cash flow, accruals, leverage, liquidity, new shares, gross margin and asset turnover. 8 to 9 is strong, 0 to 2 weak.

**Beneish M-Score.** Eight indices (receivables, gross margin, asset quality, sales growth, depreciation, SG&A, leverage, accruals). Above -1.78 deserves a closer look; it is a screen, not proof.

**Scenarios.** Each one changes the year you pick: revenue, gross margin, operating costs, new borrowing and its interest, an equity injection and the share price. Profit flows through to cash and equity. The sensitivity moves revenue alone at the same gross margin.

**Path to the safe zone.** The Altman gap, then the extra EBIT or the extra working capital that would close it on its own. It is a guide to the size of the gap, not a plan.

Every model runs in Power Query when you click Refresh; the year list only chooses which year the pages show. Ohlson and Fulmer scale total assets to USD with the exchange rate on the Settings sheet; Ohlson also uses the US price index on the Statements sheet.

## Data model

| Table | Role |
|---|---|
| `YearFacts` | One row a year: the risk index, the vote, Altman, Piotroski, Beneish, net income and operating cash |
| `ModelList`, `ModelValues` | The nine models with their weight and cut-off, and their score and verdict for each year |
| `AltVars`, `AltVersions`, `AltVersionValues`, `AltPath` | The Altman ratios, the three versions and the path to the safe zone |
| `PiotRows`, `BenRows`, `ConsRows` | Piotroski tests, Beneish indices and the vote by year |
| `ScenarioList`, `ScenItems`, `ScenValues`, `ScenModelItems`, `ScenModelValues` | The scenarios and their results |
| `SensSteps`, `SensItems`, `SensValues` | The revenue sensitivity |
| `Year Picker`, `InsightRows`, `Settings`, `DataChecks` | The year list (latest first), the written summary, the settings and the data checks |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Distress-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample inputs the template was filled from.

## Notes

- Sample data for an illustrative industrial company, figures in SAR millions, for illustration only.
- The numbers match the [Excel version](../../../excel/100-financial-reporting/102-financial-distress-prediction/) of this tool model by model.
- These models come from research on samples of companies, mostly in the US. Read them together, and with the five-year trend, before drawing a conclusion.

---

<div dir="rtl">

## التنبؤ بالفشل المالي (Power BI)

> في 2021 كان نموذج واحد فقط يشير للخطر. في 2025 أصبحت سبعة من تسعة، ونزلت درجة ألتمان من 3.51 إلى 1.02، ووصل مؤشر الخطر المركب إلى 78 من 100.

هل الشركة معرضة للفشل؟ تسعة نماذج منشورة تعمل جنباً إلى جنب على خمس سنوات من القوائم المالية: ألتمان (Z أو Z' أو Z'') وسبرينجيت وتافلر وجروفر وزميجوسكي وأولسون وفولمر وشيرود وكيدا، وتُجمع نتائجها في مؤشر خطر واحد من 0 إلى 100. ومعها مؤشر بيوتروسكي للقوة المالية، ونموذج بنيش لكشف احتمال التلاعب في الأرباح، وأربعة سيناريوهات توضح ما الذي يغيّر النتيجة. اختر أي سنة من القائمة فتنتقل إليها كل الصفحات.

**لبياناتك:** نزّل `Distress-Prediction.pbix` و`Distress-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات (ومنها هل الشركة مدرجة وطبيعة نشاطها) والقوائم المالية لخمس سنوات وبيانات السوق، ثم افتح الـ pbix واضغط Refresh.

</div>
