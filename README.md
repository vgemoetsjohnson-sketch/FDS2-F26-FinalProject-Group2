# fds2-F26-finalproject-group2
# Pregnancy Burdens, Stressors and Impacts
# Names: Victoria Gemoets-Johnson, Elijah Gilbert, Anna Havner

*Note*: Team 2
- Anna (GitHub: @annahavner-byte) owns proposal.ipynb

- Victoria (GitHub: @vgemoetsjohnson-sketch) . owns 00_load_data.ipynb

- Elijah (GitHub: @elgilbert-star)

# Summary

This project investigates how socioeconomic circumstances, pregnancy-related health burdens, and postpartum health outcomes relate to maternal health. We use two publicly available datasets: the Perceived Vulnerability to Disease (PVD) pregnancy dataset and the Hypertension and Postpartum (HRSN) dataset. Our group explores three related research questions involving pregnancy-related physiological and psychological burdens, life circumstances associated with maternal stress, and the relationship between age, socioeconomic status (SES), and health. We use data cleaning, composite variable construction, exploratory visualizations, regression analysis, and predictive modeling to investigate these relationships. In particular, we examine whether age changes the relationship between SES and health and whether maternal health patterns differ across the two datasets.

# Research Questions

Anna: Does a mother’s pre-existing physiological or psychological burden have a greater effect on pregnancy-related complications and newborn health?

Elijah: Which life circumstances best predict pregnant women's stress: economic status, relationship stability, or whether the pregnancy was planned?

Victoria: How does age impact the relationship between socioeconomic status and the health of an individual across both datasets?

# Data Sources

We use two publicly available datasets obtained through the Open Science Framework (OSF).

*Perceived Vulnerability to Disease: https://osf.io/7fjd6/files/5c84q*

This data is examining pregnancy-related health conditions, socioeconomic indicators, stress, and disease-related measures. You can download the dataset from the OSF link, click on the download button at the very top right corner of the page. From there click the upload button in jupyter lab and add it to the data folder (all data sets have been uploaded by us to the folder)

*Hypertension and Postpartum: https://osf.io/hq7vg/files/bcgwt*

This data is examining postpartum hypertension, healthcare access, social needs, and related health measures. Like in the data set above you can download the dataset from the OSF link, click on the download button at the very top right corner of the page. From there click the upload button in jupyter lab and add it to the data folder (all data sets have been uploaded by us to the folder)



# How to Run the Notebooks - Steps

Clone or download this repository from GitHub.

Download both datasets from the OSF links above.

Create a folder named data in the repository's root directory.

Place pvdstudy.xlsx and hrsnstudy.csv inside the data folder.

Open in Jupyter Lab

Run the notebooks in their intended order, starting with the README file then the project proposal followed by the individual research-question analyses.

In each notebook, select Kernel → Restart Kernel and Run All Cells to reproduce the analysis and figures.



# References

Open Science Framework. (n.d.). Perceived Vulnerability to Disease dataset. https://osf.io/7fjd6/files/5c84q

Open Science Framework. (n.d.). Hypertension and Postpartum dataset. https://osf.io/hq7vg/files/bcgwt

# Contribution Statement

Anna Havner: Developed the first research question concerning physiological and psychological pregnancy burdens and newborn health and did associated analysis. She also prepared the slides for the presentation by creating a template, and edited README for final submission.

Elijah Gilbert: Developed the second research question concerning life circumstances and maternal stress and did the associated analysis.

Victoria Gemoets-Johnson: Developed the third research question concerning age, socioeconomic status, and maternal health and the associated analysis. Also prepared the README for final submission and cleaned up presentation before final submission.

All group members: Contributed to the overall project development, interpretation, and final presentation. The GitHub commit history documents our individual contributions.

# AI Use
As permitted by the class, AI tools were used as supplementary assistance during the development of this project. It helped in instances such as exploring alternative visualization techniques amongst other necessities. Any place where AI was used is marked by a comment. AI was not treated as a source of research data or as a replacement for statistical reasoning, and we did all the code ourselves with the exception of marked items.


***

# Project proposal

# Data Summary

We are working with two data sets, one that focuses on hypertension and postpartum and one that centers on disease aversion and pregnancy. We found these public data sets on the provided OSF website. The "Disease Aversion and Pregnancy" data set (PVD), was collected by Agnieszka Sorokowska from the Institute of Psychology, University of Wroclaw, Poland. The "Hypertension and Postpartum" data set (HRSN), was collected by Mara Eve Murray Horwitz from the Boston Medical Center and Boston University Chobanian & Avedisian School of Medicine.

# Question 1
Anna - Does a mother’s pre-existing physiological or psychological burden have a greater effect on pregnancy-related complications and newborn health?¶

Plan: Examine the Perceived Vulnerability to Disease dataset to explore how extra physiological and psychological stress adverse effects in pregnancy-related complications. I plan to use the columns noting prenatal physiological health in the individuals (Asthma, Allergies, Epilepsy, Heart condition, Diabetes, Thyroid problems, Hypertension, Coronary heart disease, Anaemia, Endometriosis, Other diseases, Hormonal problems) to make a physiological health burden index. I plan to use the columns noting prenatal psychological health (Perceived Stress Scale, Germ Aversion Sum, Infectability sum) to make a psychological health burden index. I will look into individual effects in newborn health (APGAR score, birth weight) and pregnancy-related complications (Pregnancy diabetes 1y, Thyroid gland problems 1y, Hypertension 1y, Other diseases.1, Nausea) compare differences across individuals with better or worse prenatal health.

Expected Outcomes: I expect to see that individuals with worse prenatal health, both physiological and psychological, have compounded adverse health effects during pregnancy on newborn health outcomes. If my hunch is incorrect, I expect to see no difference between those with worth pre-pregnancy physiological or psychological burdens, and instead newborn health outcomes would all be similarly affected by complications during pregnancy.

# Question 2
Elijah - Which life circumstances best predict pregnant women's stress: economic status, relationship stability, or whether the pregnancy was planned?

Exploratory Findings (First-Look Boxplots)
Unplanned pregnancies exhibit noticeably higher median stress scores compared to planned pregnancies.
Lower income tiers show elevated median stress scores relative to middle and high income groups.
Unmarried participants display slightly higher median stress scores than married participants.
3. Analysis Plan & Next Steps
Multiple Regression Analysis: To determine which life circumstance is the primary independent driver of stress, we will fit a multiple linear regression combining financial status, pregnancy planning, and relationship status. This will isolate the effect of each factor while controlling for the others.
Step Beyond FDS I: We plan to implement a train/test split (held-out data evaluation) to assess how accurately a model trained on these baseline life circumstances can predict high vs. low maternal stress levels on unseen data.
4. Expected Outcomes
If Hunch is Supported: Financial status / lower income will demonstrate the largest standardized effect (
) on stress scores when holding pregnancy planning and marital status constant.
If Hunch is Wrong: Pregnancy planning status or marital status will retain a larger significant association with stress scores than income once all variables are evaluated together in the multiple regression model.


# Question 3
Victoria - How does age impact the relationship between socioeconomic status and the health of an individual?

My plan: my overall plan is to examine how age shapes the relationship between socioeconomic status and health, using both of the two datasets from above. The plan is to clean the data by keeping the columns that matter to do those calculations and observations along with dropping rows only where needed, then to combine education, income and self-rated SES into a single index for pvd and use social needs and insurance as the SES measures for hrsn. For now, heat maps will give an overview of how age, SES and health outcomes relate. Then I will use scatter plots and bar charts split by age group to show whether the SES-health link looks different for younger and older participants which I will make a score for age group to do this as well.

Expected outcomes: I expect lower SES to be associated with worse health and more health-care strain in both datasets, and I hypothesize that the association will differ by age, mainly the older you are the worse SES status will impat your age. Because the samples are kinda small I expect some results to be suggestive rather than very clear of this prediction.



# Summary of Findings

Across all three research questions, we did not find meaningful information that allows for making generalizations towards the larger population. Different life circumstances and lived experiences make it difficult to accurately compare how certain factors can affect pregnancy outcomes. Because of this, many of our factors tested did not yield solid correlations across participants. At the end of the day, every indiidual lives a very complicated life, and when it comes to pregnancy, each individual across many stressors, circumstances, and ages can process it all differently. Therefore, solid correlations are difficult to find without using large enough sample sizes and properly controlling for outside variables.

# Limitations

There were many limitations with this data analysis. The primary problem was lack of datapoints and lack of representation/diversity of individuals included in the study. The Perceived Vulnerability to Disease dataset only had 200 participants to start with, cleaning only left about half of that, and many variables analyzed had very few datapoints tied to them. Similarly in the Hypertension and Postpartum dataset, there were only about 80 participants. The PVD dataset was from a small population of Polish women, and the Hypertension dataset was from a small population of Boston women. These small amounts of people from such specific regions make conclusions harder to draw. For all questions utilizing both datasets, there are concerns on how sampling methods differed across studies and participants. Additionally, many variables being investigated across all questions are highly related with one another, making further analysis difficult without controlling properly or taking other nuances into account.
