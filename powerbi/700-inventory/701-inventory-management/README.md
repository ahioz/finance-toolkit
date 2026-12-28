# 701 · Inventory management (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/700-inventory/701-inventory-management/)

> The stock is worth 381k and turns 3.2 times a year. 67k of it hasn't sold in three months, while 4 items need reordering right now.

What is the stock worth, how fast does it turn, and where is cash stuck? Every movement is costed at moving weighted-average cost, then the dashboard shows the slow and dead stock, the ABC classes, what to reorder, what is above its maximum, the stock in each warehouse and the trend month by month. Change the slow-stock and ABC limits from a list and every number on the page follows.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard analyses your stock. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Inventory-Management.pbix`](Inventory-Management.pbix) and open it. It comes with sample data for a fictional trading company, so every page works straight away.

### Use your own numbers (about 30 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Inventory-Management.pbix`](Inventory-Management.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/700-inventory/701-inventory-management/Inventory-Management.pbix), the dashboard
- [`Inventory-Data-Template.xlsx`](Inventory-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/700-inventory/701-inventory-management/Inventory-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Inventory-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Inventory-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company name, currency, display unit, the analysis period, the days without a sale that make stock slow or dead, and the ABC limits |
| Warehouses | Your warehouses or branches: code and name (up to 10) |
| Categories | Item groups: code and name |
| Items | Every item: code, name, category, unit, purchase and sale price, min, reorder point, max, lead time and supplier (up to 500) |
| Movements | Every movement in date order: opening balance, purchase, sale, returns, transfers and adjustments (up to 4,000 lines). The Check column says if a line has a problem |
| Types | What each movement type does to stock and which price to enter |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Inventory-Management.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Inventory-Data-Template.xlsx`. Browsers sometimes name a second download `Inventory-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and the *Check* column of the Movements sheet, fix the lines, save, then click Refresh again |
| "Stock below zero" is not 0 | A sale or transfer took more than was in stock at that date: usually a purchase entered after the sale, or a missing opening balance |
| Average costs look wrong | Enter movements in date order: the moving average follows the order of the lines |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Stock value, net sales and margin, turnover and days of stock, slow and dead stock, items to reorder and above maximum, value by category and by movement, and a written summary |
| 2 ABC and slow stock | Every item with its stock, cost of sales, turnover, last sale, movement class and ABC class. Pick other slow, dead and class A limits from the lists |
| 3 Reorder | Items at or below the reorder point with the quantity to order up to the max, its cost, the supplier and the expected date; items above their maximum and the value over it |
| 4 Warehouses | Stock by warehouse after transfers, and by item and warehouse |
| 5 Monthly | Net sales, cost of sales, gross margin, net purchases and the stock value at each month end |
| 6 Data checks | Is the Excel file complete? Items and lines read, lines ignored, stock below zero, date order and unknown warehouses |

![ABC and slow stock](images/02-abc-slow-stock.png)
![Reorder](images/03-reorder.png)
![Warehouses](images/04-warehouses.png)
![Monthly](images/05-monthly.png)

## How the numbers are worked out

**Moving weighted-average cost.** For each item, across all warehouses, in the order the lines are entered. A priced receipt (opening balance, purchase, or adjustment + with a price) updates the average: (quantity before × average before + quantity received × price) ÷ quantity after. Every other movement leaves the stock at the average cost before it.

**Stock value** = quantity on hand at the end of the period × the item's latest average cost.

**Cost of sales** = sales less sales returns, valued at the average cost at the time of each line. **Gross margin** = net sales − cost of sales.

**Turnover** = cost of sales ÷ the average of opening and closing stock value. **Days of stock** = days in the period ÷ turnover.

**Movement class.** No stock; *No sales* if the item never sold; *Dead stock* if the last sale is older than the dead limit; *Slow moving* if older than the slow limit; otherwise *Active*. Slow and dead stock adds up slow, dead and never-sold items.

**ABC.** Items sorted by cost of sales: class A makes up the first share you pick (80% in the sample), B up to the second limit (95%), C the rest.

**Reorder.** An item is flagged when stock falls to its reorder point. The order quantity tops it up to the maximum, at the purchase price; it is expected after the item's lead time.

All the costing runs in Power Query when you click Refresh; the lists on page 2 only move the limits.

## Data model

| Table | Role |
|---|---|
| `Items` | Every item with its stock, average cost, value, sales, cost of sales, turnover, last sale, status, reorder quantity and ABC share |
| `StockByWh` | Quantity and value by item and warehouse |
| `Monthly` | Sales, cost of sales, purchases and month-end stock value |
| `Slow Lever`, `Dead Lever`, `ABC Lever` | The lists on page 2 (the first choice, *Excel setting*, uses the Settings sheet) |
| `Movement Classes`, `ABC Classes`, `Stock Status`, `Insights`, `Settings`, `DataChecks` | Chart rows, the summary, the settings and the data checks |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Inventory-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample inputs the template was filled from.

## Notes

- Sample data for a fictional trading company with 35 items, 3 warehouses and 1,163 movements in 2025, for illustration only.
- The numbers match the [Excel version](../../../excel/700-inventory/701-inventory-management/) of this tool line by line.

---

<div dir="rtl">

## إدارة المخازن (Power BI)

> قيمة المخزون 381 ألف ويدور 3.2 مرة في السنة. منها 67 ألف لم تُبع منذ ثلاثة أشهر، بينما 4 أصناف تحتاج إعادة طلب الآن.

كم تساوي البضاعة، وما سرعة دورانها، وأين السيولة المحبوسة؟ كل حركة تُقيّم بالمتوسط المرجح المتحرك، ثم تعرض اللوحة المخزون البطيء والراكد وتصنيف ABC وما يجب طلبه وما تجاوز الحد الأقصى والمخزون في كل مستودع والاتجاه الشهري. غيّر حدود الراكد وABC من قائمة، فتتغير كل أرقام الصفحة.

**لبياناتك:** نزّل `Inventory-Management.pbix` و`Inventory-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات والمستودعات والفئات والأصناف والحركات بترتيب التاريخ، ثم افتح الـ pbix واضغط Refresh.

</div>
