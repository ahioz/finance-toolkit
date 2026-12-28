# Budget & Variance Analysis

**الموازنة وتحليل الانحرافات**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/200-budget-planning/201-budget-vs-actual/) · [العربية](#arabic)

> Revenue: +2.9% vs budget. EBITDA: -18.6%. Same company, same 11 months.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Budget_Variance_Analysis_EN_AR.xlsx`](Budget_Variance_Analysis_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/200-budget-planning/201-budget-variance-analysis/Budget_Variance_Analysis_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

"Revenue is ahead of budget" can be the most misleading sentence in a monthly review. It hides where the margin went.

### 📥 Inputs
- 12-month budget: volumes, prices and unit costs per product, plus operating costs
- Actuals for each closed month, in the same layout
- Change one cell (the reporting month) and every view updates

### 📊 Variance analysis
- Month, year-to-date and full-year outlook side by side
- Favourable / unfavourable logic for income and cost lines
- Materiality flags (% and amount), with an explanation required for every flagged line
- Full-year outlook from the remaining budget or the YTD run-rate

### 🔍 Price-volume-mix
- Splits the gross profit variance into volume, sales mix, selling prices and unit costs, by product
- EBITDA bridge from budget to actual
- Every bridge reconciles to the actual result, checked automatically

### 🚩 One-page dashboard
- KPI cards with the variance vs budget
- A verdict that names the biggest driver
- Top unfavourable and favourable variances, ranked by profit impact
- Auto-written insights and 10 integrity checks

### 📌 Sample case
Volume beat budget and added SAR 4.3M of gross profit. But the sales mix shifted toward the lowest-margin line (-3.5M), discounts cost 2.2M and supplier price increases another 1.8M. Operating costs ran 4% over budget.
Revenue +2.9%. EBITDA -18.6%.

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch and quick guide |
| `Dashboard` | KPI cards, verdict, top variances and insights |
| `Setup` | Products, reporting month, materiality thresholds |
| `Budget` | 12-month budget: volumes, prices, unit costs, opex |
| `Actuals` | Actuals for each closed month in the same layout |
| `Variance` | Month, YTD and full-year outlook with F/U logic |
| `PVM` | Price-volume-mix by product, EBITDA bridge, ranking |
| `Checks` | 10 integrity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7533823679177175040/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7533823943707680768/)

---

<a id="arabic"></a>

<div dir="rtl">

## الموازنة وتحليل الانحرافات

> الإيرادات أعلى من الموازنة بـ 2.9%. والـ EBITDA أقل منها بـ 18.6%. نفس الشركة، نفس الـ 11 شهراً.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Budget_Variance_Analysis_EN_AR.xlsx`](Budget_Variance_Analysis_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/200-budget-planning/201-budget-variance-analysis/Budget_Variance_Analysis_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

جملة "الإيرادات أعلى من الموازنة" قد تكون أكثر جملة مضللة في الاجتماع الشهري، لأنها تخفي أين ذهب الهامش.

### 📥 المدخلات
- موازنة 12 شهراً: الكميات والأسعار وتكلفة الوحدة لكل منتج، والمصروفات التشغيلية
- الفعلي لكل شهر مقفل بنفس الشكل
- غيّر خلية واحدة (شهر التقرير) فتتحدث كل التقارير

### 📊 تحليل الانحرافات
- الشهر والتراكمي وتوقع السنة الكاملة جنباً إلى جنب
- تحديد الانحراف الملائم وغير الملائم حسب نوع البند (إيراد أو تكلفة)
- تنبيه بالأهمية النسبية (نسبة ومبلغ) مع تفسير مطلوب لكل بند مُعلَّم
- توقع السنة الكاملة من باقي الموازنة أو من معدل الأداء الفعلي

### 🔍 السعر والكمية والمزيج
- تقسيم انحراف مجمل الربح إلى أثر الكمية ومزيج المبيعات وأسعار البيع وتكلفة الوحدة، لكل منتج
- جسر EBITDA من الموازنة إلى الفعلي
- كل جسر يطابق النتيجة الفعلية، مع تحقق تلقائي

### 🚩 لوحة من صفحة واحدة
- مؤشرات رئيسية مع الانحراف عن الموازنة
- حكم واضح يذكر السبب الأكبر
- أكبر الانحرافات غير الملائمة والملائمة مرتبة حسب أثرها على الربح
- ملاحظات تُكتب تلقائياً و10 فحوصات سلامة

### 📌 حالة الاختبار
الكميات تجاوزت الموازنة وأضافت 4.3 مليون ريال لمجمل الربح. لكن مزيج المبيعات تحوّل نحو الخط الأقل هامشاً (-3.5 مليون)، والخصومات كلفت 2.2 مليون، وزيادة أسعار الموردين 1.8 مليون أخرى. والمصروفات التشغيلية تجاوزت الموازنة بـ 4%.
الإيرادات +2.9%. والـ EBITDA ‎-18.6%.

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة ودليل سريع |
| `Dashboard` | المؤشرات والحكم وأكبر الانحرافات والملاحظات |
| `Setup` | المنتجات وشهر التقرير وحدود الأهمية النسبية |
| `Budget` | موازنة 12 شهراً: الكميات والأسعار وتكلفة الوحدة والمصروفات |
| `Actuals` | الفعلي لكل شهر مقفل بنفس الشكل |
| `Variance` | الشهر والتراكمي وتوقع السنة مع تحديد الملائم وغير الملائم |
| `PVM` | السعر والكمية والمزيج لكل منتج وجسر EBITDA والترتيب |
| `Checks` | 10 فحوصات سلامة |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
