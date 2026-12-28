# 801 · HR and payroll, KSA (Power BI)

[⬅ Power BI dashboards](../../README.md) · [⬅ All tools](../../../README.md) · [Excel version](../../../excel/800-hr-payroll/801-hr-payroll/)

> December cost 641k for 32 people. Saudization is 40.6%, and 2.0m of end-of-service is already owed.

What did people cost this month, what is owed, and how far is Saudization from target? The dashboard reads the [Excel HR and payroll system](../../../excel/800-hr-payroll/801-hr-payroll/), which does the payroll itself (attendance, overtime, sick leave, GOSI, loans, leave and end of service), and turns it into headcount, cost by month and department, GOSI, Saudization, leave and end-of-service owed. Pick a month, a salary raise or a Saudization target from a list.

**Use it with your own payroll:** keep running your payroll in the Excel file, save it, click Refresh. No Power BI skills needed.

![Overview](images/01-overview.png)

## How to use it

**You need:** [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), free from Microsoft (Windows), and Microsoft Excel.

### Just want to look?

Download [`HR-Payroll.pbix`](HR-Payroll.pbix) and open it. It comes with the sample payroll of a fictional 32-employee trading company, so every page works straight away.

### Use your own payroll

**Step 1. Download two files.** Click each file name, then the download button (↓) at the top right of the page:
- [`HR-Payroll.pbix`](HR-Payroll.pbix) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/powerbi/800-hr-payroll/801-hr-payroll/HR-Payroll.pbix), the dashboard
- [`HR_Payroll_System_EN_AR.xlsx`](../../../excel/800-hr-payroll/801-hr-payroll/HR_Payroll_System_EN_AR.xlsx) · [⬇ Direct download](https://github.com/ahioz/finance-toolkit/raw/main/excel/800-hr-payroll/801-hr-payroll/HR_Payroll_System_EN_AR.xlsx), the Excel payroll system

**Step 2. Put the Excel file in the right place.** Create a folder called `FinanceToolkit` on your C: drive and move `HR_Payroll_System_EN_AR.xlsx` into it. The full path must be:

```
C:\FinanceToolkit\HR_Payroll_System_EN_AR.xlsx
```

The dashboard always looks for the file there, so keep the folder name and the file name exactly as they are.

**Step 3. Run your payroll in Excel.** Fill in the Settings, Departments and Employees sheets, then each month the attendance, adjustments and loans. The [Excel guide](../../../excel/800-hr-payroll/801-hr-payroll/) explains every sheet. **Save the file in Excel**, so every formula has its value.

**Step 4. Open the dashboard and click Refresh.** Open `HR-Payroll.pbix`, then click **Refresh** on the Home tab at the top. Page 7, *Data checks*, should say **All checks passed**. The month list opens on the latest month with payroll.

### If something goes wrong

| What you see | What to do |
|---|---|
| An error saying the file can't be found | Check the file is at `C:\FinanceToolkit\HR_Payroll_System_EN_AR.xlsx`. Browsers sometimes name a second download `HR_Payroll_System_EN_AR (1).xlsx`: rename it |
| "Lines with no values" is not 0 | The file was saved without calculating. Open it in Excel, save, then click Refresh |
| "No department" is not 0 | An employee's department code is not on the Departments sheet |
| The numbers did not change | Save and close the Excel file first, then click Refresh |
| You want the Excel file in another folder | In Power BI: Transform data > Edit parameters > DataFile, paste the new path, then click Refresh |

## What's inside

| Page | What it answers |
|---|---|
| 1 Overview | For the month you pick: headcount, Saudization, gross pay, net pay, employer cost and the year to date, cost by month and by department, and a written summary |
| 2 Monthly | Every month: headcount, Saudis, gross pay, overtime, deductions, net pay, GOSI, end-of-service and employer cost |
| 3 Departments | Cost and headcount (Saudi and non-Saudi) by department, the annual run-rate and what a salary raise would add |
| 4 GOSI and Saudization | Contributory wages, employee and employer shares by nationality, Saudization by month and the Saudi hires a target needs |
| 5 Leave and end of service | Leave days owed and their value, end of service owed (Art. 84) and if everyone resigned (Art. 85), by employee |
| 6 Employees | Every employee with the month's pay and the cost for the year |
| 7 Data checks | Is the Excel file complete and calculated? |

![Departments and a salary raise](images/03-departments-raise.png)
![GOSI and Saudization](images/04-gosi-saudization.png)
![Leave and end of service](images/05-leave-end-of-service.png)

## How the numbers are worked out

The payroll is calculated in the Excel file, under Saudi rules: proration for joiners and leavers, overtime (Art. 107), sick leave (Art. 117), GOSI with the contributory wage cap, loans, leave balances and end of service (Art. 84 and 85). The dashboard reads the results:

**Employer cost** = gross pay + GOSI employer share + end-of-service expense for the month.

**Saudization** = Saudi employees ÷ headcount in the month. **Saudi hires needed** for a target, if everyone else stays = (target × headcount − Saudis) ÷ (1 − target), rounded up.

**Annual run-rate** = 12 × (contract salaries + GOSI employer share + end-of-service expense) of the month you pick; bonuses and overtime are left out. **A raise adds** about run-rate × the raise, since GOSI and end of service move with salaries (the GOSI cap aside).

## Data model

| Table | Role |
|---|---|
| `Payroll` | One line per employee per month, read from the Payroll sheet |
| `Employees` | Employee details, with the leave balance and end-of-service from the Leave and EOSB sheets |
| `Months`, `Month Picker` | Month labels for the charts and the month list |
| `Raise Lever`, `Saudization Lever` | The what-if lists |
| `Insights`, `Settings`, `DataChecks` | The summary, the settings and the data checks |

The Excel path lives in one Power Query parameter, `DataFile` (default `C:\FinanceToolkit\HR_Payroll_System_EN_AR.xlsx`). The dashboard reads cells by position, so it works with the Excel file in English or Arabic.

## Notes

- Sample payroll for a fictional trading company with 32 employees in 2025, for illustration only.
- GOSI and Labour Law rates change: check them on the Settings sheet of the Excel file.

---

<div dir="rtl">

## شؤون العاملين والرواتب (Power BI)

> تكلفة ديسمبر 641 ألف لـ 32 موظف، ونسبة السعودة 40.6%، ومكافأة نهاية الخدمة المستحقة بالفعل 2.0 مليون.

كم كلّف الموظفون هذا الشهر، وما المستحق عليك، وكم تبعد السعودة عن الهدف؟ اللوحة تقرأ [نظام الرواتب في الإكسل](../../../excel/800-hr-payroll/801-hr-payroll/) الذي يحسب الرواتب بنفسه (الحضور والإضافي والإجازات المرضية والتأمينات والسلف والإجازات ونهاية الخدمة)، وتعرض عدد الموظفين والتكلفة بالشهر والإدارة والتأمينات والسعودة والإجازات ونهاية الخدمة. اختر الشهر أو نسبة زيادة الرواتب أو هدف السعودة من قائمة.

**لبياناتك:** نزّل `HR-Payroll.pbix` وملف `HR_Payroll_System_EN_AR.xlsx`، وضع ملف الإكسل في فولدر `C:\FinanceToolkit\`. شغّل رواتبك في الإكسل واحفظه، ثم افتح الـ pbix واضغط Refresh.

</div>
