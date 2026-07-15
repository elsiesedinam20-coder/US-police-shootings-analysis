# US-police-shootings-analysis
Excel-based analysis and interactive dashboard of U.S. fatal police shootings (2015–2020), built with pivot tables and charts to explore trends by race, age, weapon type, and threat level

## Overview

This project cleans, enriches, and visualizes ~4,900 records of fatal police shootings to surface patterns across demographics, weapon type, mental health status, and circumstances of the incident. The workbook combines raw data, a pivot-table summary, and a fully interactive dashboard.

## Dataset

- **Timeframe:** January 2015 – June 2020
- **Records:** 4,895
- **Fields:** id, name, date, manner of death, weapon (armed), age, gender, race, city, state, signs of mental illness, threat level, flee status, body camera usage, arms category

## Workbook Structure

| Sheet | Description |
|---|---|
| `shootings` | Raw dataset as sourced |
| `shootings (2)` | Cleaned and enriched dataset — adds derived fields such as Age Group and Unarmed flag |
| `Pivot Table` | Pivot summaries breaking down incidents by race, gender, and signs of mental illness |
| `DASHBOARD` | Interactive dashboard with 8 charts (line, bar, pie, and doughnut) summarizing key trends |

## Dashboard Findings & Conclusions

**1. It's mostly young people being killed — and that has ripple effects beyond the individual.** Young Adults and Adults together make up nearly 9 out of every 10 cases, while Seniors and Teens are rare. Losing people in their most economically active years — the ones who'd typically be working, raising families, and contributing to their local economy — isn't just a personal tragedy for those involved; it also represents a quiet, cumulative loss of productivity and income for the communities and families left behind.

**2. White individuals make up the largest share of cases (50.6%), followed by Black (26.5%) and Hispanic (18.4%) individuals.** Part of this likely reflects population size — White Americans are the largest racial group in the U.S. overall, so a larger raw number of cases is expected. But raw counts alone don't tell the full story: because this workbook doesn't include population data, we can't calculate each group's *rate* of being affected relative to their share of the population. This matters because it's widely reported elsewhere (using this same data) that when you do adjust for population, Black Americans are killed by police at a higher rate than their share of the population would predict. Without that adjustment here, the 50.6%/26.5% figures should be read as "who was affected most in raw numbers," not "who is most at risk."

**3. Being compliant didn't guarantee safety — and there's often no video to check what really happened.** Nearly two-thirds of individuals were "Not fleeing" when they were killed, meaning they weren't actively running or evading — yet were still killed. At the same time, body cameras were switched on in only about 1 in 10 incidents. Put together, this is a real accountability gap: in the vast majority of cases where someone died while not fleeing, there's no independent footage to confirm the officer's account of what happened. The absence of that evidence makes it hard to verify whether the official "threat" justification given for the shooting holds up.

**4. Mental illness shows up far more often than it should be ignored.** About 1 in 5 people involved had documented signs of mental illness. That's a large enough share to suggest these are not just "use-of-force" situations — they're often mental health crises that police are being sent to handle without the right training or backup.

**5. The numbers are slowly trending down, but not by much.** Yearly totals dipped from 965 in 2015 to 858 in 2019 — a small improvement, not a solved problem. (The steep-looking drop in 2020 is misleading — that year's data only runs through mid-June, so it's half a year being compared to full years.)

## Recommendations

Based on the patterns above, this analysis suggests the following areas worth further attention or action:

1. **Expand body camera deployment.** With footage available in under 12% of incidents, the vast majority of these encounters cannot be independently reviewed. Wider and more consistent body camera adoption would improve accountability and transparency in future incidents.
2. **Strengthen crisis-intervention training.** With over 1 in 5 individuals showing signs of mental illness, departments should invest in specialized de-escalation and mental health crisis response training, and consider co-responder models (pairing officers with mental health professionals).
3. **Normalize data for population and encounter volume before drawing demographic conclusions.** Raw counts by race/state are heavily influenced by population size and the number of police-public encounters in that area. Future iterations of this project should incorporate U.S. Census population data and, where available, total police-stop data to calculate genuine per-capita or per-encounter rates rather than relying on raw totals.
4. **Investigate state-level policy differences.** Since California, Texas, and Florida account for a disproportionate share of incidents even relative to population, a follow-up analysis comparing their specific use-of-force policies, training standards, and reporting practices against lower-incident states could surface actionable best practices.
5. **Audit the "attack" classification.** Because nearly two-thirds of cases are labeled "attack" as the threat level, and this label is self-reported by law enforcement without independent verification in this dataset, any policy conclusions drawn from it should be paired with case-level review rather than aggregate counts alone.
6. **Treat 2020 figures as partial, not conclusive.** Any trend analysis or reporting should clearly flag that the 2020 total reflects only a partial year, to avoid the misleading impression of a sudden drop in incidents.

*Note: These findings describe patterns in the dataset as recorded and classified by the original source (Washington Post). They are not causal claims, and reporting/classification gaps in the underlying data (e.g., unverified "unknown" armed status, self-reported threat level) should be kept in mind when interpreting them.*

## Tools Used

- Microsoft Excel — data cleaning, pivot tables, charts, dashboard design

## Notes

This project was completed as a group assignment for educational and analytical purposes. The data reflects publicly reported incidents and is subject to the source dataset's own limitations and reporting gaps.
