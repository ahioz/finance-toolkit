# HR & Payroll System (KSA)

**نظام شؤون العاملين والرواتب**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/800-hr-payroll/801-hr-payroll/) · [العربية](#arabic)

> Payroll is where small errors turn into big trust problems. One wrong GOSI rate, one missed sick-leave rule, and it's the employee who notices first.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`HR_Payroll_System_EN_AR.xlsx`](HR_Payroll_System_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/800-hr-payroll/801-hr-payroll/HR_Payroll_System_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

A complete HR and payroll system in Excel, built around Saudi rules: attendance, payroll, GOSI, WPS, leave and end of service for up to 150 employees.

### 👥 Employees & attendance
- Employee file: salary components, department, nationality, GOSI system, IBAN, hire and termination dates
- Monthly attendance sheets: mark exceptions only (absent, unpaid, sick, annual leave, business trip…)
- Lateness and overtime, or paste fingerprint-device data directly

### 💰 Payroll
- Proration for joiners and leavers by calendar days
- Overtime per Labour Law Art. 107 (hourly wage + 50% of basic hourly wage)
- Sick leave per Art. 117 (30 days full pay, 60 days at 75%, then unpaid), tracked across the year
- Bonuses, commissions, penalties and loans with automatic instalments

### 🏛️ GOSI & compliance
- Saudis: annuities under the old or new system, with the new-system rate stepping up every July, plus SANED and occupational hazards
- Non-Saudis: 2% occupational hazards, employer only
- Contributory wage = basic + housing, capped at SAR 45,000
- WPS bank file and Saudization ratio

### 📑 Outputs
- Payroll register, payslips and the payroll journal entry for the accounting file
- Annual leave balances and end-of-service provision (Art. 84) with the resignation amount (Art. 85)
- Dashboard and cost analysis by department and month

### 📌 Sample case
A 32-employee trading company for a full year: December employer cost SAR 641K, net pay SAR 564K, Saudization 40.6% and year-to-date employer cost of SAR 5.8M. All four payroll checks pass: journal entry balanced, WPS file matches, departments reconcile, no employee without a department.

Capacity: 150 employees, 1,000 adjustment lines, 100 loans, 3,000 fingerprint lines. 🌐 Arabic / English from one dropdown (`Settings!C4`). Formulas only, no macros. Review the rates in `Settings` whenever GOSI or the Labour Law changes.

## Sheet map

| Sheet | What it does |
|---|---|
| `Dashboard` | Headcount, Saudization, cost KPIs, checks, charts |
| `Guide` | Monthly cycle and rules applied |
| `Settings` | Language, month, working time, overtime, GOSI rates, EOSB, accounts |
| `Departments` | Departments and cost centers |
| `Employees` | Employee master data |
| `Att_01 … Att_12` | Monthly attendance (exceptions only) |
| `Fingerprint` | Paste device data for lateness and overtime |
| `Adjustments / Loans` | Earnings, deductions and loan instalments |
| `Payroll` | Full-year payroll engine |
| `Payroll_Month / Payslip` | Register and payslip for the selected month |
| `WPS` | Wage Protection bank file |
| `Leave / EOSB` | Leave balances and end-of-service |
| `Analysis` | Cost by department and month |
| `Payroll_JE` | Payroll journal entry for the accounting file |
| `Lang` | Translation table behind every label |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Settings` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7532734251230720000/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7532734472790700032/)

---

<a id="arabic"></a>

<div dir="rtl">

## نظام شؤون العاملين والرواتب

> الرواتب هي المكان الذي يتحول فيه الخطأ الصغير إلى مشكلة ثقة كبيرة. نسبة تأمينات خاطئة أو قاعدة إجازة مرضية منسية… وأول من يلاحظها هو الموظف.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`HR_Payroll_System_EN_AR.xlsx`](HR_Payroll_System_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/800-hr-payroll/801-hr-payroll/HR_Payroll_System_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

نظام متكامل لشؤون الموظفين والرواتب على Excel، مبني على الأنظمة السعودية: الحضور والرواتب والتأمينات وحماية الأجور والإجازات ونهاية الخدمة لحتى 150 موظفاً.

### 👥 الموظفون والحضور
- ملف الموظف: مكونات الراتب والإدارة والجنسية ونظام التأمينات والآيبان وتاريخ التعيين وانتهاء الخدمة
- كشوف حضور شهرية: تسجّل الاستثناءات فقط (غياب، بدون أجر، مرضي، سنوية، انتداب…)
- التأخير والإضافي، أو لصق بيانات جهاز البصمة مباشرة

### 💰 الرواتب
- احتساب نسبي للمعيّنين والمنتهية خدمتهم حسب الأيام التقويمية
- الإضافي وفق المادة 107 (أجر الساعة + 50% من الأجر الأساسي للساعة)
- الإجازة المرضية وفق المادة 117 (30 يوماً بأجر كامل، و60 يوماً بـ 75%، ثم بدون أجر) مع المتابعة على مدار السنة
- المكافآت والعمولات والجزاءات والسلف بأقساط تلقائية

### 🏛️ التأمينات والالتزام
- السعوديون: المعاشات بالنظام القديم أو الجديد مع زيادة نسبة النظام الجديد كل يوليو، إضافة إلى ساند والأخطار المهنية
- غير السعوديين: 2% أخطار مهنية على المنشأة فقط
- الأجر الخاضع = الأساسي + السكن بحد أعلى 45,000 ريال
- ملف حماية الأجور للبنك ونسبة التوطين

### 📑 المخرجات
- كشف الرواتب وقسائم الرواتب وقيد الرواتب لملف المحاسبة
- أرصدة الإجازات السنوية ومخصص نهاية الخدمة (المادة 84) مع مبلغ الاستقالة (المادة 85)
- لوحة مؤشرات وتحليل التكلفة حسب الإدارة والشهر

### 📌 حالة الاختبار
شركة تجارية بـ 32 موظفاً لسنة كاملة: تكلفة المنشأة في ديسمبر 641 ألف ريال، وصافي الرواتب 564 ألف ريال، ونسبة التوطين 40.6%، وتكلفة المنشأة منذ بداية السنة 5.8 مليون ريال. والفحوصات الأربعة ناجحة: قيد الرواتب متوازن، وملف التحويل مطابق، والإدارات مطابقة، ولا يوجد موظف بدون إدارة.

السعة: 150 موظفاً، و1,000 سطر تسويات، و100 سلفة، و3,000 سطر بصمة. 🌐 عربي / إنجليزي من قائمة واحدة (`Settings!C4`). معادلات فقط بدون ماكرو. راجع النسب في `Settings` عند أي تغيير في التأمينات أو نظام العمل.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Dashboard` | عدد الموظفين والتوطين ومؤشرات التكلفة والفحوصات والرسوم |
| `Guide` | الدورة الشهرية والقواعد المطبقة |
| `Settings` | اللغة والشهر وساعات العمل والإضافي ونسب التأمينات ونهاية الخدمة والحسابات |
| `Departments` | الإدارات ومراكز التكلفة |
| `Employees` | بيانات الموظفين |
| `Att_01 … Att_12` | الحضور الشهري (الاستثناءات فقط) |
| `Fingerprint` | لصق بيانات البصمة للتأخير والإضافي |
| `Adjustments / Loans` | الاستحقاقات والاستقطاعات وأقساط السلف |
| `Payroll` | محرك الرواتب للسنة كاملة |
| `Payroll_Month / Payslip` | كشف الرواتب والقسيمة للشهر المختار |
| `WPS` | ملف حماية الأجور للبنك |
| `Leave / EOSB` | أرصدة الإجازات ونهاية الخدمة |
| `Analysis` | التكلفة حسب الإدارة والشهر |
| `Payroll_JE` | قيد الرواتب لملف المحاسبة |
| `Lang` | جدول الترجمة لكل العناوين |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Settings` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
