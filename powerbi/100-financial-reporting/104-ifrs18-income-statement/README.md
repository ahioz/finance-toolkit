# 104 · IFRS 18 income statement (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md)

IFRS 18 replaces IAS 1 for periods beginning on or after **1 January 2027**. The income statement gets five categories (operating, investing, financing, income taxes, discontinued operations), two new required subtotals, and audited disclosure of management-defined performance measures (MPMs). The comparative year has to be re-presented.

This dashboard takes one trial balance and shows the same year both ways, so you can see exactly what moves and why.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard shows your company under IAS 1 and IFRS 18. No Power BI skills needed.

![Overview](images/01-overview.png)

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | How much do operating profit and margins change, and what stays the same? |
| 2 Income statement | Full P&L with a one-click switch between IAS 1 (as reported) and IFRS 18 (re-presented), current vs prior year |
| 3 Transition bridge | Waterfall from IAS 1 operating profit to IFRS 18 operating profit, with every account that moves and the reason |
| 4 MPM note | Adjusted EBITDA reconciled to the IFRS 18 operating profit subtotal, with the income tax and NCI effect of each adjustment |
| 5 Expenses by nature | The IFRS 18 note for entities presenting by function: depreciation, amortisation, employee benefits, impairments and inventory write-downs by line item |
| 6 Drill-down | Decomposition tree of operating costs by segment, unit, function, nature and account |
| 7 Data checks | Is the Excel file complete? Months loaded, empty months, accounts not mapped, and units missing from the Units sheet |

![Income statement](images/02-income-statement.png)
![Transition bridge](images/03-transition-bridge.png)
![Data checks](images/07-data-checks.png)

## What Power BI adds over the Excel version

- **One switch, every page.** IAS 1 / IFRS 18 and the zakat placement are slicers, so all visuals, subtotals and narratives update together.
- **One source of truth.** The statement, the bridge, the MPM note and the nature note all read the same trial balance and mapping, so they always tie. Profit for the year is identical in both views by construction.
- **Drill from total to account** with the decomposition tree and cross-filtering, no extra sheets.
- **Narrative text that updates itself** ("What the numbers say") from DAX measures.
- **Comparatives for free.** Prior year is re-presented with the same mapping, which is what IFRS 18 requires on first application.

## A judgement area: income taxes or operating?

Under IFRS 18 as issued, only taxes within IAS 12 go into the income taxes category. Levies that replace income tax for some entities, such as **zakat in Saudi Arabia**, would fall into operating profit. In July 2026 the IASB tentatively decided to propose an amendment so that such charges go to the income taxes category (exposure draft expected in Q4 2026). The **Zakat placement** slicer shows both outcomes; in this sample it moves operating profit by about 11 million (roughly 11%).

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`IFRS18-Income-Statement.pbix`](IFRS18-Income-Statement.pbix) and open it. It comes with sample data for a fictional group, so every page works straight away. Use the slicers at the top: financial year, segment, presentation and zakat placement.

### Use your own numbers (about 30 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`IFRS18-Income-Statement.pbix`](IFRS18-Income-Statement.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/104-ifrs18-income-statement/IFRS18-Income-Statement.pbix), the dashboard
- [`IFRS18-Data-Template.xlsx`](IFRS18-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/100-financial-reporting/104-ifrs18-income-statement/IFRS18-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `IFRS18-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\IFRS18-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are. (The CFO dashboard, 105, uses `Data-Template.xlsx` in the same folder; the two files live side by side.)

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; light yellow cells are optional.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Your company name, currency, units, thousands or millions, the month your financial year starts, and the income tax rate for Adjusted EBITDA add-backs |
| Units | Optional. Your branches or subsidiaries, their segment and the group's ownership %. Skip it if you report as one company |
| Trial Balance | Income statement accounts only: unit (optional), account code, name, then one column per month |
| Mapping | One row per account. **Column C is the only required choice**: the line the account sits on in your income statement today. Fill columns D, E and F only when the account moves under IFRS 18, needs a nature, or is added back to Adjusted EBITDA |
| Reporting Lines | Explains every choice in the dropdowns |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `IFRS18-Income-Statement.pbix`, then click **Refresh** on the Home tab at the top. After a few seconds every page shows your numbers. Page 7, *Data checks*, should say **All checks passed**.

**Every month after that:** paste the new month into the next empty column of the Trial Balance tab, save the Excel file, open the dashboard and click **Refresh**. You only map new accounts.

### The mapping, in plain words

IFRS 18 is mostly a mapping exercise, so this is where your judgement goes:

- **Column C, current line (IAS 1):** where the account appears in your income statement today, for example *General and administrative expenses*. This alone gives the IAS 1 view.
- **Column D, IFRS 18 line:** leave it empty if the account stays where it is. Pick a line only when it moves: for example, the interest cost of end-of-service benefits that sat in G&A moves to *Interest on employee benefits and provisions* (financing), and rent from investment property moves to *Income from investment property* (investing). Pick *Zakat* for zakat accounts.
- **Column E, nature:** for operating expenses, pick what the cost is (employee benefits, depreciation, amortisation, impairment losses, inventory write-downs...). IFRS 18 asks for these when expenses are shown by function.
- **Column F, Adjusted EBITDA add-back:** D&A, impairment or restructuring, if your management measure adds it back.

### What to paste on the Trial Balance tab

- **Each month's movement, not the year-to-date balance.** The movement is debit minus credit for that month.
- **Debits positive, credits negative:** revenue and other income are negative, expenses positive. If your report has separate debit and credit columns, type `=debit-credit` in each cell.
- **Full amounts, not thousands.** The *Settings* tab decides how they are shown.
- **Leave out the year-end closing entry** (often called period 13).

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\IFRS18-Data-Template.xlsx`. Browsers sometimes name a second download `IFRS18-Data-Template (1).xlsx`: rename it |
| Page 7 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## Data model

| Table | Role |
|---|---|
| `GL` | Monthly movements by account and unit, unpivoted from the Trial Balance tab by Power Query (income +, expense −) |
| `Accounts` | Your accounts with the IAS 1 line, IFRS 18 category and line, function, nature, MPM tag and reclassification reason, worked out from the Mapping tab |
| `Units` | Business unit, segment and group ownership (for NCI), from the Units tab |
| `Settings` | Company, currency, display unit, financial-year start and the tax rate on MPM add-backs |
| `DimDate` | Calendar in whole financial years, built from the months loaded |
| `Layout` | Row order and subtotals for both presentations |
| `IAS 1 Lines`, `IFRS 18 Lines` | The mapping lists and their defaults |
| `Bridge`, `MPM Reconciliation`, `Zakat Placement`, `Insights` | Small helper tables for the bridge, MPM note and switches |

Key measures: `Operating Profit (IAS 1)`, `Operating Profit (IFRS 18)`, `Profit Before Financing and Income Taxes`, `Statement Amount` (drives both layouts), `Bridge Amount`, `MPM Amount`, `MPM Income Tax Effect`, `MPM NCI Effect`, `Operating Expenses by Nature`.

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\IFRS18-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample data the template was filled from.

## Notes

- Sample data only, for illustration. Not accounting advice: classification of specific items depends on your facts, your auditors and the final IASB amendments.
- MPM sample assumptions: income tax effect at 6% of each adjustment (set on the Settings tab); zakat has no income tax effect; NCI comes from the ownership % on the Units tab (80% for the trading units in the sample).

---

<div dir="rtl">

## قائمة الدخل وفق IFRS 18 (Power BI)

معيار IFRS 18 بيحل محل IAS 1 من أول يناير 2027: خمس تصنيفات في قائمة الدخل، ومجموعين فرعيين جدد، وإفصاح مُراجَع للمقاييس المعدّلة من الإدارة (MPM)، وإعادة عرض سنة المقارنة.

اللوحة بتعرض نفس السنة بالطريقتين من نفس دفتر الأستاذ: قائمة الدخل بزرار تبديل بين IAS 1 وIFRS 18، وجسر الربح التشغيلي بكل حساب اتنقل وسببه، ومطابقة Adjusted EBITDA بأثر الضريبة وحقوق الأقلية، وإفصاح المصروفات حسب الطبيعة، وشجرة تحليل لحد مستوى الحساب. وفيها اختيار لمكان الزكاة: في التشغيل (المعيار الحالي) أو في ضرائب الدخل (التعديل المقترح من IASB).

**لبياناتك:** نزّل `IFRS18-Income-Statement.pbix` و`IFRS18-Data-Template.xlsx`، وحط ملف الإكسل في فولدر `C:\FinanceToolkit\`. الصق ميزان المراجعة الشهري لحسابات قائمة الدخل، واختار لكل حساب بنده الحالي (والجديد لو بيتنقل)، وبعدين افتح الـ pbix واضغط Refresh.

البيانات تجريبية لشركة افتراضية، للتوضيح فقط.

</div>
