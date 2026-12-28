# DCF Valuation Model

**نموذج تقييم الشركات بالتدفقات النقدية المخصومة (DCF)**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/500-investment-valuation/501-dcf-valuation/) · [العربية](#arabic)

> 74% of this company's value comes from cash flows after year 5.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`DCF_Valuation_Model_EN_AR.xlsx`](DCF_Valuation_Model_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/500-investment-valuation/501-dcf-valuation/DCF_Valuation_Model_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

That's the uncomfortable truth behind most DCF valuations, and why the assumptions matter more than the spreadsheet.

### 📊 Forecast
- 5-year free cash flow to firm, driven by growth, margins, capex and working capital
- Base / Bull / Bear scenarios, each valued in full

### 💰 Discount rate
- WACC built from CAPM
- Beta unlevered from peers and relevered to your target capital structure
- Country and size premiums, or override WACC directly

### 🎯 Value
- Terminal value by perpetuity growth or exit EV/EBITDA multiple
- Enterprise value → equity value → value per share, with upside vs the market price
- Sensitivity tables: WACC × growth and WACC × exit multiple
- Peer multiples and a football field that puts every method side by side
- 9 automatic checks (g below WACC, terminal value share, implied multiple vs peers…)

The lesson from the sample case:
The perpetuity method implied an exit multiple of 6.9x, while peers traded near 7.8x. Neither number is "right". But when two methods disagree, that's where the real analysis starts.

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch and quick guide |
| `Dashboard` | Value per share, upside, football field and key outputs |
| `Inputs` | Historicals and forecast drivers for three scenarios |
| `WACC` | CAPM cost of equity, beta unlevering and relevering, WACC |
| `Peers` | Peer trading multiples (EV/EBITDA, P/E) |
| `DCF` | Free cash flow to firm, terminal value, EV to equity bridge |
| `Scenarios` | Base / Bull / Bear valued in full |
| `Sensitivity` | WACC × growth and WACC × exit multiple tables |
| `Checks` | 9 automatic sanity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7533462568489799680/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7533462977899950080/)

---

<a id="arabic"></a>

<div dir="rtl">

## نموذج تقييم الشركات بالتدفقات النقدية المخصومة (DCF)

> 74% من قيمة هذه الشركة تأتي من تدفقات نقدية بعد السنة الخامسة.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`DCF_Valuation_Model_EN_AR.xlsx`](DCF_Valuation_Model_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/500-investment-valuation/501-dcf-valuation/DCF_Valuation_Model_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

هذه هي الحقيقة غير المريحة في معظم تقييمات DCF، ولهذا الافتراضات أهم من الجدول نفسه.

### 📊 التوقعات
- التدفق النقدي الحر للشركة لخمس سنوات، مبني على النمو والهوامش والنفقات الرأسمالية ورأس المال العامل
- ثلاثة سيناريوهات (أساسي، متفائل، متشائم) يتم تقييم كل منها بالكامل

### 💰 معدل الخصم
- WACC محسوب بنموذج CAPM
- بيتا غير مرفوعة من الشركات المماثلة ويعاد رفعها حسب هيكل رأس المال المستهدف
- علاوة مخاطر الدولة وعلاوة الحجم، أو إدخال WACC مباشرة

### 🎯 القيمة
- القيمة النهائية بطريقة النمو الدائم أو مضاعف الخروج EV/EBITDA
- من قيمة المنشأة إلى حقوق الملكية إلى قيمة السهم، مع نسبة الصعود مقارنة بسعر السوق
- جداول حساسية: WACC مع النمو، و WACC مع مضاعف الخروج
- مضاعفات الشركات المماثلة وملخص نطاقات التقييم (Football Field) لكل الطرق
- 9 فحوصات تلقائية (النمو أقل من WACC، نسبة القيمة النهائية، المضاعف الضمني مقارنة بالمماثلة…)

الدرس من حالة الاختبار:
طريقة النمو الدائم أعطت مضاعف خروج ضمني 6.9x، بينما الشركات المماثلة تتداول عند حوالي 7.8x. لا يوجد رقم "صحيح"، لكن عندما تختلف الطريقتان يبدأ التحليل الحقيقي.

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة ودليل سريع |
| `Dashboard` | قيمة السهم ونسبة الصعود ومقارنة طرق التقييم |
| `Inputs` | البيانات التاريخية ومحركات التوقع للسيناريوهات الثلاثة |
| `WACC` | تكلفة حقوق الملكية بـ CAPM وإعادة رفع بيتا وحساب WACC |
| `Peers` | مضاعفات الشركات المماثلة |
| `DCF` | التدفق النقدي الحر والقيمة النهائية والانتقال لقيمة حقوق الملكية |
| `Scenarios` | تقييم كامل لكل سيناريو |
| `Sensitivity` | جداول حساسية WACC مع النمو ومضاعف الخروج |
| `Checks` | 9 فحوصات تلقائية |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
