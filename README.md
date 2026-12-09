# Finance Toolkit

**Free, bilingual (English / Arabic) Excel models and Power BI dashboards for finance teams, organised by finance area.**

<p><img alt="Excel" src="https://img.shields.io/badge/Excel-formulas%20only-217346?logo=microsoftexcel&logoColor=white"> <img alt="Languages" src="https://img.shields.io/badge/Language-EN%20%7C%20AR-1f3864"> <img alt="No macros" src="https://img.shields.io/badge/macros-none-lightgrey"> <img alt="License" src="https://img.shields.io/badge/license-CC%20BY%204.0-blue"></p>

[العربية](#arabic) · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)

13 ready-to-use Excel workbooks and a growing set of Power BI dashboards, each built around a real finance question and shipped with an illustrative sample case. Every model runs on plain Excel formulas: no macros, no add-ins, nothing to enable. Each has a one-page dashboard, clearly marked input cells and automatic integrity checks so you know the numbers tie.

## How this repository is organised

Two top-level folders, one code system. Each **area** has a 3-digit code (100, 200, …) and each **tool** a code inside its area (101, 102, …). The same code means the same topic in both folders: `201` in `excel/` and `201` in `powerbi/` are both budget vs actual.

```
excel/    → workbooks (.xlsx), formulas only
powerbi/  → dashboards (.pbix) with sample data (CSV)
```

| Code | Area | Excel | Power BI |
|---|---|---|---|
| 100 | Financial reporting | [101 Financial statement analysis](excel/100-financial-reporting/101-financial-statement-analysis/) · [102 Financial distress prediction](excel/100-financial-reporting/102-financial-distress-prediction/) · [103 Accounting system](excel/100-financial-reporting/103-accounting-system/) | [101 Financial statement analysis](powerbi/100-financial-reporting/101-statement-analysis/) · [102 Financial distress prediction](powerbi/100-financial-reporting/102-distress-prediction/) · [104 IFRS 18 income statement](powerbi/100-financial-reporting/104-ifrs18-income-statement/) · [105 CFO dashboard](powerbi/100-financial-reporting/105-cfo-dashboard/) |
| 200 | Budget & planning | [201 Budget & variance analysis](excel/200-budget-planning/201-budget-variance-analysis/) | [201 Budget vs actual vs prior year](powerbi/200-budget-planning/201-budget-vs-actual/) |
| 300 | Cash & working capital | [301 13-week cash flow](excel/300-cash-working-capital/301-cash-flow-13-week/) · [302 Receivables aging & collection](excel/300-cash-working-capital/302-ar-aging-collection-forecast/) | [301 13-week cash flow](powerbi/300-cash-working-capital/301-cash-flow-13-week/) · [302 Receivables aging & collection](powerbi/300-cash-working-capital/302-receivables-collection/) |
| 400 | Profitability & pricing | [401 Break-even & profitability](excel/400-profitability-pricing/401-break-even-profitability/) · [402 Menu engineering](excel/400-profitability-pricing/402-menu-engineering/) | [401 Product & customer profitability](powerbi/400-profitability-pricing/401-product-customer-profitability/) · [402 Menu engineering](powerbi/400-profitability-pricing/402-menu-engineering/) |
| 500 | Investment & valuation | [501 DCF valuation](excel/500-investment-valuation/501-dcf-valuation/) · [502 Feasibility study](excel/500-investment-valuation/502-feasibility-study/) | [501 DCF valuation](powerbi/500-investment-valuation/501-dcf-valuation/) · [502 Feasibility study](powerbi/500-investment-valuation/502-feasibility-study/) |
| 600 | Zakat & tax (KSA) | [601 Zakat calculator](excel/600-zakat-tax-ksa/601-zakat-calculator/) | [601 Zakat calculator](powerbi/600-zakat-tax-ksa/601-zakat-calculator/) |
| 700 | Inventory | [701 Inventory management](excel/700-inventory/701-inventory-management/) | [701 Inventory management](powerbi/700-inventory/701-inventory-management/) |
| 800 | HR & payroll | [801 HR & payroll (KSA)](excel/800-hr-payroll/801-hr-payroll/) | [801 HR & payroll (KSA)](powerbi/800-hr-payroll/801-hr-payroll/) |

## Excel tools

<table>
<tr><td width="50%" valign="top"><a href="excel/100-financial-reporting/101-financial-statement-analysis/"><img src="assets/02-financial-statement-analysis.jpg" width="100%" alt="Financial Statement Analysis Dashboard"></a><br><sub>101 · Financial reporting</sub><br><b><a href="excel/100-financial-reporting/101-financial-statement-analysis/">Financial Statement Analysis Dashboard</a></b><br>26 scored ratios, DuPont, vertical/horizontal analysis, 13 red-flag rules on one page.<br><sub>لوحة تحليل القوائم المالية</sub></td><td width="50%" valign="top"><a href="excel/100-financial-reporting/102-financial-distress-prediction/"><img src="assets/03-financial-distress-prediction.jpg" width="100%" alt="Financial Distress Prediction Models"></a><br><sub>102 · Financial reporting</sub><br><b><a href="excel/100-financial-reporting/102-financial-distress-prediction/">Financial Distress Prediction Models</a></b><br>12 distress models (Altman and others) side by side, combined into one 0-100 risk index.<br><sub>نماذج التنبؤ بالفشل المالي</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/100-financial-reporting/103-accounting-system/"><img src="assets/06-accounting-system.jpg" width="100%" alt="Integrated Accounting System"></a><br><sub>103 · Financial reporting</sub><br><b><a href="excel/100-financial-reporting/103-accounting-system/">Integrated Accounting System</a></b><br>Chart of accounts, journal, ledger, trial balance, financial statements and VAT.<br><sub>النظام المحاسبي المتكامل</sub></td><td width="50%" valign="top"><a href="excel/200-budget-planning/201-budget-variance-analysis/"><img src="assets/05-budget-variance-analysis.jpg" width="100%" alt="Budget & Variance Analysis"></a><br><sub>201 · Budget & planning</sub><br><b><a href="excel/200-budget-planning/201-budget-variance-analysis/">Budget & Variance Analysis</a></b><br>Month / YTD / full-year variances, price-volume-mix and an EBITDA bridge that reconciles.<br><sub>الموازنة وتحليل الانحرافات</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/300-cash-working-capital/301-cash-flow-13-week/"><img src="assets/04-cash-flow-13-week.jpg" width="100%" alt="13-Week Cash Flow Forecast"></a><br><sub>301 · Cash & working capital</sub><br><b><a href="excel/300-cash-working-capital/301-cash-flow-13-week/">13-Week Cash Flow Forecast</a></b><br>Weekly receipts and payments, revolving facility, 3 stress scenarios and forecast vs actual.<br><sub>نموذج التدفقات النقدية لـ 13 أسبوعاً</sub></td><td width="50%" valign="top"><a href="excel/300-cash-working-capital/302-ar-aging-collection-forecast/"><img src="assets/11-ar-aging-collection-forecast.jpg" width="100%" alt="Receivables Aging & Collection Forecast"></a><br><sub>302 · Cash & working capital</sub><br><b><a href="excel/300-cash-working-capital/302-ar-aging-collection-forecast/">Receivables Aging & Collection Forecast</a></b><br>Aging by customer, IFRS 9 expected credit loss, DSO and a 12-week collection forecast with actions.<br><sub>أعمار الديون وتوقع التحصيل</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/400-profitability-pricing/401-break-even-profitability/"><img src="assets/09-break-even-profitability.jpg" width="100%" alt="Break-Even & Profitability Analysis"></a><br><sub>401 · Profitability & pricing</sub><br><b><a href="excel/400-profitability-pricing/401-break-even-profitability/">Break-Even & Profitability Analysis</a></b><br>Contribution by product, break-even, margin of safety, operating leverage, discount and what-if tables.<br><sub>تحليل نقطة التعادل والربحية</sub></td><td width="50%" valign="top"><a href="excel/400-profitability-pricing/402-menu-engineering/"><img src="assets/10-menu-engineering.jpg" width="100%" alt="Menu Engineering for Restaurants & Hotels"></a><br><sub>402 · Profitability & pricing</sub><br><b><a href="excel/400-profitability-pricing/402-menu-engineering/">Menu Engineering for Restaurants & Hotels</a></b><br>Stars, Plowhorses, Puzzles and Dogs by category, target prices and the value of acting on the matrix.<br><sub>هندسة قائمة الطعام للمطاعم والفنادق</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/500-investment-valuation/501-dcf-valuation/"><img src="assets/01-dcf-valuation.jpg" width="100%" alt="DCF Valuation Model"></a><br><sub>501 · Investment & valuation</sub><br><b><a href="excel/500-investment-valuation/501-dcf-valuation/">DCF Valuation Model</a></b><br>5-year FCFF, WACC from CAPM, terminal value two ways, scenarios, sensitivity and a football field.<br><sub>نموذج تقييم الشركات بالتدفقات النقدية المخصومة (DCF)</sub></td><td width="50%" valign="top"><a href="excel/500-investment-valuation/502-feasibility-study/"><img src="assets/13-feasibility-study.jpg" width="100%" alt="Feasibility Study"></a><br><sub>502 · Investment & valuation</sub><br><b><a href="excel/500-investment-valuation/502-feasibility-study/">Feasibility Study</a></b><br>Investment, sales, costs and a bank loan to a 5-year projection, NPV, IRR, payback, break-even, DSCR, what-if cases and a clear verdict.<br><sub>دراسة الجدوى</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/600-zakat-tax-ksa/601-zakat-calculator/"><img src="assets/12-zakat-calculator.jpg" width="100%" alt="Zakat Calculator (ZATCA)"></a><br><sub>601 · Zakat & tax (KSA)</sub><br><b><a href="excel/600-zakat-tax-ksa/601-zakat-calculator/">Zakat Calculator (ZATCA)</a></b><br>Zakat base from the year-end balance sheet under the 1445H regulations: liability placement, deductions, minimum and maximum limits, rate and provision check.<br><sub>حاسبة الزكاة</sub></td><td width="50%" valign="top"><a href="excel/700-inventory/701-inventory-management/"><img src="assets/07-inventory-management.jpg" width="100%" alt="Inventory Management System"></a><br><sub>701 · Inventory</sub><br><b><a href="excel/700-inventory/701-inventory-management/">Inventory Management System</a></b><br>Stock movements, valuation, reorder levels and ABC analysis.<br><sub>نظام إدارة المخازن</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/800-hr-payroll/801-hr-payroll/"><img src="assets/08-hr-payroll.jpg" width="100%" alt="HR & Payroll System (KSA)"></a><br><sub>801 · HR & payroll</sub><br><b><a href="excel/800-hr-payroll/801-hr-payroll/">HR & Payroll System (KSA)</a></b><br>Employee records, payroll, GOSI, end-of-service and WPS under Saudi labor law.<br><sub>نظام شؤون العاملين والرواتب</sub></td></tr>
</table>

## Design principles

- **One question per model.** Each workbook opens with the decision it supports, not with a template.
- **Inputs are marked.** Change the blue input cells; everything else recalculates.
- **Checks built in.** Balances, reconciliations and bridges are tested automatically on a `Checks` sheet.
- **Bilingual.** Every model switches all labels between English and Arabic from one dropdown (on the `Start` or `Settings` sheet).
- **Saudi context.** GOSI, Zakat, VAT, WPS and SAR are built in where relevant.

## Quick start

1. Open a tool folder under `excel/` and download the `.xlsx` file (**Download raw file**).
2. Open it in Excel 2016 or later (Microsoft 365 recommended). LibreOffice also works for most models.
3. Replace the blue inputs with your own figures and read the `Dashboard`.

## Disclaimer

All company names and figures in the sample cases are illustrative. The models support analysis and are not financial, tax or investment advice; review the assumptions for your own situation.

---

<a id="arabic"></a>

<div dir="rtl">

## مجموعة أدوات المالية: Excel وPower BI

**نماذج Excel ولوحات Power BI مجانية بالعربي والإنجليزي لفرق المالية، مرتبة حسب المجال المالي.**

### طريقة الترتيب

فولدران رئيسيان: `excel/` للنماذج و`powerbi/` للوحات. لكل مجال كود من 3 أرقام (100، 200، …) ولكل أداة كود داخل مجالها (101، 102، …). نفس الكود يعني نفس الموضوع في الفولدرين: `201` في Excel و`201` في Power BI كلاهما الموازنة مقابل الفعلي.

| الكود | المجال |
|---|---|
| 100 | القوائم والتقارير المالية |
| 200 | الموازنة والتخطيط |
| 300 | السيولة ورأس المال العامل |
| 400 | الربحية والتسعير |
| 500 | الاستثمار والتقييم |
| 600 | الزكاة والضريبة |
| 700 | المخزون |
| 800 | الموارد البشرية والرواتب |

13 ملفاً جاهزاً للاستخدام، كل ملف مبني حول سؤال مالي حقيقي ومعه حالة اختبار توضيحية. كل النماذج تعمل بمعادلات Excel فقط: بدون ماكرو وبدون إضافات. ولكل نموذج لوحة مؤشرات، ومنطقة مدخلات باللون الأزرق، وفحوصات تلقائية للتأكد من سلامة الأرقام.

### الأدوات

**📈 التقييم والتحليل المالي**

- [نموذج تقييم الشركات بالتدفقات النقدية المخصومة (DCF)](excel/500-investment-valuation/501-dcf-valuation/): تدفق نقدي حر لخمس سنوات، WACC بنموذج CAPM، قيمة نهائية بطريقتين، سيناريوهات وحساسية.
- [لوحة تحليل القوائم المالية](excel/100-financial-reporting/101-financial-statement-analysis/): 26 نسبة مالية بدرجات، تحليل DuPont، تحليل رأسي وأفقي، و13 قاعدة إنذار في صفحة واحدة.
- [نماذج التنبؤ بالفشل المالي](excel/100-financial-reporting/102-financial-distress-prediction/): 12 نموذجاً للتنبؤ بالفشل المالي (منها ألتمان) جنباً إلى جنب في مؤشر خطر واحد من 0 إلى 100.
- [دراسة الجدوى](excel/500-investment-valuation/502-feasibility-study/): الاستثمار والمبيعات والتكاليف والقرض حتى توقعات 5 سنوات وصافي القيمة الحالية والعائد والاسترداد والتعادل وتغطية الدين وحالات ماذا لو وحكم واضح.

**💧 التخطيط والنقدية والأداء**

- [نموذج التدفقات النقدية لـ 13 أسبوعاً](excel/300-cash-working-capital/301-cash-flow-13-week/): مقبوضات ومدفوعات أسبوعية، تسهيل بنكي متجدد، 3 سيناريوهات ضغط، ومقارنة التوقع بالفعلي.
- [الموازنة وتحليل الانحرافات](excel/200-budget-planning/201-budget-variance-analysis/): انحرافات الشهر والتراكمي والسنة، تحليل السعر والكمية والمزيج، وجسر EBITDA مطابق.
- [تحليل نقطة التعادل والربحية](excel/400-profitability-pricing/401-break-even-profitability/): هامش المساهمة لكل منتج ونقطة التعادل وهامش الأمان والرافعة التشغيلية وجداول الخصم وماذا لو.
- [أعمار الديون وتوقع التحصيل](excel/300-cash-working-capital/302-ar-aging-collection-forecast/): أعمار الديون لكل عميل ومخصص الخسائر المتوقعة وأيام التحصيل وتوقع التحصيل لـ 12 أسبوعاً مع إجراءات.

**🗂️ أنظمة المحاسبة والعمليات**

- [النظام المحاسبي المتكامل](excel/100-financial-reporting/103-accounting-system/): دليل الحسابات والقيود والأستاذ وميزان المراجعة والقوائم المالية وضريبة القيمة المضافة.
- [نظام إدارة المخازن](excel/700-inventory/701-inventory-management/): حركة المخزون والتقييم وحدود إعادة الطلب وتحليل ABC.
- [نظام شؤون العاملين والرواتب](excel/800-hr-payroll/801-hr-payroll/): بيانات الموظفين والرواتب والتأمينات ومكافأة نهاية الخدمة وحماية الأجور وفق نظام العمل السعودي.
- [هندسة قائمة الطعام للمطاعم والفنادق](excel/400-profitability-pricing/402-menu-engineering/): النجوم وأحصنة العمل والألغاز والكلاب حسب القسم، والأسعار المستهدفة وقيمة تنفيذ الإجراءات.

**🧾 الزكاة والضرائب**

- [حاسبة الزكاة](excel/600-zakat-tax-ksa/601-zakat-calculator/): الوعاء الزكوي من الميزانية الختامية وفق لائحة 1445هـ: توجيه الالتزامات والحسميات والحد الأدنى والأعلى والنسبة ومطابقة المخصص.

### طريقة الاستخدام

1. افتح مجلد الأداة داخل `excel/` وحمّل ملف `.xlsx` (من زر **Download raw file**).
2. افتحه على Excel 2016 أو أحدث (يفضل Microsoft 365).
3. استبدل المدخلات الزرقاء بأرقامك واقرأ لوحة المؤشرات.

### تنبيه

كل أسماء الشركات والأرقام في حالات الاختبار توضيحية. النماذج أدوات للتحليل وليست استشارة مالية أو ضريبية أو استثمارية.

</div>

---

## Author

**Ahmed Hamdy**: Finance Manager · Financial Controller · FP&A, cash flow, Zakat & VAT · Riyadh, KSA

[LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/) · Feedback and suggestions are welcome: open an issue or message me on LinkedIn.

## License

[CC BY 4.0](LICENSE): free to use, share and adapt, including commercially, with attribution.
