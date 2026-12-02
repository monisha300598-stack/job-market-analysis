# Job Market Analysis

## Project Overview
This project analyzes job market data to understand hiring trends, identify in-demand skills, explore salary patterns, and examine the qualifications and responsibilities expected by employers.

## Project Objectives
- Identify the most in-demand job roles and skills.
- Analyze job opportunities across different industries.
- Explore salary patterns across job titles.
- Understand the relationship between education qualifications and salary.
- Provide insights that can help job seekers prepare for current market requirements.

## Tools Used
- **Microsoft Excel** – Data cleaning and preparation
- **SQL** – Data querying and analysis
- **Power BI** – Data visualization and dashboard development

## Analysis Performed
- Job postings by industry and job title.
- Salary comparison across job titles.
- Salary patterns based on education qualifications.
- Analysis of in-demand skills and job requirements.
- Data cleaning and duplicate removal.

## Key Insights
Senior (sr) $122.3K (124 postings) vs unlabelled $94.2K (340); junior $71.0K (3 postings)	Strong; junior too small
Biotech & Pharma $114.0K, Information Technology $110.5K, Insurance $101.8K; Health Care lowest at $84.2K	Moderate
Public $110.1K, private $101.4K, nonprofit $76.0K, hospital $66.8K	Moderate; small groups at the low end
No clear pattern; largest (10000+, $110.5K) and smallest (1 - 50, $108.3K) pay most	Weak
Up to 3.0: $90.6K; above 3.0: $99.2K to $104.5K; correlation with salary 0.11	Weak
Younger companies (0 to 10 years) $109.7K; no steady trend; correlation 0.01	Weak
Salary difference when a skill is required: scikit-learn +$22.5K, Python +$20.0K, TensorFlow +$18.0K, Spark +$12.3K, AWS +$11.8K, Hadoop +$8.3K; Excel -$5.5K, Tableau -$8.0K	Association only; linked to role type

## Recommendations

                        
Benchmark salary offers by location and role: California about 20% above the $101.5K overall average; Illinois, Massachusetts and New Jersey also above average	Do now	Offer acceptance rate; offers within +/-10% of the benchmark for the role and state
Write job descriptions around the skills of the role: Python and SQL for data science; SQL, Spark and AWS for engineering; Excel, SQL and Tableau for analysis	Do now	Share of postings listing role-matched skills; applicant quality per posting
Plan a seniority premium of about $30K per step in pay bands	Do now	Pay bands defined for each title; retention of mid-level staff
Ask for a Ph.D only for research-heavy roles; most data science, engineering and analyst work is advertised without one	Test	Compare time-to-hire and performance for roles with and without the requirement
Recruit in lower-cost states or remotely (for example Texas, Pennsylvania, Washington) for roles that do not need a specific location	Test	Cost per hire and salary spend against California hires
For job seekers: build Python and SQL first, then cloud and Spark (engineering) or machine learning libraries (data science), and target biotech, insurance and software	Do now	Number of target skills held against those requested in target postings
Collect salary data over time, actual rather than estimated pay, and a cleaner title field	Need more data	Repeat the analysis quarterly; compare trends and estimate-to-actual gaps

## Conclusion
This project provides an overview of job market trends and highlights how data analysis can help job seekers understand employment opportunities and employer requirements.
