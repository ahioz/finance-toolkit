# Inventory Management System

**نظام إدارة المخازن**

[⬅ All tools](../../../README.md) · [Power BI version](../../../powerbi/700-inventory/701-inventory-management/) · [العربية](#arabic)

> Your stock count can be right while your inventory value is wrong. And a full warehouse can still be a cash problem.

<p align="center"><img src="images/dashboard_en.jpg" width="900" alt="Dashboard (English)"></p>

## Download

- [`Inventory_Management_System_EN_AR.xlsx`](Inventory_Management_System_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/700-inventory/701-inventory-management/Inventory_Management_System_EN_AR.xlsx) (English + Arabic in one file)

## What's inside

A complete inventory management system in Excel: item master, movements across warehouses, moving-average costing and the analysis that tells you which stock is tying up cash.

### 📦 Setup
- Items with categories, units, barcodes, prices and min / reorder / max levels
- Up to 5 warehouses, plus customers and suppliers

### 🔄 Movements
- One line per movement: opening balance, purchase, sale, returns, adjustments and transfers between warehouses
- Moving weighted-average cost, updated on every priced receipt
- A check column warns about negative stock, unknown items and dates out of order

### 📊 Reports & analysis
- Item card and stock balance by warehouse
- Turnover, days of stock, ABC classification, slow and dead stock, margin by item
- Reorder report and a stock-count sheet with variances
- Purchases and sales registers, monthly summary
- Inventory journal entry ready to copy into the accounting file

### 📌 Sample case
35 active items and SAR 1.34M of net sales in a year. Stock is worth SAR 381K and turns 3.2 times a year (114 days of stock), and SAR 67K of it, about 18%, is slow or dead stock. Four items are already below their reorder level.

Capacity: 500 items, 4,000 movement lines, 5 warehouses. 🌐 Arabic / English from one dropdown (`Settings!C4`). Formulas only, no macros. Enter movements in date order so the moving average stays correct.

## Sheet map

| Sheet | What it does |
|---|---|
| `Dashboard` | Stock value, turnover, slow stock, checks, top items, charts |
| `Guide` | How it works and definitions |
| `Settings` | Language, company, period, ABC and slow-stock limits |
| `Categories / Warehouses` | Item groups and warehouses |
| `Items` | Item master with prices and stock levels |
| `Customers / Suppliers` | Partner master data |
| `Transactions` | Every stock movement, with moving-average cost |
| `Item_Card` | Movement history for one item |
| `Stock_Balance` | Quantity and value by item and warehouse |
| `Analysis` | Turnover, ABC, slow and dead stock, margins |
| `Reorder` | Items at or below reorder level |
| `Stock_Count` | Physical count and variances |
| `Purchases_Register / Sales_Register` | Registers by document |
| `Monthly` | Monthly sales, purchases and stock value |
| `Inventory_JE` | Journal entry for the accounting file |
| `Lang` | Translation table behind every label |

## How to use

1. Download the `.xlsx` file above (click the file, then **Download raw file**).
2. Open the `Settings` sheet and pick **English** or **العربية**. Every sheet switches language.
3. Replace the blue input cells with your own figures. The sample data is illustrative.
4. Review the `Dashboard`, then the `Checks` sheet: every check should show OK.

Built with Excel formulas only: no macros, no add-ins. [Original LinkedIn post (EN)](https://www.linkedin.com/feed/update/urn:li:activity:7532734672511045632/) · [Arabic post](https://www.linkedin.com/feed/update/urn:li:activity:7532734875787796481/)

---

<a id="arabic"></a>

<div dir="rtl">

## نظام إدارة المخازن

> ممكن يكون الجرد صحيحاً… وقيمة المخزون خاطئة. وممكن يكون المستودع ممتلئاً… والشركة تعاني من نقص السيولة.

<p align="center"><img src="images/dashboard_ar.jpg" width="900" alt="لوحة المؤشرات (عربي)"></p>

### التحميل

- [`Inventory_Management_System_EN_AR.xlsx`](Inventory_Management_System_EN_AR.xlsx) · [⬇ تحميل مباشر](https://github.com/ahioz/finance-toolkit/raw/main/excel/700-inventory/701-inventory-management/Inventory_Management_System_EN_AR.xlsx) (عربي وإنجليزي في ملف واحد)

نظام متكامل لإدارة المخازن على Excel: بيانات الأصناف، والحركة بين المستودعات، والتكلفة بالمتوسط المرجح المتحرك، والتحليل الذي يوضح أي مخزون يحجز السيولة.

### 📦 التجهيز
- أصناف بالمجموعات والوحدات والباركود والأسعار والحد الأدنى وحد الطلب والحد الأقصى
- حتى 5 مستودعات، مع العملاء والموردين

### 🔄 الحركة
- سطر لكل حركة: رصيد أول المدة، مشتريات، مبيعات، مرتجعات، تسويات، وتحويلات بين المستودعات
- التكلفة بالمتوسط المرجح المتحرك، تتحدث مع كل استلام بسعر
- عمود فحص ينبّه للرصيد السالب والأصناف غير المعرّفة والتواريخ غير المرتبة

### 📊 التقارير والتحليل
- كارت الصنف ورصيد المخزون حسب المستودع
- معدل الدوران وأيام التخزين وتصنيف ABC والأصناف الراكدة والمتوقفة وهامش كل صنف
- تقرير إعادة الطلب وورقة الجرد الفعلي مع الفروقات
- سجل المشتريات والمبيعات وملخص شهري
- قيد المخزون جاهز للنسخ إلى ملف المحاسبة

### 📌 حالة الاختبار
35 صنفاً نشطاً ومبيعات صافية 1.34 مليون ريال في السنة. قيمة المخزون 381 ألف ريال ويدور 3.2 مرة في السنة (114 يوم تخزين)، ومنه 67 ألف ريال، حوالي 18%، مخزون راكد أو متوقف. وأربعة أصناف بالفعل تحت حد الطلب.

السعة: 500 صنف، و4,000 سطر حركة، و5 مستودعات. 🌐 عربي / إنجليزي من قائمة واحدة (`Settings!C4`). معادلات فقط بدون ماكرو. أدخل الحركات بترتيب التاريخ ليبقى المتوسط المرجح صحيحاً.

### خريطة الأوراق

| الورقة | الوظيفة |
|---|---|
| `Dashboard` | قيمة المخزون والدوران والراكد والفحوصات وأهم الأصناف والرسوم |
| `Guide` | طريقة العمل والتعريفات |
| `Settings` | اللغة والشركة والفترة وحدود ABC والراكد |
| `Categories / Warehouses` | مجموعات الأصناف والمستودعات |
| `Items` | بيانات الأصناف بالأسعار وحدود المخزون |
| `Customers / Suppliers` | بيانات العملاء والموردين |
| `Transactions` | كل حركات المخزون مع المتوسط المرجح |
| `Item_Card` | حركة صنف واحد |
| `Stock_Balance` | الكمية والقيمة لكل صنف ومستودع |
| `Analysis` | الدوران وABC والراكد والهوامش |
| `Reorder` | الأصناف عند حد الطلب أو أقل |
| `Stock_Count` | الجرد الفعلي والفروقات |
| `Purchases_Register / Sales_Register` | سجل المشتريات والمبيعات |
| `Monthly` | المبيعات والمشتريات وقيمة المخزون شهرياً |
| `Inventory_JE` | قيد المخزون لملف المحاسبة |
| `Lang` | جدول الترجمة لكل العناوين |

### طريقة الاستخدام

1. حمّل ملف `.xlsx` من الأعلى (اضغط على الملف ثم **Download raw file**).
2. افتح ورقة `Settings` واختر **العربية** أو **English**، وتتحول كل الأوراق للغة المختارة.
3. استبدل خلايا المدخلات الزرقاء بأرقامك. بيانات المثال توضيحية فقط.
4. راجع `Dashboard` ثم ورقة `Checks`: كل الفحوصات يجب أن تظهر OK.

</div>

---

**Ahmed Hamdy**: Finance Manager · Financial Controller · Riyadh, KSA · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail/)
