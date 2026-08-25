# Cancer Gene Expression Analysis with SQL

## 📌 Project Overview
This project connects **Biochemistry** with **Data Science**. I wrote advanced SQL queries to analyze microRNA (`miRNA`) data across different biological tissue samples. The code studies data from cancer cells and normal cells to help identify tumor markers, calculate expression differences, and rank genes by their overall activity.

---

## 💻 The SQL Queries I Wrote

### 1. Comparing Cancer vs. Normal Tissue Base Activity
This query finds the overall average expression value for both cancer tissue samples and normal controls to see if their general patterns differ:
```sql
SELECT sample_type, ROUND(AVG(expression_value), 2) AS AverageExpression 
FROM mirna_expression
GROUP BY sample_type;
```

### 2. Identifying Top Overexpressed Cancer Markers
This query uses conditional calculations to find which specific genes show the highest increase in expression inside tumor cells compared to normal tissue:
```sql
SELECT mature_miRNA,
       AVG(CASE WHEN sample_type = 'Cancer' THEN expression_value END) AS AvgCancer,
       AVG(CASE WHEN sample_type = 'Normal' THEN expression_value END) AS AvgNormal,
       ROUND(AVG(CASE WHEN sample_type = 'Cancer' THEN expression_value END) - 
             AVG(CASE WHEN sample_type = 'Normal' THEN expression_value END), 2) AS Difference
FROM mirna_expression
GROUP BY mature_miRNA
HAVING Difference > 0
ORDER BY Difference DESC
LIMIT 10;
```

### 3. Ranking Genes by Overall Expression
This query uses an advanced database ranking function (`DENSE_RANK`) to sort and rank every gene across all collected samples:
```sql
SELECT mature_miRNA,
       ROUND(AVG(expression_value), 2) AS AvgExpValue,
       DENSE_RANK() OVER(ORDER BY AVG(expression_value) DESC) AS ExpRank
FROM mirna_expression
GROUP BY mature_miRNA
ORDER BY ExpRank DESC
LIMIT 20;
```

---

## 📂 Files in This Project
* `cancer_mirna_expression.sql`: The text file containing my raw SQL scripts.
* `README.md`: This project summary page.
