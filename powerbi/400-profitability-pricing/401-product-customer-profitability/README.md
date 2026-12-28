# 401 · Product and customer profitability (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/400-profitability-pricing/401-break-even-profitability/)

> The biggest customer brings 20% of sales but only 5% of the margin. After discounts, rebates, delivery and slow payment, it earns 3.8%.

Which products and customers really make money. The dashboard takes your monthly sales, the cost of each product and, if you have it, what each customer costs to serve. It shows the margin on every product and every customer, how far sales can fall before a loss, and what a discount or a price change really does to profit.

**Use it with your own numbers:** fill in one Excel file, click Refresh, and the dashboard shows your company. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Profitability-Dashboard.pbix`](Profitability-Dashboard.pbix) and open it. It comes with sample data for a fictional company, so every page works straight away. On page 5, pick a price, volume or cost change from the lists at the top.

### Use your own numbers (about 20 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Profitability-Dashboard.pbix`](Profitability-Dashboard.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/400-profitability-pricing/401-product-customer-profitability/Profitability-Dashboard.pbix), the dashboard
- [`Profit-Data-Template.xlsx`](Profit-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/400-profitability-pricing/401-product-customer-profitability/Profit-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Profit-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Profit-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Company name, currency, display unit, your cost of financing (for customers who pay late) and the operating profit you are aiming for |
| Sales | One row per month, customer and product from your ERP's sales report: units, gross sales at list price and the discount given. Branch is optional |
| Products | Every product with its category, list price and variable cost per unit (purchase cost, packaging, freight in) |
| Customers | **Optional.** What each customer costs to serve: year-end rebate %, sales commission %, delivery and merchandising per month, and how many days they take to pay. Leave it empty to see product margin only |
| Fixed Costs | Monthly fixed costs: salaries, rent, utilities, depreciation. Mark non-cash costs with No |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Profitability-Dashboard.pbix`, then click **Refresh** on the Home tab at the top. Page 7, *Data checks*, should say **All checks passed**.

**Every month after that:** paste the new month's sales, update product costs if they changed, save the Excel file and click **Refresh**.

### Good to know

- **Gross sales are at list price, and the discount is a separate positive amount.** Net sales = gross sales − discount.
- **Any number of months works.** Fixed costs are counted for every month from the first to the last month on the Sales tab.
- **Full amounts, not thousands.** The Settings tab decides how they are shown.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Profit-Data-Template.xlsx`. Browsers sometimes name a second download `Profit-Data-Template (1).xlsx`: rename it |
| Page 7 shows a red check | Open the Excel file, go to the *Checks* tab and fix the rows marked FIX, save, then click Refresh again |
| A product shows a 100% margin | It is missing from the Products tab, so its cost is taken as zero. Add it with its cost per unit |
| A customer shows no cost to serve | It is not on the Customers tab. Add it, or leave it if you only want product margin |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Net sales, product contribution, cost to serve, contribution after cost to serve, operating profit and margin of safety, with charts and a written summary |
| 2 Products | Margin on every product, its share of sales and of contribution, a class (Star, Workhorse, Niche, Review) and the next step |
| 3 Customers | Margin on every customer after discounts and cost to serve, a rating from A to C and the next step |
| 4 Cost to serve | Rebates, commission, delivery, merchandising and the cost of slow payment, customer by customer |
| 5 Break-even and what-if | Break-even sales, margin of safety and operating leverage; what happens if price, volume, unit cost or fixed costs change; the extra volume a discount needs and the volume a price rise can afford to lose |
| 6 Months and branches | Margins month by month, margin by category and month, and each branch after cost to serve |
| 7 Data checks | Is the Excel file complete? Rows read, months, products missing a cost and the fixed costs read |

![Products](images/02-products.png)
![Customers](images/03-customers.png)
![Cost to serve](images/04-cost-to-serve.png)
![Break-even and what-if](images/05-break-even-what-if.png)

## How the numbers are worked out

**Product contribution** = net sales − units × variable cost per unit.

**Cost to serve**, for customers on the Customers tab:
- rebate % and commission % × net sales;
- delivery and merchandising per month, shared over that customer's products by net sales;
- slow payment: net sales × payment days ÷ 365 × cost of financing.

**Contribution after cost to serve** = product contribution − cost to serve. **Operating profit** = that, less fixed costs.

**Break-even sales** = fixed costs ÷ contribution margin after cost to serve. **Margin of safety** = how far net sales can fall before a loss. **Operating leverage** = contribution ÷ operating profit: a 1% fall in sales cuts profit by that many %.

**Discounts and price rises.** With a contribution margin *m*, a discount *d* needs *m ÷ (m − d) − 1* more units to earn the same; a price rise *p* can lose *1 − m ÷ (m + p)* of units and still earn the same.

**Product class.** A big seller sells at least an average share of sales (1 ÷ number of products); a good margin is at or above the company's product margin. Star: both. Workhorse: big seller, thin margin. Niche: small, good margin. Review: small and thin.

**Customer rating.** A: margin after cost to serve at or above the company average. B: from 10% up to the average. C: below 10%.

## Data model

| Table | Role |
|---|---|
| `Sales` | One row per month, customer and product: units, gross sales, discount, net sales, variable cost, each cost-to-serve item and both contributions, worked out in Power Query |
| `Products` | Product, category, list price and cost per unit. Products sold but missing from the Products tab are added and flagged |
| `Customers` | Customer, segment and payment days. Customers missing from the Customers tab are added with no cost to serve |
| `Months` | Every month from the first to the last month of sales |
| `Fixed Costs` | Monthly fixed costs, cash or non-cash |
| `Settings` | Company, currency, unit, cost of financing and target profit |
| `Price Change`, `Volume Change`, `Cost Change`, `Fixed Cost Change` | The what-if lists on page 5 |
| `Discount Levels`, `Price Rise Levels`, `What-if Compare`, `Insights` | Rows for the discount and price tables, the comparison and the summary |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Profit-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample data the template was filled from.

## Notes

- Sample data for a fictional Saudi food distributor with 15 products, 16 customers and 3 branches, December 2025 to November 2026, for illustration only. The customers are the same as in [302 Receivables aging and collection](../../300-cash-working-capital/302-receivables-collection/).
- The what-if assumes the product mix stays the same.

---

<div dir="rtl">

## ربحية المنتجات والعملاء (Power BI)

> أكبر عميل يمثل 20% من المبيعات لكنه يحقق 5% فقط من الهامش. بعد الخصومات وخصومات نهاية السنة والتوصيل وتأخر السداد، هامشه 3.8%.

أي المنتجات والعملاء يحققون ربحاً فعلاً. اللوحة تأخذ مبيعاتك الشهرية وتكلفة كل منتج، واختيارياً تكلفة خدمة كل عميل، وتعرض هامش كل منتج وكل عميل، وإلى أي حد يمكن أن تنخفض المبيعات قبل الخسارة، وأثر الخصم أو تغيير السعر الحقيقي على الربح.

**لبياناتك:** نزّل `Profitability-Dashboard.pbix` و`Profit-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات، والمبيعات الشهرية لكل عميل ومنتج، وتكلفة كل منتج، والمصاريف الثابتة، واختيارياً تكلفة خدمة العملاء، ثم افتح الـ pbix واضغط Refresh. كل شهر: أضف مبيعات الشهر الجديد واضغط Refresh.

</div>
