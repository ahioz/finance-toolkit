# Break-Even & Profitability Analysis

**تحليل نقطة التعادل والربحية**

[⬅ All tools](../../../README.md) · [Power BI dashboard (product & customer profitability)](../../../powerbi/400-profitability-pricing/401-product-customer-profitability/) · [العربية](#arabic)

> A 10% discount needs 35% more units just to earn the same profit.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Break_Even_Profitability_EN_AR.xlsx`](Break_Even_Profitability_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/400-profitability-pricing/401-break-even-profitability/Break_Even_Profitability_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

Discounts feel like growth. On a 37% contribution margin, they are usually the opposite.

### 📥 Inputs
- Units, selling price and variable cost per unit for each product (materials, packaging, delivery, commission)
- Fixed costs, with cash and non-cash items separated
- Target profit and loan repayments

### 📊 Break-even
- Contribution P&L and contribution margin by product, ranked
- Break-even sales for the year, per month and per working day
- Margin of safety and operating leverage
- Cash break-even and the sales needed for a target profit

### 🔍 What-if
- Price, volume, variable cost and fixed cost levers
- Discount table: extra units needed for every discount level
- Price-increase table: how many units you can lose and still earn the same
- Sensitivity grid of profit by price and volume

### 🚩 One-page dashboard
- A verdict on how much cushion the business has
- Where each SAR 100 of sales goes
- Cost-volume-profit chart, auto-written insights and 10 integrity checks

### 📌 Sample case
A bakery with SAR 19.7M of sales and a 6.1% operating margin. Sales can fall only 16% before a loss, and a 10% drop in sales cuts profit by 61%.
Bread sells the most units but has one of the lowest margins (28%). Celebration cakes bring 32% of the contribution from 26% of sales.
A 10% discount needs 35% more units to stand still. A 5% price rise could lose 12% of units and still earn the same.

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch and quick guide |
| `Dashboard` | Verdict, KPIs, product contribution, cost-volume-profit chart, where each SAR 100 goes, discount table |
| `Setup` | Company, period, working days, target profit, thresholds |
| `Products` | Units, prices and variable cost per unit; contribution by product |
| `Costs` | Fixed costs, cash and non-cash |
| `BreakEven` | Contribution P&L, break-even, margin of safety, leverage, cash break-even, target profit |
| `WhatIf` | Price / volume / cost levers, discount and price-increase tables, sensitivity grid |
| `Checks` | 10 integrity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7534190667632205825/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7534191067643056128/)

---

<a id="arabic"></a>

<div dir="rtl">

## تحليل نقطة التعادل والربحية

> خصم 10% يحتاج كميات أكثر بـ 35% فقط لتحقيق نفس الربح.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Break_Even_Profitability_EN_AR.xlsx`](Break_Even_Profitability_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/400-profitability-pricing/401-break-even-profitability/Break_Even_Profitability_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

الخصومات تبدو كأنها نمو. لكن مع هامش مساهمة 37%، غالباً تكون العكس.

### 📥 المدخلات
- الكمية وسعر البيع والتكلفة المتغيرة للوحدة لكل منتج (خامات وتغليف وتوصيل وعمولة)
- التكاليف الثابتة مع فصل النقدية عن غير النقدية
- الربح المستهدف وأقساط القروض

### 📊 نقطة التعادل
- قائمة الدخل بطريقة المساهمة، وهامش المساهمة لكل منتج مرتباً
- مبيعات التعادل للسنة وشهرياً ولكل يوم عمل
- هامش الأمان والرافعة التشغيلية
- التعادل النقدي والمبيعات اللازمة للربح المستهدف

### 🔍 ماذا لو؟
- روافع للسعر والكمية والتكلفة المتغيرة والتكاليف الثابتة
- جدول الخصومات: الكميات الإضافية اللازمة لكل نسبة خصم
- جدول زيادة السعر: كم يمكن أن تخسر من الكميات مع نفس الربح
- جدول حساسية للربح حسب السعر والكمية

### 🚩 لوحة من صفحة واحدة
- حكم واضح على مساحة الأمان قبل الخسارة
- أين تذهب كل 100 ريال من المبيعات
- رسم التكلفة والحجم والربح، وملاحظات تُكتب تلقائياً و10 فحوصات سلامة

### 📌 حالة الاختبار
مخبز مبيعاته 19.7 مليون ريال وهامش ربحه التشغيلي 6.1%. يمكن أن تنخفض مبيعاته 16% فقط قبل الخسارة، وانخفاض المبيعات 10% يقلل الربح 61%.
الخبز الأعلى في الكميات لكنه من الأقل هامشاً (28%). وكيك المناسبات يحقق 32% من المساهمة من 26% فقط من المبيعات.
خصم 10% يحتاج كميات أكثر بـ 35% للبقاء في نفس المستوى. وزيادة السعر 5% تتحمل خسارة 12% من الكميات مع نفس الربح.

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة ودليل سريع |
| `Dashboard` | الحكم والمؤشرات ومساهمة المنتجات ورسم التكلفة والحجم والربح وأين تذهب كل 100 ريال وجدول الخصومات |
| `Setup` | الشركة والفترة وأيام العمل والربح المستهدف والحدود |
| `Products` | الكميات والأسعار والتكلفة المتغيرة للوحدة والمساهمة لكل منتج |
| `Costs` | التكاليف الثابتة النقدية وغير النقدية |
| `BreakEven` | قائمة الدخل بالمساهمة والتعادل وهامش الأمان والرافعة والتعادل النقدي والربح المستهدف |
| `WhatIf` | روافع السعر والكمية والتكلفة وجداول الخصم وزيادة السعر وجدول الحساسية |
| `Checks` | 10 فحوصات سلامة |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
