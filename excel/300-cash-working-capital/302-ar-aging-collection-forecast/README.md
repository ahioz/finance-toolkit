# Receivables Aging & Collection Forecast

**أعمار الديون وتوقع التحصيل**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/300-cash-working-capital/302-receivables-collection/) · [العربية](#arabic)

> Customers paying 33 days late can tie up SAR 5.2M of your cash.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`AR_Aging_Collection_Forecast_EN_AR.xlsx`](AR_Aging_Collection_Forecast_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/300-cash-working-capital/302-ar-aging-collection-forecast/AR_Aging_Collection_Forecast_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

An aging report tells you who owes what. It does not tell you when the cash will arrive, or how much of it never will.

### 📥 Inputs
- Open invoices pasted from the ERP: customer, date, amount, paid so far, disputes
- Customer master: credit limit, payment terms and how late each one usually pays
- Report date and the rate for each aging bucket

### 📊 Aging & provision
- Aging by invoice and by customer, from not due to over 365 days
- Expected credit loss provision (IFRS 9 simplified approach)
- DSO, best possible DSO and average days delinquent
- The cash tied up by late payment

### 🔍 Collection forecast
- Expected payment date for every invoice, based on the customer's own history
- 12-week collection forecast, ready for the 13-week cash flow
- The amount not expected to be collected, including disputes

### 🚩 One-page dashboard
- A verdict based on the share over 90 days
- A rating (A to D) and an action for every customer: reminder, call, hold orders or legal
- Credit-limit breaches, concentration and 10 integrity checks

### 📌 Sample case
A food distributor with SAR 12.1M of receivables, 43% of it overdue.
DSO is 75 days against a best possible 43: customers pay 33 days late on average, tying up SAR 5.2M.
12% is over 90 days, and the largest customer also has the largest overdue: 19% of receivables, oldest invoice 269 days past due.
SAR 4.0M is expected in the next 4 weeks; SAR 1.0M is not expected at all.

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch and quick guide |
| `Dashboard` | Verdict, KPIs, aging, provision, weekly forecast, customers to act on |
| `Setup` | Report date, credit sales, bucket rates and catch-up assumptions |
| `Customers` | Customer master and result per customer: balance, overdue, rating, action |
| `Invoices` | Open items with days past due, bucket, provision and expected payment week |
| `Aging` | Customer x bucket matrix, DSO, best possible DSO, days delinquent |
| `Forecast` | 12-week collection forecast and the amount at risk |
| `Checks` | 10 integrity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7534198348845707265/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7534198880167411712/)

---

<a id="arabic"></a>

<div dir="rtl">

## أعمار الديون وتوقع التحصيل

> تأخر العملاء 33 يوماً في السداد قد يحبس 5.2 مليون ريال من نقدية شركتك.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`AR_Aging_Collection_Forecast_EN_AR.xlsx`](AR_Aging_Collection_Forecast_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/300-cash-working-capital/302-ar-aging-collection-forecast/AR_Aging_Collection_Forecast_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

تقرير أعمار الديون يوضح من يدين بكم. لكنه لا يوضح متى سيصل النقد، ولا كم منه لن يصل أبداً.

### 📥 المدخلات
- الفواتير المفتوحة من النظام: العميل والتاريخ والمبلغ والمسدد والفواتير المتنازع عليها
- بيانات العملاء: حد الائتمان ومدة السداد وكم يتأخر كل عميل عادةً
- تاريخ التقرير ونسبة كل فئة عمر

### 📊 الأعمار والمخصص
- أعمار الديون لكل فاتورة ولكل عميل، من غير المستحق حتى أكثر من 365 يوماً
- مخصص الخسائر الائتمانية المتوقعة (المنهج المبسط في IFRS 9)
- أيام التحصيل وأفضل أيام تحصيل ممكنة ومتوسط أيام التأخير
- النقد المحبوس بسبب تأخر السداد

### 🔍 توقع التحصيل
- تاريخ سداد متوقع لكل فاتورة حسب سلوك العميل نفسه
- توقع التحصيل لـ 12 أسبوعاً، جاهز لنموذج التدفقات النقدية لـ 13 أسبوعاً
- المبالغ غير المتوقع تحصيلها، ومنها المتنازع عليه

### 🚩 لوحة من صفحة واحدة
- حكم واضح حسب نسبة الديون الأقدم من 90 يوماً
- تصنيف (A إلى D) وإجراء لكل عميل: تذكير أو اتصال أو إيقاف الطلبات أو إجراء قانوني
- تجاوز حدود الائتمان وتركّز العملاء و10 فحوصات سلامة

### 📌 حالة الاختبار
موزع أغذية ذممه المدينة 12.1 مليون ريال، منها 43% متأخرة السداد.
أيام التحصيل 75 يوماً مقابل 43 كأفضل ممكن: العملاء يتأخرون 33 يوماً في المتوسط، وهذا يحبس 5.2 مليون ريال.
12% من الذمم أقدم من 90 يوماً، وأكبر عميل هو صاحب أكبر مبلغ متأخر: 19% من الذمم وأقدم فاتورة متأخرة 269 يوماً.
المتوقع تحصيله خلال 4 أسابيع 4.0 مليون ريال، و1.0 مليون غير متوقع تحصيلها أصلاً.

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة ودليل سريع |
| `Dashboard` | الحكم والمؤشرات والأعمار والمخصص والتوقع الأسبوعي والعملاء المطلوب متابعتهم |
| `Setup` | تاريخ التقرير ومبيعات الآجل ونسب الفئات وافتراضات التحصيل المتأخر |
| `Customers` | بيانات العملاء والنتيجة لكل عميل: الرصيد والمتأخر والتصنيف والإجراء |
| `Invoices` | البنود المفتوحة بأيام التأخير والفئة والمخصص وأسبوع السداد المتوقع |
| `Aging` | مصفوفة العملاء والفئات وأيام التحصيل وأفضل أيام تحصيل ممكنة وأيام التأخير |
| `Forecast` | توقع التحصيل لـ 12 أسبوعاً والمبالغ المعرضة للخطر |
| `Checks` | 10 فحوصات سلامة |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
