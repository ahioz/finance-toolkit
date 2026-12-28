# 402 · Menu engineering (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/400-profitability-pricing/402-menu-engineering/)

> Chicken kabsa sells the most on this menu, and it is a Plowhorse: 42% food cost, priced 45 against a target of 53.

Which dishes earn, and which only sell? Every dish is classified within its category by popularity and contribution per plate (Kasavana and Smith): Stars, Plowhorses, Puzzles and Dogs. The dashboard shows the menu matrix, the target price and the next price step for each dish to review, and what repricing, promoting and replacing dishes is worth a year. Change the popularity factor and the assumptions from a list.

**Use it with your own menu:** fill in one Excel file, click Refresh, and the dashboard engineers your menu. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows).

### Just want to look?

Download [`Menu-Engineering.pbix`](Menu-Engineering.pbix) and open it. It comes with sample data for an illustrative restaurant, so every page works straight away.

### Use your own numbers (about 15 minutes the first time)

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`Menu-Engineering.pbix`](Menu-Engineering.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/400-profitability-pricing/402-menu-engineering/Menu-Engineering.pbix), the dashboard
- [`Menu-Data-Template.xlsx`](Menu-Data-Template.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/400-profitability-pricing/402-menu-engineering/Menu-Data-Template.xlsx), the Excel file you fill in

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `Menu-Data-Template.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\Menu-Data-Template.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Fill in the Excel file.** Open it and follow the tabs from left to right. Yellow cells are the ones you type in; grey cells are formulas.

| Tab | What you do |
|---|---|
| Start | Read the steps |
| Settings | Outlet name, currency, the period and how many months it covers, VAT and whether menu prices include it, compare within category or the whole menu, the popularity factor, the maximum price step, and the assumptions for the opportunities |
| Categories | Your menu sections |
| Items | One row per dish: category, units sold in the period (from the POS), menu price and the recipe cost of one portion |
| Checks | Every row should say **OK**. If one says **FIX**, the row tells you what to change |

**Step 4. Open the dashboard and click Refresh.** Open `Menu-Engineering.pbix`, then click **Refresh** on the Home tab at the top. Page 6, *Data checks*, should say **All checks passed**.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\Menu-Data-Template.xlsx`. Browsers sometimes name a second download `Menu-Data-Template (1).xlsx`: rename it |
| Page 6 shows a red check | Open the Excel file, go to the *Checks* tab and the *Check* column of the Items sheet, fix the rows, save, then click Refresh again |
| A dish is missing from the matrix | It has no units sold in the period, so it is left out |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | Net sales, food cost, contribution, dishes to review and the yearly opportunity, share of plates against share of contribution by class, and a written summary |
| 2 Menu matrix | The four boxes: Puzzles, Stars, Dogs and Plowhorses, with each dish's plates, menu mix and contribution per plate |
| 3 Dishes | Every dish: price, food cost, contribution, menu mix, class, target price and next price step |
| 4 Categories | Sales, food cost, contribution and the Stars and Dogs of each menu section |
| 5 Opportunities | The value of repricing Plowhorses, promoting Puzzles and replacing Dogs, per period and per year, and the price review list |
| 6 Data checks | Is the Excel file complete? |

![Menu matrix](images/02-menu-matrix.png)
![Dishes](images/03-dishes.png)
![Opportunities](images/05-opportunities.png)

## How the numbers are worked out

**Net price** = menu price ÷ (1 + VAT) when prices include VAT. **Contribution per plate** = net price − recipe cost. **Food cost %** = recipe cost ÷ net price.

**Popularity.** A dish is popular when its share of the plates sold in its group is at least the popularity factor × an equal share (70% × 1 ÷ number of dishes in the group).

**Contribution.** A dish earns well when its contribution per plate is at least the group's average (total contribution ÷ plates).

**Classes.** Popular and earns well: *Star*. Popular, earns less: *Plowhorse*. Earns well, not popular: *Puzzle*. Neither: *Dog*. The group is the dish's category, or the whole menu if you pick that in Settings.

**Target price** (Plowhorses and Dogs) = (recipe cost + the group's average contribution) × (1 + VAT), rounded up. **Next step** moves towards it by no more than the maximum increase per step.

**Opportunities.** Reprice: Plowhorse plates × ((1 − plates lost) × (net price × (1 + increase) − cost) − today's contribution). Promote: Puzzle contribution × the extra plates. Replace: Dog plates × (share kept × the group's average contribution − the Dog's contribution). Per year = per period ÷ months × 12.

The unit economics run in Power Query when you click Refresh; the lists only move the popularity factor and the assumptions.

## Data model

| Table | Role |
|---|---|
| `Items` | Every dish with its net price, food cost, contribution, menu mix, group average, target price and next step |
| `Classes`, `Opportunities` | The four classes with their action, and the three opportunities |
| `Popularity Lever`, `Price Lever`, `Promotion Lever` | The lists (the first choice, *Excel setting*, uses the Settings sheet) |
| `Insights`, `Settings`, `DataChecks` | The summary, the settings and the data checks |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\Menu-Data-Template.xlsx`). The CSV files in [`data/`](data/) are the sample inputs the template was filled from.

## Notes

- Sample data for an illustrative restaurant with 20 dishes, for illustration only.
- The numbers match the [Excel version](../../../excel/400-profitability-pricing/402-menu-engineering/) of this tool dish by dish.
- Estimates only: test a price change on a few dishes first and track the plates for 4 to 6 weeks.

---

<div dir="rtl">

## هندسة قائمة الطعام (Power BI)

> الكبسة هي الأكثر مبيعاً في هذه القائمة، لكنها "حصان عمل": تكلفة الطعام 42%، وسعرها 45 مقابل سعر مستهدف 53.

أي الأطباق تربح، وأيها يُباع فقط؟ كل طبق يُصنَّف داخل قسمه حسب الشعبية والمساهمة للطبق (كاسافانا وسميث): نجوم وأحصنة عمل وألغاز وكلاب. تعرض اللوحة مصفوفة القائمة والسعر المستهدف وخطوة السعر التالية لكل طبق يحتاج مراجعة، وقيمة رفع الأسعار والترويج والاستبدال في السنة. غيّر معامل الشعبية والافتراضات من قائمة.

**لبياناتك:** نزّل `Menu-Engineering.pbix` و`Menu-Data-Template.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. أدخل الإعدادات والأقسام والأطباق (الكمية المباعة والسعر وتكلفة الوصفة)، ثم افتح الـ pbix واضغط Refresh.

</div>
