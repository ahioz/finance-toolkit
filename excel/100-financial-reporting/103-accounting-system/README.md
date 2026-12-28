# Integrated Accounting System

**النظام المحاسبي المتكامل**

[⬅ All tools](../../../README.md) · [العربية](#arabic)

> Most accounting errors don't come from a lack of skill. They come from the manual steps between the journal and the financial statements.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Accounting_System_EN_AR.xlsx`](Accounting_System_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/100-financial-reporting/103-accounting-system/Accounting_System_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

A complete accounting system in Excel for small and mid-size companies: you enter data in one place, the journal, and everything else builds itself, from the ledger to the VAT return.

### 📒 Setup
- Ready-made 4-level chart of accounts (400 accounts), fully editable
- Customers, suppliers and cost centers with codes
- Opening balances with a balance check

### ✍️ Daily entry
- Journal: one line per account, account name filled automatically
- A check column flags unbalanced entries, invalid or non-posting accounts, missing dates and unknown partners
- American (columnar) journal built automatically from the journal

### 📑 Reports, for any month, quarter or year
- General ledger and customer / supplier statements for any date range
- Receivables and payables aging
- Trial balance, income statement, balance sheet and cash flow statement
- Monthly P&L and the VAT return
- Dashboard with KPIs, top customers, expenses by cost center and integrity checks

### 🔒 Year end
- Closing checklist, closing entries, transfer to retained earnings
- Next year's opening balances, then lock the year in `Settings`

### 📌 Sample case
A fictitious trading company with a full year of entries: net revenue SAR 7.9M, gross margin 34%, net margin 5.7% and a current ratio of 2.35x. The trial balance, balance sheet and cash flow all tie, and the closing checklist passes all seven checks.

Capacity: 3,000 journal lines, 400 accounts, 200 customers, 100 suppliers. 🌐 Arabic / English from one dropdown (`Settings!C4`). Formulas only, no macros. Works in Excel 2010 or later, best in Excel 365. It has no user permissions or audit trail, so it suits small teams.

## Sheet map

| Sheet | What it does |
|---|---|
| `Dashboard` | KPIs, top customers, expenses by cost center, integrity checks |
| `Guide` | How it works, capacity and colour code |
| `Settings` | Language, company, VAT number, report period, year lock |
| `COA` | 4-level chart of accounts |
| `Customers / Suppliers / Cost_Centers` | Master data with codes |
| `Opening_Balances` | Opening balances with a balance check |
| `Journal` | The only daily input: one line per account |
| `American_Journal` | Columnar journal built automatically |
| `Ledger / Partner_Statement` | Account or partner statement for any date range |
| `Aging` | Receivables and payables aging |
| `Trial_Balance` | Trial balance for the report period |
| `Income_Statement / Balance_Sheet / Cash_Flow` | Financial statements |
| `Monthly_PL` | Month-by-month P&L with chart |
| `VAT_Return` | VAT return figures |
| `Closing` | Year-end checklist, closing entries, next-year openings |
| `Lang` | Translation table behind every label |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Settings` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7532733903095197696/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7532734073014738944/)

---

<a id="arabic"></a>

<div dir="rtl">

## النظام المحاسبي المتكامل

> معظم الأخطاء المحاسبية لا تأتي من ضعف الخبرة… بل من الخطوات اليدوية بين دفتر القيود والقوائم المالية.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Accounting_System_EN_AR.xlsx`](Accounting_System_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/100-financial-reporting/103-accounting-system/Accounting_System_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

نظام محاسبي متكامل على Excel للشركات الصغيرة والمتوسطة: تُدخل البيانات في مكان واحد فقط، دفتر القيود، وكل الباقي يُبنى تلقائياً، من الأستاذ العام حتى إقرار ضريبة القيمة المضافة.

### 📒 التجهيز
- شجرة حسابات جاهزة من 4 مستويات (400 حساب) قابلة للتعديل
- أكواد العملاء والموردين ومراكز التكلفة
- الأرصدة الافتتاحية مع فحص التوازن

### ✍️ الإدخال اليومي
- دفتر القيود: سطر لكل حساب، واسم الحساب يظهر تلقائياً
- عمود فحص ينبّه للقيود غير المتوازنة والحسابات غير الصحيحة أو غير الفرعية والتواريخ الناقصة والعملاء أو الموردين غير المعرّفين
- اليومية الأمريكية تُبنى تلقائياً من دفتر القيود

### 📑 التقارير لأي شهر أو ربع أو سنة
- الأستاذ العام وكشوف حساب العملاء والموردين لأي فترة
- أعمار الذمم المدينة والدائنة
- ميزان المراجعة وقائمة الدخل والمركز المالي والتدفقات النقدية
- الأرباح والخسائر الشهرية وإقرار ضريبة القيمة المضافة
- لوحة مؤشرات بأهم الأرقام وأكبر العملاء والمصروفات حسب مركز التكلفة وفحوصات السلامة

### 🔒 إقفال السنة
- قائمة فحوصات الإقفال وقيود الإقفال وترحيل الأرباح المبقاة
- أرصدة افتتاحية للسنة الجديدة، ثم قفل السنة من `Settings`

### 📌 حالة الاختبار
شركة تجارية وهمية بقيود سنة كاملة: صافي الإيرادات 7.9 مليون ريال، ومجمل الربح 34%، وصافي الربح 5.7%، ونسبة التداول 2.35 مرة. ميزان المراجعة والمركز المالي والتدفقات النقدية كلها متطابقة، وقائمة فحوصات الإقفال ناجحة بالكامل.

السعة: 3,000 سطر قيود، و400 حساب، و200 عميل، و100 مورد. 🌐 عربي / إنجليزي من قائمة واحدة (`Settings!C4`). معادلات فقط بدون ماكرو. يعمل على Excel 2010 أو أحدث، والأفضل Excel 365. لا يحتوي على صلاحيات مستخدمين أو سجل تدقيق، لذلك يناسب الفرق الصغيرة.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Dashboard` | المؤشرات وأكبر العملاء والمصروفات حسب مركز التكلفة والفحوصات |
| `Guide` | طريقة العمل والسعة ودليل الألوان |
| `Settings` | اللغة والشركة والرقم الضريبي وفترة التقرير وقفل السنة |
| `COA` | شجرة الحسابات من 4 مستويات |
| `Customers / Suppliers / Cost_Centers` | البيانات الأساسية بالأكواد |
| `Opening_Balances` | الأرصدة الافتتاحية مع فحص التوازن |
| `Journal` | الإدخال اليومي الوحيد: سطر لكل حساب |
| `American_Journal` | اليومية الأمريكية تُبنى تلقائياً |
| `Ledger / Partner_Statement` | كشف حساب أو عميل أو مورد لأي فترة |
| `Aging` | أعمار الذمم المدينة والدائنة |
| `Trial_Balance` | ميزان المراجعة لفترة التقرير |
| `Income_Statement / Balance_Sheet / Cash_Flow` | القوائم المالية |
| `Monthly_PL` | الأرباح والخسائر شهرياً مع رسم |
| `VAT_Return` | أرقام إقرار ضريبة القيمة المضافة |
| `Closing` | فحوصات الإقفال وقيوده وأرصدة السنة الجديدة |
| `Lang` | جدول الترجمة لكل العناوين |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Settings` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
