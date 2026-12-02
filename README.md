# What Drives Employee Satisfaction?

**An analysis of 3,711 employee surveys (2021–2023), told as an interactive Tableau story and checked independently in Python.**

🔗 **[View the interactive Tableau story](https://public.tableau.com/app/profile/winifred.thompson/viz/DATA625Unit7-EmployeeSatisfactionAnalysis-WinifredThompson/EmployeeSatisfactionStory)**

---

## ❓ Business question

Leadership wanted to know where employee satisfaction is lowest, what is really driving it, and which levers (remote work, bonuses, commute support) are worth investing in.

## 🗂️ Data

- **1,000 employees** and **3,711 satisfaction surveys** collected from **2021 to 2023**
- Fields included department, work arrangement (on-site / hybrid / remote), commute, bonus %, and satisfaction scores
- *The dataset was provided for coursework and is not redistributed here.*

## 🔬 Method

1. **Explored and visualised** the data in Tableau and built a story for a non-technical audience.
2. **Validated every headline number independently in Python**, so the dashboard figures were not trusted on their own.
3. **Tested the key claims with regression**, controlling for department and using employee-clustered standard errors (because the same employee answered several surveys).

## 📊 Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Two departments drive most of the dissatisfaction.** | Finance (35.8) and Manufacturing (45.5) sit well below the company average (57.5). Together they are 52% of staff but account for 87% of low-satisfaction surveys. |
| 2 | **Commute is the top complaint, but it isn't what lowers satisfaction.** | Employees with long commutes score no lower (54.5 vs 52.8 for shorter commutes). |
| 3 | **Satisfaction is improving over time, with a winter dip.** | About +7 points per year (R² = 0.54, p = 0.007), with a recurring dip from Q4 to Q1. |
| 4 | **The remote/hybrid advantage is an illusion.** | It disappears once department is controlled for: the departments with remote/hybrid staff were already the happier ones. |
| 5 | **Bigger bonuses raise satisfaction with the bonus, not overall satisfaction.** | Bonus % strongly predicts bonus satisfaction (log fit R² = 0.97) but not overall satisfaction (R² ≈ 0, p ≈ 0.55). |

## ✅ Recommendations

- **Focus on Finance and Manufacturing first.** That is where the biggest gains are.
- **Don't expect remote work, commute benefits, or larger bonuses alone to lift overall satisfaction.** The data doesn't support them as levers.
- **Plan for the winter dip** with engagement efforts timed for Q4–Q1.

## 🛠️ Tools

Tableau Public · Python · Regression analysis

---

*Completed as part of the MS Data Analytics program at the University of Maryland Global Campus (UMGC).*
