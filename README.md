# Finance Toolkit

**Free, bilingual (English / Arabic) Excel models and Power BI dashboards for finance teams, organised by finance area.**

<p><img alt="Excel" src="https://img.shields.io/badge/Excel-formulas%20only-217346?logo=microsoftexcel&logoColor=white"> <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-dashboards-F2C811?logo=powerbi&logoColor=black"> <img alt="Languages" src="https://img.shields.io/badge/Language-EN%20%7C%20AR-1f3864"> <img alt="No macros" src="https://img.shields.io/badge/macros-none-lightgrey"> <img alt="License" src="https://img.shields.io/badge/license-CC%20BY%204.0-blue"></p>

[العربية](#arabic) · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)

> 🆕 **[Management Cockpit](excel/100-financial-reporting/106-management-cockpit/)**: paste your monthly trial balance and get one interactive dashboard for management, with year, month, branch, channel and comparison selectors, alerts and a 13-week cash forecast.

Ready-to-use Excel workbooks and Power BI dashboards, each built around a real finance question and shipped with an illustrative sample case. The Excel models run on plain formulas: no macros, no add-ins, nothing to enable, with marked input cells and automatic checks so you know the numbers tie. Each Power BI dashboard reads one Excel template that you fill in, so it works on your own numbers after a single Refresh.

## How this repository is organised

Two top-level folders, one code system. Each **area** has a 3-digit code (100, 200, …) and each **tool** a code inside its area (101, 102, …). The same code means the same topic in both folders: `201` in `excel/` and `201` in `powerbi/` are both budget vs actual.

```
excel/    → workbooks (.xlsx), formulas only
powerbi/  → dashboards (.pbix) with an Excel data template and sample data (CSV)
```

| Code | Area | Excel | Power BI |
|---|---|---|---|
| 100 | Financial reporting | [101 Financial statement analysis](excel/100-financial-reporting/101-financial-statement-analysis/) · [102 Financial distress prediction](excel/100-financial-reporting/102-financial-distress-prediction/) · [103 Accounting system](excel/100-financial-reporting/103-accounting-system/) · [106 Management cockpit](excel/100-financial-reporting/106-management-cockpit/) | [101 Financial statement analysis](powerbi/100-financial-reporting/101-statement-analysis/) · [102 Financial distress prediction](powerbi/100-financial-reporting/102-distress-prediction/) · [104 IFRS 18 income statement](powerbi/100-financial-reporting/104-ifrs18-income-statement/) · [105 CFO dashboard](powerbi/100-financial-reporting/105-cfo-dashboard/) |
| 200 | Budget & planning | [201 Budget & variance analysis](excel/200-budget-planning/201-budget-variance-analysis/) | [201 Budget vs actual vs prior year](powerbi/200-budget-planning/201-budget-vs-actual/) |
| 300 | Cash & working capital | [301 13-week cash flow](excel/300-cash-working-capital/301-cash-flow-13-week/) · [302 Receivables aging & collection](excel/300-cash-working-capital/302-ar-aging-collection-forecast/) | [301 13-week cash flow](powerbi/300-cash-working-capital/301-cash-flow-13-week/) · [302 Receivables aging & collection](powerbi/300-cash-working-capital/302-receivables-collection/) |
| 400 | Profitability & pricing | [401 Break-even & profitability](excel/400-profitability-pricing/401-break-even-profitability/) · [402 Menu engineering](excel/400-profitability-pricing/402-menu-engineering/) | [401 Product & customer profitability](powerbi/400-profitability-pricing/401-product-customer-profitability/) · [402 Menu engineering](powerbi/400-profitability-pricing/402-menu-engineering/) |
| 500 | Investment & valuation | [501 DCF valuation](excel/500-investment-valuation/501-dcf-valuation/) · [502 Feasibility study](excel/500-investment-valuation/502-feasibility-study/) | [501 DCF valuation](powerbi/500-investment-valuation/501-dcf-valuation/) · [502 Feasibility study](powerbi/500-investment-valuation/502-feasibility-study/) |
| 600 | Zakat & tax (KSA) | [601 Zakat calculator](excel/600-zakat-tax-ksa/601-zakat-calculator/) | [601 Zakat calculator](powerbi/600-zakat-tax-ksa/601-zakat-calculator/) |
| 700 | Inventory | [701 Inventory management](excel/700-inventory/701-inventory-management/) | [701 Inventory management](powerbi/700-inventory/701-inventory-management/) |
| 800 | HR & payroll | [801 HR & payroll (KSA)](excel/800-hr-payroll/801-hr-payroll/) | [801 HR & payroll (KSA)](powerbi/800-hr-payroll/801-hr-payroll/) |

## Excel tools

<table>
<tr><td colspan="2" valign="top"><a href="excel/100-financial-reporting/106-management-cockpit/"><img src="assets/13-management-cockpit.jpg" width="100%" alt="Management Cockpit"></a><br><sub>106 · Financial reporting · new</sub><br><b><a href="excel/100-financial-reporting/106-management-cockpit/">Management Cockpit</a></b><br>One interactive dashboard from the trial balance: KPI cards with arrows, revenue bridge, branch ranking, gauges, alerts and a 13-week cash forecast. Year, month, branch, channel and comparison selectors.<br><sub>لوحة قيادة الإدارة</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/100-financial-reporting/101-financial-statement-analysis/"><img src="assets/02-financial-statement-analysis.jpg" width="100%" alt="Financial Statement Analysis Dashboard"></a><br><sub>101 · Financial reporting</sub><br><b><a href="excel/100-financial-reporting/101-financial-statement-analysis/">Financial Statement Analysis Dashboard</a></b><br>26 scored ratios, DuPont, vertical/horizontal analysis, 13 red-flag rules on one page.<br><sub>لوحة تحليل القوائم المالية</sub></td><td width="50%" valign="top"><a href="excel/100-financial-reporting/102-financial-distress-prediction/"><img src="assets/03-financial-distress-prediction.jpg" width="100%" alt="Financial Distress Prediction Models"></a><br><sub>102 · Financial reporting</sub><br><b><a href="excel/100-financial-reporting/102-financial-distress-prediction/">Financial Distress Prediction Models</a></b><br>12 distress models (Altman and others) side by side, combined into one 0-100 risk index.<br><sub>نماذج التنبؤ بالفشل المالي</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/100-financial-reporting/103-accounting-system/"><img src="assets/06-accounting-system.jpg" width="100%" alt="Integrated Accounting System"></a><br><sub>103 · Financial reporting</sub><br><b><a href="excel/100-financial-reporting/103-accounting-system/">Integrated Accounting System</a></b><br>Chart of accounts, journal, ledger, trial balance, financial statements and VAT.<br><sub>النظام المحاسبي المتكامل</sub></td><td width="50%" valign="top"><a href="excel/200-budget-planning/201-budget-variance-analysis/"><img src="assets/05-budget-variance-analysis.jpg" width="100%" alt="Budget & Variance Analysis"></a><br><sub>201 · Budget & planning</sub><br><b><a href="excel/200-budget-planning/201-budget-variance-analysis/">Budget & Variance Analysis</a></b><br>Month / YTD / full-year variances, price-volume-mix and an EBITDA bridge that reconciles.<br><sub>الموازنة وتحليل الانحرافات</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/300-cash-working-capital/301-cash-flow-13-week/"><img src="assets/04-cash-flow-13-week.jpg" width="100%" alt="13-Week Cash Flow Forecast"></a><br><sub>301 · Cash & working capital</sub><br><b><a href="excel/300-cash-working-capital/301-cash-flow-13-week/">13-Week Cash Flow Forecast</a></b><br>Weekly receipts and payments, revolving facility, 3 stress scenarios and forecast vs actual.<br><sub>نموذج التدفقات النقدية لـ 13 أسبوعاً</sub></td><td width="50%" valign="top"><a href="excel/300-cash-working-capital/302-ar-aging-collection-forecast/"><img src="assets/11-ar-aging-collection-forecast.jpg" width="100%" alt="Receivables Aging & Collection Forecast"></a><br><sub>302 · Cash & working capital</sub><br><b><a href="excel/300-cash-working-capital/302-ar-aging-collection-forecast/">Receivables Aging & Collection Forecast</a></b><br>Aging by customer, IFRS 9 expected credit loss, DSO and a 12-week collection forecast with actions.<br><sub>أعمار الديون وتوقع التحصيل</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/400-profitability-pricing/401-break-even-profitability/"><img src="assets/09-break-even-profitability.jpg" width="100%" alt="Break-Even & Profitability Analysis"></a><br><sub>401 · Profitability & pricing</sub><br><b><a href="excel/400-profitability-pricing/401-break-even-profitability/">Break-Even & Profitability Analysis</a></b><br>Contribution by product, break-even, margin of safety, operating leverage, discount and what-if tables.<br><sub>تحليل نقطة التعادل والربحية</sub></td><td width="50%" valign="top"><a href="excel/400-profitability-pricing/402-menu-engineering/"><img src="assets/10-menu-engineering.jpg" width="100%" alt="Menu Engineering for Restaurants & Hotels"></a><br><sub>402 · Profitability & pricing</sub><br><b><a href="excel/400-profitability-pricing/402-menu-engineering/">Menu Engineering for Restaurants & Hotels</a></b><br>Stars, Plowhorses, Puzzles and Dogs by category, target prices and the value of acting on the matrix.<br><sub>هندسة قائمة الطعام للمطاعم والفنادق</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/500-investment-valuation/501-dcf-valuation/"><img src="assets/01-dcf-valuation.jpg" width="100%" alt="DCF Valuation Model"></a><br><sub>501 · Investment & valuation</sub><br><b><a href="excel/500-investment-valuation/501-dcf-valuation/">DCF Valuation Model</a></b><br>5-year FCFF, WACC from CAPM, terminal value two ways, scenarios, sensitivity and a football field.<br><sub>نموذج تقييم الشركات بالتدفقات النقدية المخصومة (DCF)</sub></td><td width="50%" valign="top"><a href="excel/500-investment-valuation/502-feasibility-study/"><img src="assets/13-feasibility-study.jpg" width="100%" alt="Feasibility Study"></a><br><sub>502 · Investment & valuation</sub><br><b><a href="excel/500-investment-valuation/502-feasibility-study/">Feasibility Study</a></b><br>Investment, sales, costs and a bank loan to a 5-year projection, NPV, IRR, payback, break-even, DSCR, what-if cases and a clear verdict.<br><sub>دراسة الجدوى</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/600-zakat-tax-ksa/601-zakat-calculator/"><img src="assets/12-zakat-calculator.jpg" width="100%" alt="Zakat Calculator (ZATCA)"></a><br><sub>601 · Zakat & tax (KSA)</sub><br><b><a href="excel/600-zakat-tax-ksa/601-zakat-calculator/">Zakat Calculator (ZATCA)</a></b><br>Zakat base from the year-end balance sheet under the 1445H regulations: liability placement, deductions, minimum and maximum limits, rate and provision check.<br><sub>حاسبة الزكاة</sub></td><td width="50%" valign="top"><a href="excel/700-inventory/701-inventory-management/"><img src="assets/07-inventory-management.jpg" width="100%" alt="Inventory Management System"></a><br><sub>701 · Inventory</sub><br><b><a href="excel/700-inventory/701-inventory-management/">Inventory Management System</a></b><br>Stock movements, valuation, reorder levels and ABC analysis.<br><sub>نظام إدارة المخازن</sub></td></tr>
<tr><td width="50%" valign="top"><a href="excel/800-hr-payroll/801-hr-payroll/"><img src="assets/08-hr-payroll.jpg" width="100%" alt="HR & Payroll System (KSA)"></a><br><sub>801 · HR & payroll</sub><br><b><a href="excel/800-hr-payroll/801-hr-payroll/">HR & Payroll System (KSA)</a></b><br>Employee records, payroll, GOSI, end-of-service and WPS under Saudi labor law.<br><sub>نظام شؤون العاملين والرواتب</sub></td></tr>
</table>

## Power BI dashboards

Each dashboard opens with sample data. To use your own numbers, fill in its Excel template, save it in `C:\FinanceToolkit\` and click **Refresh**. [All dashboards](powerbi/)

<table>
<tr><td width="50%" valign="top"><a href="powerbi/100-financial-reporting/101-statement-analysis/"><img src="powerbi/100-financial-reporting/101-statement-analysis/images/01-overview.png" width="100%" alt="Financial Statement Analysis (Power BI)"></a><br><sub>101 · Financial reporting</sub><br><b><a href="powerbi/100-financial-reporting/101-statement-analysis/">Financial Statement Analysis</a></b><br>Health score from 26 ratios, red flags and DuPont, for any of five years.<br><sub>لوحة تحليل القوائم المالية</sub></td><td width="50%" valign="top"><a href="powerbi/100-financial-reporting/102-distress-prediction/"><img src="powerbi/100-financial-reporting/102-distress-prediction/images/01-overview.png" width="100%" alt="Financial Distress Prediction (Power BI)"></a><br><sub>102 · Financial reporting</sub><br><b><a href="powerbi/100-financial-reporting/102-distress-prediction/">Financial Distress Prediction</a></b><br>Nine distress models vote; a 0-100 risk index, Piotroski, Beneish and scenarios.<br><sub>التنبؤ بالفشل المالي</sub></td></tr>
<tr><td width="50%" valign="top"><a href="powerbi/100-financial-reporting/104-ifrs18-income-statement/"><img src="powerbi/100-financial-reporting/104-ifrs18-income-statement/images/01-overview.png" width="100%" alt="IFRS 18 Income Statement (Power BI)"></a><br><sub>104 · Financial reporting</sub><br><b><a href="powerbi/100-financial-reporting/104-ifrs18-income-statement/">IFRS 18 Income Statement</a></b><br>The same P&L under IAS 1 and IFRS 18, the transition bridge and the MPM reconciliation.<br><sub>قائمة الدخل وفق IFRS 18</sub></td><td width="50%" valign="top"><a href="powerbi/100-financial-reporting/105-cfo-dashboard/"><img src="powerbi/100-financial-reporting/105-cfo-dashboard/images/01-overview.png" width="100%" alt="CFO Dashboard (Power BI)"></a><br><sub>105 · Financial reporting</sub><br><b><a href="powerbi/100-financial-reporting/105-cfo-dashboard/">CFO Dashboard</a></b><br>Income statement, balance sheet and cash flow from one trial balance, plus a DuPont tree.<br><sub>لوحة المدير المالي</sub></td></tr>
<tr><td width="50%" valign="top"><a href="powerbi/200-budget-planning/201-budget-vs-actual/"><img src="powerbi/200-budget-planning/201-budget-vs-actual/images/01-overview.png" width="100%" alt="Budget vs Actual vs Prior Year (Power BI)"></a><br><sub>201 · Budget & planning</sub><br><b><a href="powerbi/200-budget-planning/201-budget-vs-actual/">Budget vs Actual vs Prior Year</a></b><br>Variances by line, account and cost centre, an EBITDA bridge and price-volume-mix.<br><sub>الموازنة مقابل الفعلي والسنة السابقة</sub></td><td width="50%" valign="top"><a href="powerbi/300-cash-working-capital/301-cash-flow-13-week/"><img src="powerbi/300-cash-working-capital/301-cash-flow-13-week/images/01-overview.png" width="100%" alt="13-Week Cash Flow (Power BI)"></a><br><sub>301 · Cash & working capital</sub><br><b><a href="powerbi/300-cash-working-capital/301-cash-flow-13-week/">13-Week Cash Flow</a></b><br>Weekly cash position, facility use, a stress test and forecast vs actual.<br><sub>التدفقات النقدية لـ 13 أسبوعاً</sub></td></tr>
<tr><td width="50%" valign="top"><a href="powerbi/300-cash-working-capital/302-receivables-collection/"><img src="powerbi/300-cash-working-capital/302-receivables-collection/images/01-overview.png" width="100%" alt="Receivables Aging & Collection (Power BI)"></a><br><sub>302 · Cash & working capital</sub><br><b><a href="powerbi/300-cash-working-capital/302-receivables-collection/">Receivables Aging & Collection</a></b><br>Aging, expected credit loss, DSO and a 12-week collection forecast by customer.<br><sub>أعمار الديون وتوقع التحصيل</sub></td><td width="50%" valign="top"><a href="powerbi/400-profitability-pricing/401-product-customer-profitability/"><img src="powerbi/400-profitability-pricing/401-product-customer-profitability/images/01-overview.png" width="100%" alt="Product & Customer Profitability (Power BI)"></a><br><sub>401 · Profitability & pricing</sub><br><b><a href="powerbi/400-profitability-pricing/401-product-customer-profitability/">Product & Customer Profitability</a></b><br>Margin after discounts, rebates, delivery and the cost of slow payment.<br><sub>ربحية المنتجات والعملاء</sub></td></tr>
<tr><td width="50%" valign="top"><a href="powerbi/400-profitability-pricing/402-menu-engineering/"><img src="powerbi/400-profitability-pricing/402-menu-engineering/images/01-overview.png" width="100%" alt="Menu Engineering (Power BI)"></a><br><sub>402 · Profitability & pricing</sub><br><b><a href="powerbi/400-profitability-pricing/402-menu-engineering/">Menu Engineering</a></b><br>Stars, Plowhorses, Puzzles and Dogs, target prices and the value of acting.<br><sub>هندسة قائمة الطعام</sub></td><td width="50%" valign="top"><a href="powerbi/500-investment-valuation/501-dcf-valuation/"><img src="powerbi/500-investment-valuation/501-dcf-valuation/images/01-overview.png" width="100%" alt="DCF Valuation (Power BI)"></a><br><sub>501 · Investment & valuation</sub><br><b><a href="powerbi/500-investment-valuation/501-dcf-valuation/">DCF Valuation</a></b><br>Value per share from free cash flow and WACC, sensitivity, scenarios and a football field.<br><sub>التقييم بالتدفقات النقدية المخصومة</sub></td></tr>
<tr><td width="50%" valign="top"><a href="powerbi/500-investment-valuation/502-feasibility-study/"><img src="powerbi/500-investment-valuation/502-feasibility-study/images/01-overview.png" width="100%" alt="Feasibility Study (Power BI)"></a><br><sub>502 · Investment & valuation</sub><br><b><a href="powerbi/500-investment-valuation/502-feasibility-study/">Feasibility Study</a></b><br>NPV, IRR, payback, DSCR and what-if cases with a clear verdict.<br><sub>دراسة الجدوى</sub></td><td width="50%" valign="top"><a href="powerbi/600-zakat-tax-ksa/601-zakat-calculator/"><img src="powerbi/600-zakat-tax-ksa/601-zakat-calculator/images/01-overview.png" width="100%" alt="Zakat Calculator (Power BI)"></a><br><sub>601 · Zakat & tax (KSA)</sub><br><b><a href="powerbi/600-zakat-tax-ksa/601-zakat-calculator/">Zakat Calculator</a></b><br>Zakat base step by step under the 1445H regulations, and the provision check.<br><sub>حاسبة الزكاة</sub></td></tr>
<tr><td width="50%" valign="top"><a href="powerbi/700-inventory/701-inventory-management/"><img src="powerbi/700-inventory/701-inventory-management/images/01-overview.png" width="100%" alt="Inventory Management (Power BI)"></a><br><sub>701 · Inventory</sub><br><b><a href="powerbi/700-inventory/701-inventory-management/">Inventory Management</a></b><br>Moving-average stock value, turnover, slow and dead stock, and what to reorder.<br><sub>إدارة المخزون</sub></td><td width="50%" valign="top"><a href="powerbi/800-hr-payroll/801-hr-payroll/"><img src="powerbi/800-hr-payroll/801-hr-payroll/images/01-overview.png" width="100%" alt="HR & Payroll (KSA) (Power BI)"></a><br><sub>801 · HR & payroll</sub><br><b><a href="powerbi/800-hr-payroll/801-hr-payroll/">HR & Payroll (KSA)</a></b><br>Payroll, GOSI, Saudization, leave and end-of-service from the Excel payroll system.<br><sub>شؤون العاملين والرواتب</sub></td></tr>
</table>

## Guides

- **[ERP Guide](https://github.com/ahioz/erp-guide)**: ERP from the start, from setup to the financial statements, with step-by-step guides for Odoo 20, Dynamics 365 Business Central, SAP S/4HANA and Oracle Fusion. English and Arabic.
- **[Accounting Guide](https://github.com/ahioz/accounting-guide)**: free accounting guides, starting with every IFRS number and what it means. English and Arabic.
- **[CMA Study Notes](https://github.com/ahioz/cma-study-notes)**: free, complete study notes for both parts of the CMA exam, with full explanations, worked examples, practice questions with explained answers, and case studies. Download a whole part, one section, or one topic as a PDF, or read online. English and Arabic.

## Design principles

- **One question per model.** Each workbook opens with the decision it supports, not with a template.
- **Inputs are marked.** Change the blue input cells; everything else recalculates.
- **Checks built in.** Balances, reconciliations and bridges are tested automatically on a `Checks` sheet.
- **Bilingual.** Every Excel model switches all labels between English and Arabic from one dropdown (on the `Start` or `Settings` sheet), and every tool page has an Arabic section.
- **Saudi context.** GOSI, Zakat, VAT, WPS and SAR are built in where relevant.

## Quick start

**Excel:** open a tool folder under `excel/`, download the `.xlsx` file (**Download raw file**), open it in Excel 2016 or later (Microsoft 365 recommended; LibreOffice also works for most models), replace the blue inputs with your own figures and read the `Dashboard`.

**Power BI:** open a tool folder under `powerbi/`, download the `.pbix` file and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows). To use your own numbers, follow the steps in that folder's README: fill in the Excel template, put it in `C:\FinanceToolkit\` and click **Refresh**.

## Disclaimer

All company names and figures in the sample cases are illustrative. The models support analysis and are not financial, tax or investment advice; review the assumptions for your own situation.

---

<a id="arabic"></a>

<div dir="rtl">

## مجموعة أدوات المالية: Excel وPower BI

> 🆕 **[لوحة قيادة الإدارة](excel/100-financial-reporting/106-management-cockpit/)**: الصق ميزان المراجعة الشهري واحصل على لوحة تفاعلية واحدة للإدارة، باختيار السنة والشهر والفرع والقناة والمقارنة، مع تنبيهات وتوقع للسيولة لـ 13 أسبوعاً.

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

ملفات Excel ولوحات Power BI جاهزة للاستخدام، كل أداة مبنية حول سؤال مالي حقيقي ومعها حالة اختبار توضيحية. نماذج Excel تعمل بالمعادلات فقط: بدون ماكرو وبدون إضافات، ولكل نموذج منطقة مدخلات باللون الأزرق وفحوصات تلقائية للتأكد من سلامة الأرقام. وكل لوحة Power BI تقرأ ملف Excel واحداً تملؤه ببياناتك، فتعمل على أرقامك بضغطة Refresh.

### أدوات Excel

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
- [لوحة قيادة الإدارة](excel/100-financial-reporting/106-management-cockpit/): لوحة تفاعلية من ميزان المراجعة: مؤشرات بأسهم، وجسر الإيراد إلى الربح، وترتيب الفروع، وتنبيهات، وتوقع السيولة لـ 13 أسبوعاً.
- [نظام إدارة المخازن](excel/700-inventory/701-inventory-management/): حركة المخزون والتقييم وحدود إعادة الطلب وتحليل ABC.
- [نظام شؤون العاملين والرواتب](excel/800-hr-payroll/801-hr-payroll/): بيانات الموظفين والرواتب والتأمينات ومكافأة نهاية الخدمة وحماية الأجور وفق نظام العمل السعودي.
- [هندسة قائمة الطعام للمطاعم والفنادق](excel/400-profitability-pricing/402-menu-engineering/): النجوم وأحصنة العمل والألغاز والكلاب حسب القسم، والأسعار المستهدفة وقيمة تنفيذ الإجراءات.

**🧾 الزكاة والضرائب**

- [حاسبة الزكاة](excel/600-zakat-tax-ksa/601-zakat-calculator/): الوعاء الزكوي من الميزانية الختامية وفق لائحة 1445هـ: توجيه الالتزامات والحسميات والحد الأدنى والأعلى والنسبة ومطابقة المخصص.

### لوحات Power BI

كل لوحات Power BI بصورها في [فولدر powerbi](powerbi/): القوائم المالية والتنبؤ بالفشل المالي وIFRS 18 ولوحة المدير المالي والموازنة والتدفقات النقدية والتحصيل والربحية وهندسة قائمة الطعام والتقييم ودراسة الجدوى والزكاة والمخزون والرواتب.

### الأدلة

- **[دليل أنظمة ERP](https://github.com/ahioz/erp-guide#arabic)**: نظام ERP من البداية، من التكويد حتى القوائم المالية، مع أدلة خطوة بخطوة لأنظمة Odoo 20 وDynamics 365 Business Central وSAP S/4HANA وOracle Fusion. بالعربية والإنجليزية.
- **[دليل المحاسبة](https://github.com/ahioz/accounting-guide#arabic)**: أدلة محاسبية مجانية، أولها كل أرقام IFRS وماذا تعني. بالعربية والإنجليزية.
- **[ملخصات مذاكرة CMA](https://github.com/ahioz/cma-study-notes#arabic)**: ملخصات مجانية كاملة لجزأي امتحان CMA، بشرح كامل وأمثلة محلولة وأسئلة تدريبية بإجابات مشروحة وحالات عملية. حمّل الجزء كاملًا أو قسمًا أو موضوعًا كملف PDF، أو اقرأ أونلاين. بالعربية والإنجليزية.

### طريقة الاستخدام

**Excel:** افتح مجلد الأداة داخل `excel/` وحمّل ملف `.xlsx` (من زر **Download raw file**)، وافتحه على Excel 2016 أو أحدث (يفضل Microsoft 365)، واستبدل المدخلات الزرقاء بأرقامك واقرأ لوحة المؤشرات.

**Power BI:** افتح مجلد اللوحة داخل `powerbi/` وحمّل ملف `.pbix` وافتحه على Power BI Desktop (مجاني). ولبياناتك: املأ ملف Excel الخاص باللوحة، وضعه في `C:\FinanceToolkit\`، واضغط **Refresh**.

### تنبيه

كل أسماء الشركات والأرقام في حالات الاختبار توضيحية. النماذج أدوات للتحليل وليست استشارة مالية أو ضريبية أو استثمارية.

</div>

---

## Author

**Ahmed Hamdy**: Finance Manager · Financial Controller · FP&A, cash flow, Zakat & VAT · Riyadh, KSA

[LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/) · Feedback and suggestions are welcome: open an issue or message me on LinkedIn.

## License

[CC BY 4.0](LICENSE): free to use, share and adapt, including commercially, with attribution: credit Ahmed Hamdy, link to this repository (https://github.com/ahioz/finance-toolkit) and say if you changed anything.
