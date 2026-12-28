# Menu Engineering for Restaurants & Hotels

**هندسة قائمة الطعام للمطاعم والفنادق**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/400-profitability-pricing/402-menu-engineering/) · [العربية](#arabic)

> The best-selling dish on this menu has a 42% food cost.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Menu_Engineering_EN_AR.xlsx`](Menu_Engineering_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/400-profitability-pricing/402-menu-engineering/Menu_Engineering_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

Most menus are priced once and then left alone. Sales reports show what sells, not what earns.

### 📥 Inputs
- Units sold per dish from the POS
- Menu price and recipe cost of one portion
- Menu categories, VAT and the analysis rules

### 📊 Menu matrix (Kasavana & Smith)
- Every dish classified as a Star, Plowhorse, Puzzle or Dog
- Compared within its own category: desserts with desserts, not with main courses
- Food cost % and contribution per plate for every dish

### 🔍 Actions
- An action for each class: keep, reprice, promote or replace
- Target price for Plowhorses and Dogs, with a capped next step
- The yearly value of repricing, promoting and replacing dishes

### 🚩 One-page dashboard
- The menu matrix with every dish in its box
- Share of plates vs share of contribution by class
- Top dishes by contribution, a price review list and 10 integrity checks

### 📌 Sample case
A restaurant with SAR 502K of monthly sales and a 35% food cost.
Chicken kabsa sells the most and earns the most, but it is a Plowhorse: 42% food cost, priced 45 against a target of 53.
Plowhorses sell 47% of plates. Six Puzzles earn SAR 27 a plate (menu average 19) but sell only 12% of plates.
Repricing, promoting and replacing adds about SAR 242K a year (+6% contribution).

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch, the four classes and quick guide |
| `Dashboard` | Verdict, KPIs, menu matrix, contribution by class, top dishes, price review |
| `Setup` | Outlet, period, VAT, categories, analysis rules, price step cap |
| `Items` | Dishes, units sold, prices, recipe costs, classification, target and next-step prices |
| `Analysis` | Summary by class and category, repricing, promotion and replacement value |
| `Checks` | 10 integrity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7534195938748264448/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7534196308157358080/)

---

<a id="arabic"></a>

<div dir="rtl">

## هندسة قائمة الطعام للمطاعم والفنادق

> الطبق الأكثر مبيعاً في هذه القائمة تكلفة طعامه 42%.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Menu_Engineering_EN_AR.xlsx`](Menu_Engineering_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/400-profitability-pricing/402-menu-engineering/Menu_Engineering_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

معظم قوائم الطعام تُسعَّر مرة واحدة ثم تُترك. وتقارير المبيعات توضح ما يُباع، وليس ما يربح.

### 📥 المدخلات
- الكمية المباعة من كل طبق من نظام نقاط البيع
- سعر القائمة وتكلفة الوصفة للحصة الواحدة
- أقسام القائمة والضريبة وقواعد التحليل

### 📊 مصفوفة القائمة (Kasavana & Smith)
- تصنيف كل طبق: نجم أو حصان عمل أو لغز أو كلب
- المقارنة داخل القسم نفسه: الحلويات مع الحلويات وليس مع الأطباق الرئيسية
- نسبة تكلفة الطعام والمساهمة لكل طبق

### 🔍 الإجراءات
- إجراء لكل تصنيف: حافظ عليه أو أعد تسعيره أو روّج له أو استبدله
- سعر مستهدف لأحصنة العمل والكلاب، مع خطوة تالية بحد أقصى
- القيمة السنوية لإعادة التسعير والترويج والاستبدال

### 🚩 لوحة من صفحة واحدة
- مصفوفة القائمة وكل طبق في مكانه
- حصة الأطباق مقابل حصة المساهمة لكل تصنيف
- أعلى الأطباق في المساهمة وقائمة لمراجعة الأسعار و10 فحوصات سلامة

### 📌 حالة الاختبار
مطعم مبيعاته الشهرية 502 ألف ريال وتكلفة الطعام 35%.
كبسة الدجاج الأكثر مبيعاً والأعلى مساهمة، لكنها حصان عمل: تكلفة طعامها 42% وسعرها 45 والمستهدف 53.
أحصنة العمل تبيع 47% من الأطباق. وستة ألغاز تحقق 27 ريالاً في الطبق (متوسط القائمة 19) لكنها تبيع 12% فقط من الأطباق.
إعادة التسعير والترويج والاستبدال تضيف حوالي 242 ألف ريال سنوياً (+6% من المساهمة).

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة والتصنيفات الأربعة ودليل سريع |
| `Dashboard` | الحكم والمؤشرات ومصفوفة القائمة والمساهمة حسب التصنيف وأهم الأطباق ومراجعة الأسعار |
| `Setup` | المطعم والفترة والضريبة والأقسام وقواعد التحليل وحد زيادة السعر |
| `Items` | الأطباق والكميات والأسعار وتكلفة الوصفات والتصنيف والأسعار المستهدفة |
| `Analysis` | ملخص حسب التصنيف والقسم وقيمة إعادة التسعير والترويج والاستبدال |
| `Checks` | 10 فحوصات سلامة |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
