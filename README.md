# Savewell-dashboard-project
Excel data analysis and interactive dashboard exploring 200 savings contributions across Nigerian states, channels, and savings plans for Save-well

## The problem: SaveWell wants to grow its overall savings and keep more users active across Southwest Nigeria. Right now, the team doesn't have a clear picture of which savings plans, states, and payment channels are bringing in the most money or where deposits are slowing down.

The Manager Wanted to Know:
1. **Which savings plans perform best?** 
2. **Which states are leading?** 
3. **How do people prefer to save?** 
4. **When do people save the most?** 
5. **How long do savers lock in their money?**

## The data

- Course dataset: Fictional training dataset provided for the **Cowrywise Osun State Ambassadors** data analysis program (`SaveWell_Data` sheet).
- Number of rows: 200 contribution records (excluding the header row).
- Columns used:  8 columns — `Contribution_ID`, `Date`, `State`, `Savings_Plan`, `Channel`, `Member_Type`, `Duration_Months`, and `Amount_NGN`.
- Time period: 6 months (April 4, 2026 – September 28, 2026).


## What I did
1. Checked the data and refreshed all PivotTables
2. Built four KPI cards: total amount contributed (₦13,545,500), average duration (5.15 months), total contributions (200), and average amount (₦67,727.50)
3. Made four charts: amount by state, amount by savings plan, monthly trend, and savings plan share
4. Added State and Member_Type slicers connected to the dashboard


## Dashboard

![Dashboard](<Savewell Dashboard.png>)

## Key findings
* **States:** Ogun brings in the most (₦3,852,000, 28.4% of total savings). Osun brings in the least (₦1,380,000, 10.2%).
* **Savings Plans:** Fixed Deposit brings in 65.3% of total funds (₦8,850,000). Flexi Save brings in only 8.5% (₦1,149,500), even though it has the most deposits (76).
* **Months:** August was the strongest month (₦3,275,000). May was the weakest (₦1,822,500).
* **Channels:** Mobile App leads with 47.7% of total savings (₦6,455,500 across 95 deposits), ahead of Bank Transfer (₦4,681,500) and USSD (₦2,408,500

## Recommendations

1. Because **Flexi Save** has the most deposits (76) but brings in only 8.5% of total funds while **Fixed Deposit** brings in 65.3% (₦8,850,000), I recommend adding a prompt on the **Mobile App** that reminds Flexi Save users to move growing balances into a 6-month Fixed Deposit, so that SaveWell can convert frequent small savers into higher-value deposits.
2. Because **Osun** (₦1,380,000) and **Lagos** (₦1,683,500) bring in the least savings and monthly deposits stayed flat between **May and July**, I recommend running local referral bonuses in Osun and Lagos along with mid-year savings challenges, so that total contributions grow more evenly across all states and months.

## Limits

- **What the data cannot tell us:** It only covers 200 fictional training records across 6 months (April–September 2026), so it cannot show full-year trends, end-of-year holiday spending, or how long customers stay with the app over time.
- **What is missing:** Each row tracks a single deposit (`SW0001`–`SW0200`) without unique customer IDs, age, or income levels, so we cannot see how many deposits the same person makes or why certain states brought in less money.


## Files

- [Excel workbook](<Week5_Assignment_SaveWell_Kuye Temiloluwa.xlsx>)
- [Dashboard PDF](<Savewell Dashboard.pdf>)
