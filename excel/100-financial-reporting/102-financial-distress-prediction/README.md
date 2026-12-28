# Financial Distress Prediction Models

**نماذج التنبؤ بالفشل المالي**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/100-financial-reporting/102-distress-prediction/) · [العربية](#arabic)

> A company rarely runs out of cash by surprise. It runs out of time to fix what the numbers were already saying.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Financial_Distress_Prediction_Models_EN_AR.xlsx`](Financial_Distress_Prediction_Models_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/100-financial-reporting/102-financial-distress-prediction/Financial_Distress_Prediction_Models_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

One model is an opinion. This workbook runs **12 models side by side** on five years of statements and combines them into a single 0-100 risk index, so you can see when several signals agree.

### 📥 Inputs
- Five years of income statement, balance sheet, cash flow and market data
- Built-in checks: the balance sheet must balance and cash must reconcile
- Company profile (listed or private, sector) drives the recommended Altman version

### 📊 Analysis
- About 40 ratios in 6 groups, with an industry-average comparison and five-year trend
- Common-size (vertical) and growth (horizontal) analysis with CAGR
- 3-step and 5-step DuPont, plus attribution of the change in ROE

### 🚨 Distress models
- Altman Z, Z' and Z'' with the right version picked automatically
- Springate, Taffler, Grover, Zmijewski, Ohlson, Fulmer, Sherrod and Kida
- Piotroski F-Score (financial strength) and Beneish M-Score (earnings manipulation)
- Consensus sheet: every model's zone for five years, a composite risk index and an overall verdict

### 🧪 What-if
- Four editable scenarios and what it takes to get back to the safe zone
- Revenue sensitivity table
- Methodology sheet with each model's equation, cut-offs and academic source

### 📌 Sample case
In 2021 only 1 of 9 scored models signalled distress and the composite index was 6/100. By 2025, 7 models signal distress, the Altman score has fallen from 3.5 to 1.0, operating cash flow has turned negative and the index stands at 78/100 (high risk). No single year looked like a collapse; the trend did.

🌐 Arabic / English from one dropdown (`Settings!C4`). Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Dashboard` | Key indicators, every model's result, composite risk index and charts |
| `Guide` | How to use and colour code |
| `Settings` | Language, company data, Altman version, cut-offs and index weights |
| `Statements` | Five years of statements and market data, with integrity checks |
| `CommonSize_Trend` | Vertical and horizontal analysis, CAGR |
| `Ratios` | About 40 ratios in 6 groups vs industry |
| `DuPont` | 3-step and 5-step DuPont, ROE change attribution |
| `Altman` | Z, Z' and Z'' with the recommended version |
| `Other_Models` | Springate, Taffler, Grover, Zmijewski, Ohlson, Fulmer, Sherrod, Kida |
| `Piotroski_Beneish` | Financial strength and earnings-manipulation scores |
| `Consensus` | All models side by side, composite index and verdict |
| `Scenarios` | Four scenarios, path to the safe zone, revenue sensitivity |
| `Methodology` | Equations, variables, cut-offs and sources |
| `Lang` | Translation table behind every label |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Settings` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7533117397478764545/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7533117963680247808/)

---

<a id="arabic"></a>

<div dir="rtl">

## نماذج التنبؤ بالفشل المالي

> نادراً ما تنفد السيولة من الشركة فجأة… الذي ينفد هو الوقت اللازم لإصلاح ما كانت الأرقام تقوله منذ فترة.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Financial_Distress_Prediction_Models_EN_AR.xlsx`](Financial_Distress_Prediction_Models_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/100-financial-reporting/102-financial-distress-prediction/Financial_Distress_Prediction_Models_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

النموذج الواحد مجرد رأي. هذا الملف يشغّل **12 نموذجاً جنباً إلى جنب** على قوائم خمس سنوات، ويجمعها في مؤشر خطر واحد من 0 إلى 100، لترى متى تتفق الإشارات.

### 📥 المدخلات
- قائمة الدخل والمركز المالي والتدفقات النقدية وبيانات السوق لخمس سنوات
- فحوصات مدمجة: توازن المركز المالي ومطابقة النقدية
- بيانات الشركة (مدرجة أو غير مدرجة، والقطاع) تحدد نسخة ألتمان المناسبة

### 📊 التحليل
- حوالي 40 نسبة مالية في 6 مجموعات، مع مقارنة بمتوسط القطاع واتجاه خمس سنوات
- التحليل الرأسي والأفقي ومعدل النمو المركب
- تحليل DuPont بثلاث وخمس خطوات، وتفسير التغير في العائد على حقوق الملكية

### 🚨 نماذج التنبؤ بالفشل
- ألتمان Z و'Z و''Z مع اختيار النسخة المناسبة تلقائياً
- سبرينجيت وتافلر وجروفر وزميجوسكي وأولسون وفولمر وشيرود وكيدا
- بيوتروسكي F-Score (قوة المركز المالي) وبنيش M-Score (احتمال التلاعب بالأرباح)
- ورقة إجماع: منطقة كل نموذج لخمس سنوات، ومؤشر خطر مركب، وحكم إجمالي

### 🧪 ماذا لو؟
- أربعة سيناريوهات قابلة للتعديل، وما يلزم للعودة للمنطقة الآمنة
- جدول حساسية للإيرادات
- ورقة منهجية بمعادلة كل نموذج وحدوده ومصدره العلمي

### 📌 حالة الاختبار
في 2021 كان نموذج واحد فقط من 9 يشير إلى خطر، ومؤشر الخطر 6 من 100. وفي 2025 أصبحت 7 نماذج تشير إلى خطر، ودرجة ألتمان نزلت من 3.5 إلى 1.0، والتدفق النقدي التشغيلي أصبح سالباً، والمؤشر وصل إلى 78 من 100 (خطر مرتفع). لم تبدُ أي سنة وحدها كأنها انهيار، لكن الاتجاه كان واضحاً.

🌐 عربي / إنجليزي من قائمة واحدة (`Settings!C4`). معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Dashboard` | المؤشرات الرئيسية ونتيجة كل نموذج ومؤشر الخطر المركب والرسوم |
| `Guide` | طريقة الاستخدام ودليل الألوان |
| `Settings` | اللغة وبيانات الشركة ونسخة ألتمان والحدود وأوزان المؤشر |
| `Statements` | قوائم خمس سنوات وبيانات السوق مع فحوصات السلامة |
| `CommonSize_Trend` | التحليل الرأسي والأفقي ومعدل النمو المركب |
| `Ratios` | حوالي 40 نسبة في 6 مجموعات مقارنة بالقطاع |
| `DuPont` | تحليل DuPont وتفسير التغير في العائد على حقوق الملكية |
| `Altman` | نماذج ألتمان الثلاثة والنسخة الموصى بها |
| `Other_Models` | باقي نماذج التنبؤ الثمانية |
| `Piotroski_Beneish` | قوة المركز المالي واحتمال التلاعب بالأرباح |
| `Consensus` | كل النماذج معاً والمؤشر المركب والحكم الإجمالي |
| `Scenarios` | أربعة سيناريوهات وطريق العودة للأمان وحساسية الإيرادات |
| `Methodology` | المعادلات والمتغيرات والحدود والمصادر |
| `Lang` | جدول الترجمة لكل العناوين |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Settings` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
