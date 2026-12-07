# Remote Data Engineer Job Market: Exploratory Data Analysis (SQL)
 
## Overview
This project uses SQL to find which skills matter most for **remote Data Engineer** roles. It answers three questions:
 
1. Which skills are most in demand?
2. Which skills are associated with the highest pay?
3. Which skills best balance demand and pay?
 
## Key Takeaways
- **SQL and Python lead demand**, with about 29K remote postings each, well ahead of AWS (about 18K).
- **Specialised skills top the pay list.** Rust has the highest median salary ($210K) but appears in only 232 postings.
- **Terraform, Python, SQL, AWS and Airflow** have the highest combined demand and salary scores.
- A practical learning order is SQL and Python, then a cloud platform (AWS), then Airflow and Spark, then Terraform.
 
## Data Model
| Table | Role | Columns used |
|---|---|---|
| `job_postings_fact` | One row per job posting | `job_id`, `job_title_short`, `job_work_from_home`, `salary_year_avg` |
| `skills_job_dim` | Links jobs to skills | `job_id`, `skill_id` |
| `skills_dim` | Skill names | `skill_id`, `skills` |
| `company_dim` | Company details | Not used in these queries |
 
`job_postings_fact → skills_job_dim (job_id) → skills_dim (skill_id)`
 
## Tools and Techniques
- **SQL**, with DuckDB-style output
- Inner joins across fact, bridge and dimension tables
- Aggregation with `COUNT` and `MEDIAN`
- Filtering with `WHERE` and `HAVING`
- A log-scaled composite score using `LN`
 
## Project Files
| File | Purpose |
|---|---|
| [`01_top_demanded_skills.sql`](./01_top_demanded_skills.sql) | Top 10 skills by demand |
| [`02_highest_paying_skills.sql`](./02_highest_paying_skills.sql) | Top 25 skills by median salary |
| [`03_optimal_skills.sql`](./03_optimal_skills.sql) | Top 25 skills by combined score |
 
All queries filter on `job_title_short = 'Data Engineer'` and `job_work_from_home = True`.
 
## 1. Most In-Demand Skills
Counts postings per skill and returns the top 10.
 
| Rank | Skill | Postings |
|---:|---|---:|
| 1 | SQL | 29,221 |
| 2 | Python | 28,776 |
| 3 | AWS | 17,823 |
| 4 | Azure | 14,143 |
| 5 | Spark | 12,799 |
| 6 | Airflow | 9,996 |
| 7 | Snowflake | 8,639 |
| 8 | Databricks | 8,183 |
| 9 | Java | 7,267 |
| 10 | GCP | 6,446 |
 
**Insights**
- SQL and Python are the core skills.
- AWS has the highest demand among cloud platforms, followed by Azure and GCP.
- Spark, Airflow, Snowflake and Databricks show demand for processing, orchestration and warehousing skills.
 
## 2. Highest-Paying Skills
Median annual salary per skill, limited to skills with more than 100 postings. The top 10 of 25 are shown.
 
| Rank | Skill | Median salary (USD) | Postings |
|---:|---|---:|---:|
| 1 | Rust | 210,000 | 232 |
| 2 | Terraform | 184,000 | 3,248 |
| 2 | Golang | 184,000 | 912 |
| 4 | Spring | 175,500 | 364 |
| 5 | Neo4j | 170,000 | 277 |
| 6 | GDPR | 169,616 | 582 |
| 7 | Zoom | 168,438 | 127 |
| 8 | GraphQL | 167,500 | 445 |
| 9 | Mongo | 162,250 | 265 |
| 10 | FastAPI | 157,500 | 204 |
 
**Insights**
- Terraform stands out for pairing a high median with 3,248 postings.
- Kubernetes (4,202 postings) and Airflow (9,996) offer about $150K with broader demand.
 
**Note:** `Postings` here includes postings with no salary listed. `MEDIAN` ignores those missing values, so each median rests on fewer rows than the count shows.
 
## 3. Optimal Skills
Only postings with a listed salary are included, with more than 100 such postings per skill.
 
```
optimal_score = median_salary × LN(demand_count) / 1,000,000
```
 
The natural log stops very high-volume skills from dominating the score. The top 10 of 25 are shown.
 
| Rank | Skill | Median salary (USD) | Postings with salary | Score |
|---:|---|---:|---:|---:|
| 1 | Terraform | 184,000 | 193 | 0.97 |
| 2 | Python | 135,000 | 1,133 | 0.95 |
| 3 | SQL | 130,000 | 1,128 | 0.91 |
| 3 | AWS | 137,320 | 783 | 0.91 |
| 5 | Airflow | 150,000 | 386 | 0.89 |
| 6 | Spark | 140,000 | 503 | 0.87 |
| 7 | Snowflake | 135,500 | 438 | 0.82 |
| 7 | Kafka | 145,000 | 292 | 0.82 |
| 9 | Azure | 128,000 | 475 | 0.79 |
| 10 | Java | 135,000 | 303 | 0.77 |
 
**Insights**
- Terraform ranks first because its high salary outweighs its lower volume.
- Python, SQL and AWS combine strong volume with solid pay.
 
## Limitations
- Salary figures cover only postings that disclose an annual salary.
- A skill's median salary reflects the postings that mention it. It does not show that the skill causes higher pay.
- The score is a heuristic. A different weighting could change the ranking.
- Postings list several skills, so counts overlap across skills.
- The results are specific to remote Data Engineer roles in this dataset.
 
 
## Possible Next Steps
- Add `salary_year_avg IS NOT NULL` to query 2 for a salary-only count (this changes which skills pass the threshold).
- Compare remote with on-site roles.
- Track skill demand over time.
- Analyse skill combinations.
 