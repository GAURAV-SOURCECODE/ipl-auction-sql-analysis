# 🏏 IPL 2025 Auction — SQL Analysis

SQL analysis of the IPL 2025 player auction, exploring team spending patterns, 
player pricing tiers, and role-based value across all franchises.

## 📊 Dataset

A single table (`IPLPlayers`) capturing every retained and auctioned player across 
all 10 IPL teams for the 2025 season, with the following fields:

| Column | Description |
|---|---|
| Player | Player name |
| Price_in_cr | Purchase/retention price (₹ crore) |
| Type | Indian / Overseas, capped / uncapped |
| Acquisition | Retained, Auction, or RTM (Right to Match) |
| Role | Batter, Bowler, All-rounder, Wicketkeeper |
| Team | IPL franchise |

## 🛠️ Tools

- Microsoft SQL Server (T-SQL)

## ❓ Business Questions Answered

1. Total spending on players, by team
2. Top 3 highest-paid all-rounders across the league
3. Highest-priced player in each team
4. Top 2 highest-paid players per team (ranked)
5. Most and second-most expensive player per team, side by side
6. Each player's % contribution to their team's total spend
7. Player price classification (High / Medium / Low) and count per team
8. Average price comparison: Indian vs. Overseas players
9. Players earning above their team's average price
10. Most expensive player for each role (correlated subquery)

## 🧠 Techniques Demonstrated

- Common Table Expressions (CTEs)
- Window functions — `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`, `SUM() OVER (PARTITION BY ...)`
- Conditional aggregation — `CASE` + `MIN()` for pivoting ranked rows into columns
- Correlated subqueries
- `CAST` for precision formatting

## 📁 Files

- `01_create_and_load_data.sql` — table schema and full player dataset
- `02_data_exploration_queries.sql` — all 10 analysis queries

## 💡 Sample Insight

Sunrisers Hyderabad's Heinrich Klaasen is the most expensive retained player in 
the league at ₹23 Cr, while CSK's top spend is split between two players 
(Ruturaj Gaikwad and Ravindra Jadeja) at ₹18 Cr each.

---
*Part of my ongoing SQL practice — solving problems, naming the pattern, and 
documenting the logic for reuse. More projects in progress as I work toward 
the PL-300 certification.*
