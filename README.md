Student Performance Data Analysis
📊 Dataset Description

This dataset contains information about student performance in math, reading, and writing along with demographic and background attributes such as:

Gender

Race/ethnicity

Parental level of education

Lunch type

Test preparation course completion

The dataset has no missing values and is widely used for educational performance analysis.

🛠 Tools Used

Python

Matplotlib (for base visualizations)

Seaborn (for advanced, statistical visualizations)

📈 Matplotlib Visualizations & Insights
1. Math Score Distribution (Histogram)
![Math Histogram](output/matplotlib_vis/math_histogram.png)

Shape: Roughly normal distribution.

Peak Range: Most students scored between 60–70.

Spread: Scores range from 0 to 100, but very few at the extremes.
Insight: Most students perform moderately in math; only a small group excels or fails drastically.

2. Average Reading Score by Gender (Bar Plot)
![Reading by Gender](output/matplotlib_vis/reading_gender_bar.png)
Females score higher on average (~72) compared to males (~66).
Insight: Female students show stronger reading skills, which aligns with broader educational research.

3. Writing Scores by Lunch Type (Box Plot)
![Writing Lunch Boxplot](output/matplotlib_vis/writing_lunch_box.png)
Students with standard lunch have a higher median writing score.

Free/reduced lunch students show more low-performing outliers.
Insight: Socio-economic status impacts performance. Students with better resources (standard lunch) tend to perform better.

4. Math vs Reading Scores (Scatter Plot)
![Math vs Reading Scatter](output/matplotlib_vis/math_reading_scatter.png)


Positive correlation between math and reading scores.

Correlation is weaker than reading-writing.

Some students score high in reading but lower in math.
Insight: Reading ability supports math performance, but math also depends on separate analytical skills.

5. Students Completing Test Preparation Course (Pie Chart)
![Test Prep Pie](output/matplotlib_vis/testprep_pie.png)

64.2% did not complete the course.

35.8% completed it.
Insight: Majority don’t undergo test prep, but those who do are likely to benefit academically.

6. Distribution of Parental Level of Education (Pie Chart)
![Parental Education Pie](output/matplotlib_vis/parent_education_pie.png)

Highest groups: some college (22.6%) and associate’s degree (22.2%).

Only 5.9% of parents hold a master’s degree.
Insight: Dataset is dominated by mid-level parental education. Higher levels are less common, which could influence performance outcomes.

7. Reading vs Writing Scores (Line Plot)
![Reading vs Writing Line](output/matplotlib_vis/reading_writing_line.png)

Very strong positive correlation.

Students good in reading are also strong in writing.

Data points are closely aligned.
Insight: Reading and writing skills are highly interdependent — improvement in one directly supports the other.

📊 Seaborn Visualizations & Insights
1. Gender Distribution (Bar Chart)
![Gender Distribution](output/seaborn_vis/gender_distribution_bar.png)

Female students slightly outnumber male students.

Female count: just above 500; Male count: just below 500.
Insight: Gender distribution is fairly balanced, but females are a bit more, which is relevant for gender-based performance trends.

2. Gender vs Test Preparation Course Participation (Bar Chart)
![Gender vs TestPrep](output/seaborn_vis/gender_testprep_bar.png)
Majority of students (both genders) did not complete the test prep course.

Slightly more females completed it compared to males.
Insight: Overall uptake of test prep is low, but females show marginally higher participation.

3. Writing Score Distribution (KDE Plot)
![Writing KDE](output/seaborn_vis/writing_kde.png)

Writing scores are mostly between 60–80.

Few students scored below 40.
Insight: Most students perform reasonably well in writing; very few are low performers.

4. Math Scores by Lunch Type (Boxplot)
![Math Lunch Boxplot](output/seaborn_vis/math_lunch_boxplot.png)

Students with standard lunch have:

Higher median math scores

Tighter distribution

Students with free/reduced lunch show:

Lower median

More outliers at the lower end
Insight: Lunch type (a proxy for socio-economic status) strongly correlates with academic performance.

5. Math Scores by Parental Education (Boxplot)
![Math ParentEdu Boxplot](output/seaborn_vis/math_parentedu_box.png)

Students with parents holding higher education (master’s/associate’s) score higher in math.

Wider spread and lower scores are seen for students whose parents only studied up to high school.
Insight: Higher parental education positively influences math performance.

6. Reading Scores by Gender (Violin Plot)
![Reading Gender Violin](output/seaborn_vis/reading_gender_violin.png)


Female students have higher reading scores on average.

Male scores are more widely spread with lower concentration.
Insight: Female students outperform male students in reading consistently.

7. Writing Scores by Test Preparation (Violin Plot)
![Writing TestPrep Violin](output/seaborn_vis/writing_testprep_violin.png)

Students who completed test prep scored slightly higher in writing.

Distributions overlap but the median is higher for completers.
Insight: Test preparation improves writing scores, though the effect is moderate.

8. Pairwise Relationships Between Scores (Pairplot)
![Pairplot Scores](output/seaborn_vis/scores_pairplot.png)
Math, reading, and writing scores all show positive correlations.

Students performing well in one subject tend to perform well in others.
Insight: Academic ability is consistent across subjects; improving one subject may benefit overall performance.

9. Correlation Heatmap
![Correlation Heatmap](output/seaborn_vis/scores_heatmap.png)

Reading ↔ Writing: 0.95 (very strong)

Math ↔ Reading: 0.82

Math ↔ Writing: 0.80
Insight: Strong subject correlations. Reading and writing are almost inseparable, while math is strongly related but still requires separate skills.

10. Writing Scores vs Parental Education (Swarm Plot)
![Writing ParentEdu Swarm](output/seaborn_vis/writing_parentedu_swarm.png)
Clear upward trend: students with parents who have bachelor’s/master’s degrees score higher.

Lower education levels (high school, some high school) show more low-scoring students.
Insight: Parental education is a strong factor in writing performance. Higher education of parents provides better support/resources.

📂 Repository Structure
├── StudentsPerformance.csv   # Dataset  
├── analysis.ipynb            # Jupyter Notebook with code  
├── screenshots/              # Folder with visualization screenshots  
│   ├── matplotlib_histogram.png  
│   ├── matplotlib_boxplot.png  
│   ├── seaborn_violin.png  
│   ├── seaborn_heatmap.png  
│   └── ... (other plots)  
└── README.md                 # Project description and insights  

📝 Conclusion

This analysis highlights key factors affecting student performance:

Gender: Females generally perform better in reading and writing.

Socioeconomic status: Lunch type (standard vs free/reduced) impacts scores significantly.

Parental education: Higher parental education levels are linked to better performance.

Test preparation: Has a positive, though moderate, effect on scores.

Subject correlations: Students strong in one subject tend to be strong in others.

Overall, socio-economic background, parental education, and targeted preparation play crucial roles in academic success.