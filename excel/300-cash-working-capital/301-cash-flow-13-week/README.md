# 13-Week Cash Flow Forecast

**نموذج التدفقات النقدية لـ 13 أسبوعاً**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/300-cash-working-capital/301-cash-flow-13-week/) · [العربية](#arabic)

> Same company, same sales. Customers pay 2 weeks later, and the credit line it needs jumps from SAR 0.4M to SAR 2.9M.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`13_Week_Cash_Flow_Forecast_EN_AR.xlsx`](13_Week_Cash_Flow_Forecast_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/300-cash-working-capital/301-cash-flow-13-week/13_Week_Cash_Flow_Forecast_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

Profit tells you if the business works. A 13-week cash forecast tells you if it gets through the next quarter.

### 📥 Receipts
- Weekly sales with a collection pattern: the share customers pay after 0, 1, 2… up to 12 weeks
- Opening receivables by customer, with the expected week and a collection probability
- Other receipts: asset sales, VAT refunds, new funding

### 📤 Payments
- Purchases and supplier terms, plus opening payables by due week
- Salaries, GOSI, loan instalments and fixed costs placed automatically in the week of their pay day
- One-offs: rent, VAT, Zakat, capex, end-of-service

### 🏦 Cash & financing
- Opening cash → receipts → payments → closing cash, week by week
- A minimum cash buffer, with the revolving facility drawn and repaid automatically
- A funding-gap flag when even the full facility is not enough

### 🧪 Stress test & tracking
- 3 scenarios side by side: Base, Late collections, Severe
- One-page dashboard with a liquidity verdict and automatic alerts
- Forecast vs actual every week, with forecast accuracy
- 10 automatic integrity checks

### 📌 Sample case
In the base case, the company uses SAR 0.4M of its SAR 3M facility, for 3 weeks. If customers pay 2 weeks late, it needs 2.9M (97% of the limit) in every one of the 13 weeks. Add a 10% drop in sales, and even the full facility is not enough by week 12.
In the late-collections case, nothing changed in the P&L. Only the timing.

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch and quick guide |
| `Dashboard` | Liquidity verdict, KPIs, stress test and alerts |
| `Setup` | Start date, opening cash, minimum buffer, facility limit, pay days |
| `Receipts` | Weekly sales, collection pattern, opening receivables by customer |
| `Payments` | Purchases, payables, payroll, GOSI, loans, one-offs |
| `Forecast` | 13-week cash bridge with automatic facility draw and repayment |
| `Scenarios` | Base, Late collections and Severe side by side |
| `Variance` | Forecast vs actual each week, forecast accuracy |
| `Checks` | 10 integrity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7533819844157362177/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7533820192733237248/)

---

<a id="arabic"></a>

<div dir="rtl">

## نموذج التدفقات النقدية لـ 13 أسبوعاً

> نفس الشركة، نفس المبيعات. العملاء دفعوا متأخرين أسبوعين فقط، فارتفع التمويل البنكي المطلوب من 0.4 مليون إلى 2.9 مليون ريال.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`13_Week_Cash_Flow_Forecast_EN_AR.xlsx`](13_Week_Cash_Flow_Forecast_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/300-cash-working-capital/301-cash-flow-13-week/13_Week_Cash_Flow_Forecast_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

الربح يخبرك إن كان النشاط ناجحاً. وتوقع النقد لـ 13 أسبوعاً يخبرك إن كانت الشركة ستعبر الربع القادم بأمان.

### 📥 المقبوضات
- المبيعات الأسبوعية مع نمط التحصيل: نسبة ما يدفعه العملاء بعد 0 و1 و2… حتى 12 أسبوعاً
- الذمم المدينة الافتتاحية لكل عميل مع أسبوع التحصيل المتوقع ونسبة الاحتمال
- مقبوضات أخرى: بيع أصول، استرداد ضريبة، تمويل جديد

### 📤 المدفوعات
- المشتريات وشروط الموردين، والذمم الدائنة الافتتاحية حسب أسبوع الاستحقاق
- الرواتب والتأمينات وأقساط القروض والتكاليف الثابتة توضع تلقائياً في أسبوع يوم الدفع
- مدفوعات غير متكررة: الإيجار، ضريبة القيمة المضافة، الزكاة، الأصول الرأسمالية، نهاية الخدمة

### 🏦 النقد والتمويل
- نقد افتتاحي ← مقبوضات ← مدفوعات ← نقد ختامي، أسبوعاً بأسبوع
- حد أدنى للنقد، مع سحب وسداد تلقائي من التسهيل البنكي
- تنبيه بفجوة التمويل عندما لا يكفي حتى التسهيل بالكامل

### 🧪 اختبار الضغط والمتابعة
- 3 سيناريوهات جنباً إلى جنب: أساسي، تأخر التحصيل، ضغط شديد
- لوحة من صفحة واحدة مع حكم على السيولة وتنبيهات تلقائية
- المتوقع مقابل الفعلي كل أسبوع مع نسبة دقة التوقع
- 10 فحوصات سلامة تلقائية

### 📌 حالة الاختبار
في السيناريو الأساسي تستخدم الشركة 0.4 مليون من تسهيل قيمته 3 ملايين، ولمدة 3 أسابيع فقط. إذا تأخر العملاء أسبوعين تحتاج 2.9 مليون (97% من الحد) في كل أسبوع من الـ 13. ومع انخفاض المبيعات 10% لا يكفي التسهيل كله في الأسبوع 12.
في سيناريو تأخر التحصيل لم يتغير شيء في قائمة الدخل. تغيّر التوقيت فقط.

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة ودليل سريع |
| `Dashboard` | حكم السيولة والمؤشرات واختبار الضغط والتنبيهات |
| `Setup` | تاريخ البداية والنقد الافتتاحي والحد الأدنى وحد التسهيل ومواعيد الصرف |
| `Receipts` | المبيعات الأسبوعية ونمط التحصيل والذمم الافتتاحية لكل عميل |
| `Payments` | المشتريات والذمم الدائنة والرواتب والتأمينات والقروض والدفعات غير المتكررة |
| `Forecast` | حركة النقد لـ 13 أسبوعاً مع سحب وسداد التسهيل تلقائياً |
| `Scenarios` | السيناريو الأساسي وتأخر التحصيل والضغط الشديد |
| `Variance` | التوقع مقابل الفعلي أسبوعياً ودقة التوقع |
| `Checks` | 10 فحوصات سلامة |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
