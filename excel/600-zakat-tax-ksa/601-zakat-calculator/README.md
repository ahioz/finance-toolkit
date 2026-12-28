# Zakat Calculator (ZATCA)

**حاسبة الزكاة**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/600-zakat-tax-ksa/601-zakat-calculator/) · [العربية](#arabic)

> Booked zakat: SAR 200K. Zakat actually due under the new rules: SAR 240K.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Zakat_Calculator_ZATCA_EN_AR.xlsx`](Zakat_Calculator_ZATCA_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/600-zakat-tax-ksa/601-zakat-calculator/Zakat_Calculator_ZATCA_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

Since 2024, the zakat base follows the new Implementing Regulations for Zakat Collection (1445H). The method changed: year-end balances, liabilities matched to the assets they finance, and a minimum and maximum for the base.

### 📥 Inputs
- Year-end balance sheet, each line with a zakat code from 1 to 7
- Book net profit and the adjustments to adjusted net profit
- Hijri or Gregorian year, number of days, and the zakat already booked

### 🧮 Zakat base
- Equity and equivalents, including provisions and shareholder loans treated as equity
- Liabilities added after placement (Art. 25), capped at the deducted assets
- Deductions: fixed assets, right-of-use assets, intangibles, local investments, raw materials
- Minimum (Art. 27) and maximum (Art. 28) limits of the base

### 📊 Zakat due
- The rate for the actual days: 2.5777% for a 365-day year
- Zakat due against the provision in the books, and the monthly accrual

### 🚩 One-page dashboard
- A clear verdict: provision OK, top up, or over-provided
- From equity to zakat base, the largest deductions, and 10 integrity checks

### 📌 Sample case
A manufacturer with equity of SAR 26.8M, but a zakat base of SAR 9.3M after deducting SAR 29.3M of fixed assets, investments and raw materials.
Of SAR 20.3M of liabilities, only SAR 11.7M was added after placement.
Zakat due is SAR 239,792 but SAR 200,000 was booked: SAR 39,792 to top up before closing.
The Gregorian year alone added SAR 7,227 compared with a Hijri year.

⚠️ A planning and review tool, not a zakat return. Special sectors (financing, off-plan real estate, investment funds) are not covered.

🌐 Arabic / English with one click. Formulas only, no macros.

## Sheet map

| Sheet | What it does |
|---|---|
| `Start` | Language switch, quick guide and notes |
| `Dashboard` | Zakat due, provision check, base build-up, limits, largest deductions |
| `Setup` | Company, zakat year, Hijri or Gregorian year, days, zakat booked |
| `BalanceSheet` | Year-end balances with a zakat code (1-7) for each line |
| `Profit` | Book net profit and adjustments to the adjusted net profit |
| `ZakatBase` | Step-by-step base: placement, cap, limits, rate and zakat due |
| `Checks` | 10 integrity checks |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Start` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7534955053967654912/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7534955274596446209/)

---

<a id="arabic"></a>

<div dir="rtl">

## حاسبة الزكاة

> الزكاة المسجلة في الدفاتر 200 ألف ريال، والمستحقة فعلاً حسب اللائحة الجديدة 240 ألف ريال.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Zakat_Calculator_ZATCA_EN_AR.xlsx`](Zakat_Calculator_ZATCA_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/600-zakat-tax-ksa/601-zakat-calculator/Zakat_Calculator_ZATCA_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

منذ 2024 يُحسب الوعاء الزكوي وفق اللائحة التنفيذية الجديدة للزكاة (1445هـ). الطريقة تغيرت: الأرصدة الختامية، وربط الالتزامات بالأصول التي تمولها، وحد أدنى وحد أعلى للوعاء.

### 📥 المدخلات
- الميزانية الختامية، وكل بند له رمز زكوي من 1 إلى 7
- صافي الربح الدفتري وتعديلاته للوصول لصافي الربح المعدل
- نوع السنة (هجرية أو ميلادية) وعدد أيامها، والزكاة المسجلة في الدفاتر

### 🧮 الوعاء الزكوي
- حقوق الملكية وما في حكمها، ومنها المخصصات وقروض الشركاء المعاملة كحقوق ملكية
- الالتزامات المضافة بعد التوجيه (م 25)، بحد أقصى قيمة الأصول المحسومة
- الحسميات: الأصول الثابتة وحق الاستخدام وغير الملموسة والاستثمارات المحلية والمواد الخام
- الحد الأدنى (م 27) والحد الأعلى (م 28) للوعاء

### 📊 الزكاة المستحقة
- النسبة حسب عدد الأيام الفعلي: 2.5777% للسنة من 365 يوماً
- مقارنة الزكاة المستحقة بالمخصص في الدفاتر، وقيد الزكاة الشهري

### 🚩 لوحة من صفحة واحدة
- حكم واضح: المخصص كافٍ، أو يحتاج استكمال، أو فيه زيادة
- من حقوق الملكية إلى الوعاء، وأكبر الحسميات، و10 فحوصات سلامة

### 📌 حالة الاختبار
شركة صناعية حقوق ملكيتها 26.8 مليون ريال، لكن وعاءها الزكوي 9.3 مليون بعد حسم 29.3 مليون من الأصول الثابتة والاستثمارات والمواد الخام.
من التزامات قيمتها 20.3 مليون ريال، أُضيف للوعاء 11.7 مليون فقط بعد التوجيه.
الزكاة المستحقة 239,792 ريال والمسجل 200,000 فقط: مطلوب استكمال 39,792 ريال قبل الإقفال.
السنة الميلادية وحدها أضافت 7,227 ريال مقارنة بالسنة الهجرية.

⚠️ أداة تخطيط ومراجعة وليست إقراراً زكوياً. القطاعات الخاصة (التمويل، البيع على الخارطة، الصناديق الاستثمارية) غير مشمولة.

🌐 عربي / إنجليزي بضغطة واحدة. معادلات فقط بدون ماكرو.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Start` | اختيار اللغة ودليل سريع وملاحظات |
| `Dashboard` | الزكاة المستحقة ومطابقة المخصص وتكوين الوعاء والحدود وأكبر الحسميات |
| `Setup` | الشركة وسنة الزكاة ونوع السنة وعدد الأيام والزكاة المسجلة |
| `BalanceSheet` | الأرصدة الختامية مع رمز زكوي (1-7) لكل بند |
| `Profit` | صافي الربح الدفتري وتعديلاته للوصول لصافي الربح المعدل |
| `ZakatBase` | الوعاء خطوة بخطوة: التوجيه والسقف والحدود والنسبة والزكاة المستحقة |
| `Checks` | 10 فحوصات سلامة |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Start` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
