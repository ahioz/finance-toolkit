# Management Cockpit

**لوحة قيادة الإدارة**

[⬅ All tools](../../../README.md) · [العربية](#arabic)

> Most owners see last month's numbers too late to act on them. This puts results, cash, receivables, budget, branches, people, stock, zakat and VAT on one screen, from the trial balance you already have.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Management Cockpit dashboard (English)"></p>

## Download

- [`Management_Cockpit_EN_AR.xlsx`](Management_Cockpit_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/100-financial-reporting/106-management-cockpit/Management_Cockpit_EN_AR.xlsx) (English + Arabic in one file)

## What it does

Paste your monthly trial balance and the dashboard builds itself. Six selectors at the top change every number, arrow and chart on the page:

| Selector | Options |
|---|---|
| Year | Current or prior year |
| Month | Any month |
| View | Month, quarter to date or year to date |
| Cost center | All, or one branch, the central kitchen or head office |
| Channel | All, dine-in, delivery apps or catering |
| Compare | Last year or budget |

### 📊 On the dashboard
- 12 KPI cards with ▲▼ arrows against last year or budget: revenue, gross margin, prime cost, EBITDA, net profit, cash, orders, average ticket, food cost, labor cost, customer payment days and the lowest cash point in the next 13 weeks
- Revenue by month against last year, with the net margin line
- Revenue by channel, and where each riyal of revenue goes
- A bridge from revenue to net profit
- EBITDA margin by cost center, with a table of revenue, margin, prime cost and the change against the comparison
- Gauges for prime cost and the financial health score, and cash at each month end
- Active alerts, high priority first, each with a link to the screen behind it

### 🔎 Screens behind it
Income statement, balance sheet, cash flow (indirect), 13-week cash forecast, budget vs actual, branches, receivables, payables, banks and financing, people cost, inventory, ratios and a 0-100 health score, zakat and VAT with the compliance calendar, 19 alert rules and the data checks.

## What you need to fill in

**Required (two sheets):**

| Sheet | What goes in | How often |
|---|---|---|
| `TB` | Monthly trial balance: month-end date, account, cost center, closing balance (debit +, credit -) | Every month |
| `Accounts` | Each account linked to a statement line. A restaurant chart of accounts is already mapped | Once |

Plus `Setup`: company name, year and the reporting month.

**Optional (each one opens a screen):**

| Sheet | What goes in | Opens |
|---|---|---|
| `Budget` | Monthly budget by account | Budget vs actual, budget comparison |
| `AR_Aging` | Customer aging report from your system | Receivables detail |
| `AP_Aging` | Supplier aging report from your system | Payables detail |
| `Banks` | Facilities and the loan schedule | Banks and financing |
| `Orders` | Orders per month, cost center and channel | Orders and average ticket |
| `Headcount` | Employees and Saudis per cost center | Cost per employee, Saudization |
| `Stock` | Stock list with the last movement date | Slow-moving stock |

Leave any optional sheet empty and its screen tells you what it needs; everything else keeps working.

### 📌 Sample case
A fictitious restaurant group in Riyadh with three branches, a central kitchen and catering, two full years of data. Revenue grew from SAR 40.0M to 52.0M and net profit from 3.2M to 4.2M, yet cash fell from 4.5M to 0.6M. The cash flow statement shows why: receivables -3.9M, inventory -1.2M, payables -0.8M, a new branch -2.5M and dividends -0.7M. All checks pass.

🌐 Arabic / English from one dropdown (`Start!D4`). Formulas only, no macros. Excel 2016 or later, best in Excel 365.

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. On `Start`, pick **English** or **العربية**.
3. In `Setup`, enter the company, year and reporting month.
4. Paste your trial balance into `TB`, and check `Accounts` covers every account (rows marked `?` in `TB` are not mapped).
5. Open `Home` and use the selectors. Before you send the numbers, the `Checks` sheet should say **OK**.

The zakat figure is an indicative estimate for follow-up, not a zakat return. For the full calculation use [601 Zakat calculator](../../600-zakat-tax-ksa/601-zakat-calculator/).

---

<a id="arabic"></a>

<div dir="rtl">

## لوحة قيادة الإدارة

> أغلب أصحاب الشركات يشوفون أرقام الشهر بعد ما يفوت وقت التصرف. هذه اللوحة تضع النتائج والسيولة والتحصيل والموازنة والفروع والموظفين والمخزون والزكاة والضريبة في شاشة واحدة، من ميزان المراجعة الموجود عندك.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة قيادة الإدارة (عربي)"></p>

### التحميل

- [`Management_Cockpit_EN_AR.xlsx`](Management_Cockpit_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/100-financial-reporting/106-management-cockpit/Management_Cockpit_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

### ماذا تفعل

الصق ميزان المراجعة الشهري، وتُبنى اللوحة تلقائياً. ستة اختيارات في الأعلى تغيّر كل رقم وسهم ورسم في الصفحة:

| الاختيار | الخيارات |
|---|---|
| السنة | السنة الحالية أو السابقة |
| الشهر | أي شهر |
| العرض | الشهر، أو من أول الربع، أو من أول السنة |
| مركز التكلفة | الكل، أو فرع، أو المطبخ المركزي، أو الإدارة العامة |
| القناة | الكل، أو الصالة، أو تطبيقات التوصيل، أو التموين |
| المقارنة | السنة السابقة أو الموازنة |

### 📊 في اللوحة
- 12 مؤشراً بأسهم ▲▼ مقارنة بالسنة السابقة أو الموازنة: الإيراد، وهامش مجمل الربح، والتكلفة الأولية، والأرباح التشغيلية، وصافي الربح، والنقد، والطلبات، ومتوسط الفاتورة، وتكلفة الطعام، وتكلفة العمالة، وأيام سداد العملاء، وأدنى نقد خلال 13 أسبوعاً
- الإيراد الشهري مقابل السنة السابقة مع خط هامش صافي الربح
- الإيراد حسب القناة، وأين يذهب كل ريال من الإيراد
- جسر من الإيراد إلى صافي الربح
- هامش الأرباح التشغيلية لكل مركز تكلفة، مع جدول للإيراد والهامش والتكلفة الأولية والتغير عن المقارنة
- مؤشرات للتكلفة الأولية والصحة المالية، والنقد في نهاية كل شهر
- التنبيهات النشطة بالأولوية، ولكل تنبيه رابط للشاشة الخاصة به

### 🔎 الشاشات التفصيلية
قائمة الدخل، والمركز المالي، والتدفقات النقدية (غير مباشرة)، وتوقع السيولة لـ 13 أسبوعاً، والموازنة مقابل الفعلي، والفروع، والعملاء، والموردون، والبنوك والتمويل، وتكلفة الموظفين، والمخزون، والنسب ومؤشر صحة من 0 إلى 100، والزكاة والضريبة مع تقويم المواعيد النظامية، و19 قاعدة تنبيه، والفحوصات.

### ما الذي تدخله

**الإلزامي (شيتان):**

| الشيت | المحتوى | التكرار |
|---|---|---|
| `TB` | ميزان المراجعة الشهري: تاريخ نهاية الشهر، والحساب، ومركز التكلفة، والرصيد الختامي (مدين +، دائن -) | كل شهر |
| `Accounts` | ربط كل حساب ببند في القوائم. شجرة حسابات مطاعم مربوطة مسبقاً | مرة واحدة |

ومعهما `Setup`: اسم الشركة والسنة وشهر التقرير.

**الاختياري (كل شيت يفتح شاشة):**

| الشيت | المحتوى | يفتح |
|---|---|---|
| `Budget` | الموازنة الشهرية بالحساب | الموازنة مقابل الفعلي والمقارنة بالموازنة |
| `AR_Aging` | تقرير أعمار العملاء من نظامك | تفاصيل العملاء |
| `AP_Aging` | تقرير أعمار الموردين من نظامك | تفاصيل الموردين |
| `Banks` | التسهيلات وجدول القروض | البنوك والتمويل |
| `Orders` | الطلبات شهرياً لكل مركز تكلفة وقناة | الطلبات ومتوسط الفاتورة |
| `Headcount` | الموظفون والسعوديون لكل مركز تكلفة | تكلفة الموظف ونسبة السعودة |
| `Stock` | قائمة المخزون مع تاريخ آخر حركة | المخزون الراكد |

اترك أي شيت اختياري فارغاً وستخبرك شاشته بما تحتاجه، وكل الباقي يعمل.

### 📌 حالة الاختبار
مجموعة مطاعم وهمية في الرياض بثلاثة فروع ومطبخ مركزي وتموين، وبيانات سنتين كاملتين. الإيراد ارتفع من 40.0 إلى 52.0 مليون ريال، وصافي الربح من 3.2 إلى 4.2 مليون، ومع ذلك انخفض النقد من 4.5 إلى 0.6 مليون. وقائمة التدفقات النقدية توضح السبب: الذمم المدينة -3.9 مليون، والمخزون -1.2 مليون، والموردون -0.8 مليون، والفرع الجديد -2.5 مليون، والتوزيعات -0.7 مليون. وكل الفحوصات سليمة.

🌐 عربي / إنجليزي من قائمة واحدة (`Start!D4`). معادلات فقط بدون ماكرو. يعمل على Excel 2016 أو أحدث، والأفضل Excel 365.

### طريقة الاستخدام

1. حمّل ملف `.xlsx` أعلاه (اضغط على الملف ثم **Download raw file**).
2. من `Start` اختر **English** أو **العربية**.
3. في `Setup` أدخل الشركة والسنة وشهر التقرير.
4. الصق ميزان المراجعة في `TB`، وتأكد أن `Accounts` تغطي كل الحسابات (السطور التي عليها `?` في `TB` غير مربوطة).
5. افتح `Home` واستخدم الاختيارات. وقبل إرسال الأرقام، يجب أن تقول شاشة `Checks` **OK**.

رقم الزكاة تقدير إرشادي للمتابعة وليس إقراراً زكوياً. وللحساب الكامل استخدم [601 حاسبة الزكاة](../../600-zakat-tax-ksa/601-zakat-calculator/).

</div>
