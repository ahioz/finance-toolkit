# 104 · IFRS 18 income statement (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md)

IFRS 18 replaces IAS 1 for periods beginning on or after **1 January 2027**. The income statement gets five categories (operating, investing, financing, income taxes, discontinued operations), two new required subtotals, and audited disclosure of management-defined performance measures (MPMs). The comparative year has to be re-presented.

This dashboard takes one general ledger and shows the same year both ways, so you can see exactly what moves and why.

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

![Income statement](images/02-income-statement.png)
![Transition bridge](images/03-transition-bridge.png)

## What Power BI adds over the Excel version

- **One switch, every page.** IAS 1 / IFRS 18 and the zakat placement are slicers, so all visuals, subtotals and narratives update together.
- **One source of truth.** The statement, the bridge, the MPM note and the nature note all read the same GL and mapping table, so they always tie. Profit for the year is identical in both views by construction.
- **Drill from total to account** with the decomposition tree and cross-filtering, no extra sheets.
- **Narrative text that updates itself** ("What the numbers say") from DAX measures.
- **Comparatives for free.** Prior year is re-presented with the same mapping, which is what IFRS 18 requires on first application.

## A judgement area: income taxes or operating?

Under IFRS 18 as issued, only taxes within IAS 12 go into the income taxes category. Levies that replace income tax for some entities, such as **zakat in Saudi Arabia**, would fall into operating profit. In July 2026 the IASB tentatively decided to propose an amendment so that such charges go to the income taxes category (exposure draft expected in Q4 2026). The **Zakat placement** slicer shows both outcomes; in this sample it moves operating profit by about 11 million (roughly 11%).

## Data model

Star schema, sample data for a fictional industrial and trading group (two segments plus head office, 2024–2026, monthly, in millions).

| Table | Role |
|---|---|
| `GL` | Monthly P&L movements by account and unit (income +, expense −) |
| `Accounts` | Chart of accounts with the IAS 1 line, IFRS 18 category and line, function, nature, MPM tag and reclassification reason |
| `Units` | Business unit, segment, city and group ownership (for NCI) |
| `DimDate` | Calendar |
| `Layout` | Row order and subtotals for both presentations |
| `Bridge`, `MPM Reconciliation`, `Zakat Placement`, `Insights` | Small helper tables for the bridge, MPM note and switches |

Key measures: `Operating Profit (IAS 1)`, `Operating Profit (IFRS 18)`, `Profit Before Financing and Income Taxes`, `Statement Amount` (drives both layouts), `Bridge Amount`, `MPM Amount`, `MPM Income Tax Effect`, `MPM NCI Effect`, `Operating Expenses by Nature`.

The CSV files in [`data/`](data/) are the same data the model uses.

## How to use

1. Download `IFRS18-Income-Statement.pbix` and open it in Power BI Desktop (free).
2. Use the slicers at the top: year, segment, presentation and zakat placement.
3. To use your own data, replace the GL and map your accounts in the `Accounts` table: the mapping columns are the whole IFRS 18 logic.

## Notes

- Sample data only, for illustration. Not accounting advice: classification of specific items depends on your facts, your auditors and the final IASB amendments.
- MPM sample assumptions: income tax effect at 6% of each adjustment; zakat has no income tax effect; NCI is 20% of the trading subsidiary.

---

<div dir="rtl">

## قائمة الدخل وفق IFRS 18 (Power BI)

معيار IFRS 18 بيحل محل IAS 1 من أول يناير 2027: خمس تصنيفات في قائمة الدخل، ومجموعين فرعيين جدد، وإفصاح مُراجَع للمقاييس المعدّلة من الإدارة (MPM)، وإعادة عرض سنة المقارنة.

اللوحة بتعرض نفس السنة بالطريقتين من نفس دفتر الأستاذ: قائمة الدخل بزرار تبديل بين IAS 1 وIFRS 18، وجسر الربح التشغيلي بكل حساب اتنقل وسببه، ومطابقة Adjusted EBITDA بأثر الضريبة وحقوق الأقلية، وإفصاح المصروفات حسب الطبيعة، وشجرة تحليل لحد مستوى الحساب. وفيها اختيار لمكان الزكاة: في التشغيل (المعيار الحالي) أو في ضرائب الدخل (التعديل المقترح من IASB).

البيانات تجريبية لشركة افتراضية، للتوضيح فقط.

</div>
