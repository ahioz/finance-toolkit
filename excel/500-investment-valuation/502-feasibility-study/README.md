# Feasibility Study

**دراسة الجدوى**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/500-investment-valuation/502-feasibility-study/) · [العربية](#arabic)

> The café was profitable on paper. The bank would still say no in year 1.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Feasibility_Study_EN_AR.xlsx`](Feasibility_Study_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/500-investment-valuation/502-feasibility-study/Feasibility_Study_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

Most feasibility studies stop at "profitable by year 3". Investors and banks ask harder questions: when does the money come back, what if sales come in 20% lower, and can the business pay the loan from the first year?

### 📥 Inputs
- Investment: fixed assets with their useful life, pre-operating costs, initial inventory
- Sales: products, units per day, prices and unit costs, with a year-by-year ramp-up
- Costs, inflation, bank loan (rate, tenor, grace period) and the required return

### 📊 Projections
- 5-year P&L, free cash flow and loan schedule
- Owners' cash flow after the bank
- Optional exit value at year 5

### 🔍 Returns
- NPV, project IRR and owners' IRR
- Payback and discounted payback
- Break-even sales per day and debt service cover (DSCR)
- 8 what-if cases: price, units, fixed costs, investment, pessimistic and optimistic

### 🚩 One-page dashboard
- A clear verdict: feasible, feasible with conditions, or not feasible
- The 5-year projection, the what-if strip and 10 integrity checks

### 📌 Sample case
A specialty café and roastery in Riyadh: SAR 2.53M of investment, 60% equity and 40% bank loan.
NPV +SAR 0.87M at a 14% required return, IRR 22%. Feasible, but with conditions:
Payback is 4.6 years against a 4-year target.
In year 1, EBITDA of SAR 49K does not cover SAR 71K of loan profit (DSCR 0.69x).
Break-even needs SAR 8,453 of sales a day, 73% of the year-3 plan.
If units come in 20% lower, NPV falls to -SAR 1.70M.

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch, quick guide and notes |
| `Dashboard` | Verdict, KPIs, funding, insights, charts, 5-year projection, what-if strip |
| `Setup` | Project, ramp-up, growth, financing, discount rate and targets |
| `Investment` | Fixed assets, pre-operating costs, initial inventory, depreciation |
| `Sales` | Products, units per day, prices, unit costs, 5-year sales and cost of sales |
| `Costs` | Fixed costs and fees as % of sales |
| `Projections` | P&L, cash flow, loan schedule, DSCR, owners' cash flow |
| `Returns` | NPV, IRR, payback, break-even, verdict and 8 what-if cases |
| `Checks` | 10 integrity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7534979979437101058/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7534980355271905280/)

---

<a id="arabic"></a>

<div dir="rtl">

## دراسة الجدوى

> المقهى مربح على الورق، لكن البنك سيرفض تمويله في السنة الأولى.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Feasibility_Study_EN_AR.xlsx`](Feasibility_Study_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/500-investment-valuation/502-feasibility-study/Feasibility_Study_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

أغلب دراسات الجدوى تتوقف عند "المشروع يربح في السنة الثالثة". لكن المستثمر والبنك يسألان أسئلة أصعب: متى يعود المال؟ ماذا لو جاءت المبيعات أقل بـ 20%؟ وهل يستطيع المشروع سداد القرض من السنة الأولى؟

### 📥 المدخلات
- الاستثمار: الأصول الثابتة وعمرها الإنتاجي، ومصروفات ما قبل التشغيل، والمخزون الأولي
- المبيعات: المنتجات والكمية اليومية والأسعار وتكلفة الوحدة، مع التدرج في الطاقة سنة بسنة
- التكاليف والتضخم والقرض البنكي (المعدل والمدة وفترة السماح) والعائد المطلوب

### 📊 التوقعات
- قائمة الدخل والتدفق النقدي الحر وجدول القرض لـ 5 سنوات
- التدفق النقدي للملاك بعد البنك
- قيمة تخارج اختيارية في السنة الخامسة

### 🔍 العوائد
- صافي القيمة الحالية، والعائد الداخلي للمشروع وللملاك
- فترة الاسترداد العادية والمخصومة
- مبيعات التعادل اليومية وتغطية خدمة الدين (DSCR)
- 8 حالات ماذا لو: السعر والكمية والتكاليف الثابتة والاستثمار والحالة المتشائمة والمتفائلة

### 🚩 لوحة من صفحة واحدة
- حكم واضح: مجدٍ، أو مجدٍ بشروط، أو غير مجدٍ
- توقعات 5 سنوات وشريط ماذا لو و10 فحوصات سلامة

### 📌 حالة الاختبار
مقهى ومحمصة مختصة في الرياض: استثمار 2.53 مليون ريال، 60% من الملاك و40% قرض بنكي.
صافي القيمة الحالية +0.87 مليون ريال بعائد مطلوب 14%، والعائد الداخلي 22%. المشروع مجدٍ، لكن بشروط:
فترة الاسترداد 4.6 سنة والمستهدف 4 سنوات.
في السنة الأولى، الربح قبل الإهلاك 49 ألف ريال لا يغطي أرباح القرض 71 ألف ريال (تغطية 0.69 مرة).
التعادل يحتاج مبيعات 8,453 ريال يومياً، أي 73% من خطة السنة الثالثة.
وإذا جاءت الكميات أقل بـ 20%، ينخفض صافي القيمة الحالية إلى سالب 1.70 مليون ريال.

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة ودليل سريع وملاحظات |
| `Dashboard` | الحكم والمؤشرات والتمويل والملاحظات والرسوم وتوقعات 5 سنوات وشريط ماذا لو |
| `Setup` | المشروع والتدرج والنمو والتمويل ومعدل الخصم والأهداف |
| `Investment` | الأصول الثابتة ومصروفات ما قبل التشغيل والمخزون الأولي والإهلاك |
| `Sales` | المنتجات والكميات اليومية والأسعار وتكلفة الوحدة والمبيعات لـ 5 سنوات |
| `Costs` | التكاليف الثابتة والرسوم كنسبة من المبيعات |
| `Projections` | قائمة الدخل والتدفق النقدي وجدول القرض وتغطية الدين وتدفق الملاك |
| `Returns` | صافي القيمة الحالية والعائد والاسترداد والتعادل والحكم و8 حالات ماذا لو |
| `Checks` | 10 فحوصات سلامة |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
