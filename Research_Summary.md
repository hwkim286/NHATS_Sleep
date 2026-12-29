Sleep Disturbance and Functional Disability in Aging - A Longitudinal Study Using
NHATS Data
================
Hyun Woo Kim, BS MSE

------------------------------------------------------------------------

## 1. Background

The aging population has become a major public health challenge in the U.S.
In 2020, adults aged 65 and older accounted for approximately 37 percent 
of all healthcare expenditures despite representing only 17% of the population [[1]](#ref-1). 
The number of adults aged 65 and older is projected to increase by 42 percent by
2050, at which point they will represent approximately 23% of the U.S. population [[2]](#ref-2).
As the population continues to age, preserving functional independence among
older adults will become an increasingly important public health priority. Declining
functional ability not only compromises an individual's quality of life and ability to live
independently but also increases reliance on caregivers, healthcare services, and long-term
care. Identifying potentially modifiable risk factors for functional decline is therefore 
essential to promoting healthy aging and mitigating the growing demand for healthcare resources.

Insomnia symptoms, including difficulty initiating or maintaining sleep and
non-restorative sleep, are common among older adults, with prevalence estimates 
ranging from 30 percent to 48 percent [[3]](#ref-3). Previous studies have identified 
associations between poor sleep quality and adverse physical and mental health outcomes,
including obesity, depressive symptoms, and cognitive decline [[4]](#ref-4). Associations
between sleep disturbances and functional limitations have also been reported in older adults.
A cross-sectional analysis of 6,050 participants from the National Health and Aging Trends
Study (NHTAS) found that older adults reporting insomnia symptoms had greater odds of experiencing
limitations in household activities and restrictions in participation in valued activities [[5]](#ref-5).
A cross-sectional study from Brazil found that older adults reporting sleep problems had 53 percent
greater odds of basic ADL disability and 42 percent greater odds of IADL disability [[6]](#ref-6) after
adjusting for potential confounders. 

The long-term association between insomnia symptoms and changes in functional disability was
previously studied as well. Of particular relevance to the present study is the analysis done by
Chen et al. which examined the relationship between insomnia symptoms, sleep medication use, and functional
disability using data from the first five rounds (2011-2015) of NHATS [[7]](#ref-7). The study included 6,722
community-dwelling older adults and employed multilevel growth models to account for individual differences in
disability trajectories while incorporating repeated measurements of insomnia symptoms, sleep medication use, and
functional disability. Insomnia symptom severity was defined as the average frequency of difficulty initiating 
and maintaining sleep. After adjusting for demographic, behavior, and health-related covariates, the authors found
that each one-unit increase in the frequency of insomnia symptoms and sleep medication use was associated with a 
0.20-point and 0.19-point higher disability score, respectively (both p < 0.001). Furthermore, the association
between insomnia symptoms and functional disability was stronger among individuals reporting more frequent use
of sleep medications [[7]](#ref-7).

This study seeks to build upon the findings of Chen et al. by examining the relationship between insomnia symptoms
and functional disability over 15 years, with the aim of determining whether the previously observed
associations persist over a longer follow-up period and characterizing how changes in insomnia symptoms relate to 
long-term trajectories of functional disability.

------------------------------------------------------------------------

## 2. Research Objectives

The primary objective of this study is examine whether greater frequency of insomnia symptoms is associated with
accelerated functional decline and whether changes in insomnia symptom frequency within an individual are associated
with changes in functional disability over time. The specific objectives are as follows:

------------------------------------------------------------------------

## 3. Methods

### 3.1 Data Source

This project uses the National Health and Aging Trends Study (NHATS), a nationally representative longitudinal study of 
Medicare beneficiaries aged 65 and older in the United States [[8]](#ref-8). Starting with Wave 1 in 2011, it has surveyed
annually. Additional participants were added at Wave 5, 12, and 13 to replace the participants that were lost to follow-up.
To maximize the statistical power of the study, all participants that met the eligibility criteria were included in the study
regardless of their point of entry into the cohort.

Between rounds 1 to 15, there were a total of 95,831 observations from 18,439 participants. Only participants residing in the 
community during the interview were included. 16,121 observations were excluded due to being in a residential care, nursing home, 
deceased, or not interviewed. A detailed breakdown of the reasons for removal is shown in supplementary table 1. Of the 79,127 
observations remaining, 583 observations were excluded due to missing one or more responses in the Gill Disability Scoring criteria. 
An additional 1,072 observations were removed due to missing baseline characteristics including education information, smoking 
history, and race / ethnicity. 

<figure>
<img src="FlowChart.001.png" alt="Figure 1." />
<figcaption aria-hidden="true">Participants Included</figcaption>
</figure>

Official dataset documentation:
<https://www.nhats.org/nhats/methods-documentation>

### 3.2 Measures

Description of the variables used in the study will follow.

### 3.3 Statistical Framework

Linear mixed-effects models were employed within a multilevel growth modeling framework to investigate longitudinal changes in
functional disability among older adults. This was to account for the longitudinal nature of the dataset, meaning the repeated 
observations from the same participant were likely to be correlated, which violates the assumption of independence in conventional
linear regression. Mixed-effects modeling accounts for this hierarchical data structure, in which repeated observations (Level 1) are
nested within individual participants (Level 2).

The inclusion of both fixed and random effects allows for the estimation of population-level trajectories of functional disability
while accounting for individual variability in these trajectories. Furthermore, it accommodates for participants contributing varying
numbers of observations at different time points.

First, the unconditional growth model was developed to characterize the underlying trajectory of functional disability over time before
examining its associations with insomnia symptoms and sleep medication use. Although functional disability is expected to increase as individuals
age, the rate at which disability worsens is unclear. Therefore, linear, quadratic, and natural cubic spline specifications of time were 
evaluated to determine the functional form that best characterizes the observed trajectory of functional disability.

The selected unconditional growth model was then evaluated through residual diagnostics to assess the appropriateness of the linear mixed-effects
modeling framework. Given the bounded and discrete nature of the functional disability score, alternative transformations of the outcome were also considered. Participant-clustered robust standard errors were also evaluated to assess the sensitivity of the statistical inference to 
potential misspecification of the residual covariance structure. The resulting unconditional growth model served as the foundation for the subsequent conditional growth models, in which insomnia symptom frequency, sleep medication use, and additional covariates were introduced to examine their associations with longitudinal changes in functional disability. 

------------------------------------------------------------------------

## 4. Results

### 4.1 Descriptive Statistics
<figure>
<img src="Table 1.1.png" alt="Table 1: Demographic Characteristics" />
<figcaption aria-hidden="true">Demographic Characteristics</figcaption>
</figure>

Table 1 shows sample characteristics at baseline. Baseline refers to each participant's first eligible observation during the study period. Continuous variable are presented as unweighted means and standard deviations (SD), and categorical variables as unweighted frequencies and percentages. The mean disability score was 10.39 (SD 4.62), showing relatively low baseline disability given the score range of 7-28, consistent with the restriction to community-dwelling older adults. The mean baseline sleep difficulty and sleep medication frequency scores were 2.49 (SD = 1.09) and 1.82 (SD = 1.41). Over half of the participants reported subjective pain in the past month (54.9%).

<figure>
<img src="baseline_gill_distribution.png" alt="Figure 2: Baseline Distribution of Functional Disability" />
<figcaption aria-hidden="true">Distribution of Functional Disability</figcaption>
</figure>

The distribution of functional disability scores at baseline was substantially right-skewed (Figure 2), with 26.9% of participants exhibiting the minimum functional disability score of 7 and 1.8% exhibiting a score of 9 or lower.

<figure>
<img src="individual_gill_trajectories.png" alt="Figure 3: Individual Functional Disability Trajectories" />
<figcaption aria-hidden="true">Individual Trajectories</figcaption>
</figure>

The individual trajectories of functional disability among 100 randomly selected participants (Figure 3) illustrate considerable heterogeneity in both baseline functional status and subsequent changes in disability. While some participants maintained relatively stable levels of functional disability throughout their observed follow-up, others experienced substantial deterioration over a relatively short period. Changes were not unidirectional, as some participants exhibited periods of deterioration followed b improvement. These observations provided motivation for allowing both initial levels of disability and rates of change to vary across individuals through the inclusion of participant-specific random effects.

<figure>
<img src="mean_gill_trajectory.png" alt="Figure 4: Mean Functional Disability Trajectory" />
<figcaption aria-hidden="true">Distribution of Functional Disability</figcaption>
</figure>

The observed mean functional disability score increased over the follow-up period (Figure 4). The increase did not appear to occur at a constant rate, suggesting that a model with only a linear term for time may not adequately capture the average trajectory of functional disability. Alternative functional forms of time were considered during the development of the unconditional growth model.

<figure>
<img src="mean_trajectory_by_follow_up.png" alt="Figure 5: Mean Functional Disability Trajectory by Follow Up Duration" />
<figcaption aria-hidden="true">Mean Functional Disability Trajectory by Follow Up Duration</figcaption>
</figure>

<figure>
<img src="Table 2.1.png" alt="Table 2: Baseline Characteristics Stratified by Number of Available Observations" />
<figcaption aria-hidden="true">Baseline Characteristics Stratified by Number of Available Observations</figcaption>
</figure>

When the mean trajectories were stratified by total follow-up duration (Figure 5), differences emerged in both baseline levels of functional disability and subsequent rates of change. Participants with shorter observed follow-up periods tended to show greater functional disability than those with longer follow-up periods. This observation was further supported by the comparison of baseline characteristics stratified by the number of available observations (Table 2). The mean baseline functional disability score decreased from 11.14 (SD = 5.22) among participants with 1-3 observations to 8.59 (SD = 2.56) among those with 13-15 observations.

Differences between these groups extended beyond functional disability. Participants with fewer observations tended to be older at baseline and exhibited a greater burden of adverse health characteristics. Particularly pronounced differences were observed in the prevalence of probably dementia (14.7% vs 1.0%) and frailty (25.8% vs 6.4%) between participants with 1-3 and 13-15 observations, respectively. Participants with fewer observations also reported somewhat more frequent sleep difficulties and sleep medication use at baseline.

Taken together, these findings suggest that participants with longer observation histories have a comparatively healthier subset of the population. Considering that many of the participants with 1-3 observations were enrolled in waves 12 and 13, the observed differences in baseline health and functional status likely underestimate the extent of the differences between participants who remained in the study and those who left.

### 4.2 Unconditional Growth Model

Following the exploratory analysis of functional disability trajectories, an unconditional growth model was developed to characterize the progression of functional disability as a function of time. Model development proceeded in three stages: determining the functional form of time, identifying an appropriate random-effects structure to account for between individual variability in disability trajectories, and evaluating model assumptions given the bounded and asymmetric distribution of functional disability scores. The resulting model served as the foundation for subsequent conditional growth models examining the longitudinal relationship between sleep characteristics and functional disability.

<figure>
<img src="Table3.png" alt="Table 3: Comparison of alternative functional forms of time in the unconditional growth model" />
</figure>

The comparison of alternative functional forms of time is presented in Table 3. Both the quadratic and natural cubic spline functions yielded substantially lower AIC and BIC values than the linear form. Although the natural cubic spline specification yielded the lowest AIC, the difference in AIC between the two models was small. The quadratic specification, however, yielded the lowest BIC, with a difference of 7.93. Given the comparable performance in terms of AIC, the stronger support from BIC, and the greater parsimony and interpretability of the quadratic specification, time was modeled as a quadratic function in subsequent analyses.

<figure>
<img src="Table4.1.png" alt="Table 4: Comparison of alternative alternative random-effects structure in the unconditional growth model" />
</figure>

Three alternative random-effects structures were compared to determine the extent to which individual trajectories of functional disability should be allowed to vary (Table 4). The inclusion of a random linear and quadratic slope showed the greatest improvement in both AIC and BIC. These findings were consistent with the considerable between individual heterogeneity in functional disability trajectories observed in figure 3. 

### 4.3 Model Diagnostics

Will follow.

### 4.4 Outputs

<figure>
<img src="Table5.1.png" alt="Table 5: Fixed-effect estimates across sequential growth models" />
</figure>

<figure>
<img src="Table6.1.png" alt="Table 6: Fixed-effect estimates across sequential growth models-decomposed predictors" />
</figure>

<figure>
<img src="Estimated_Growth_Curve.png" alt="Figure 6: Estimated trajectories of functional disability across sequential growth models with and without decomposition of sleep-related predictors" />
</figure>

The parameter estimates of the sequential conditional growth models are presented in Tables 5 and 6. The inclusion of sleep difficulties and sleep medication frequency resulted in modest changes in the linear and quadratic coefficients of time in both modeling approaches. Figure 6 illustrates how the estimated trajectory of functional disability changes with the progressive inclusion of predictors and covariates in each modeling approach. Despite the statistically significant associations of sleep difficulties and sleep medication frequency with functional disability, their inclusion resulted in modest changes in the linear and quadratic coefficients of time. The subsequent inclusion of sociodemographic characteristics produced different changes in the estimated trajectories, with a more pronounced attenuation toward the later years of follow-up in the non-decomposed model.

The most substantial change in the estimated trajectories was observed following the inclusion of health-related characteristics. The quadratic time coefficient was attenuated by more than 96% and was no longer statistically significant in either approach, while the linear time coefficient remained positive and statistically significant. As illustrated in Figure 6, the estimated change in functional disability attributable to the time terms over 15 years decreased from 8.18 points in the unconditional growth model to approximately 3.2 points in the fully adjusted models. Furthermore, the trajectories became nearly identical between the two modeling approaches following health-related adjustment and remained largely unchanged with the subsequent inclusion of interaction terms. These findings suggest that the acceleration in functional disability observed in the unconditional growth was likely attributable to changes in health status that accompany aging. When health-related characteristics were held constant, the estimated trajectory of functional disability was approximately linear.

The decomposition of insomnia symptoms and sleep medication frequency revealed consistently greater between-person associations than within-person associations. In Model 5, the between-person coefficients were more than double their corresponding within-person coefficients for insomnia symptoms and sleep medication frequency. The inclusion of sociodemographic characteristics attenuated the between-person coefficient of sleep difficulties by approximately 21%, while the within-person coefficient remained relatively unchanged. Although the subsequent inclusion of health-related characteristics substantially attenuated both components, their associations with functional disability remained statistically significant. These findings suggest that the relationship between sleep difficulties and functional disability extends beyond differences between individuals who on average experience different levels of sleep difficulties, as individuals also showed greater functional disability during periods when they experienced more frequent insomnia symptoms than usual.

The importance of distinguishing between-person and within-person variation was further highlighted by the interaction analysis. While no statistically significant interaction between sleep difficulties and sleep medication frequency was observed in the non-decomposed model ($$\beta$$ = 0.0083, p = 0.223), a positive and statistically significant interaction was observed between their within-person components in the decomposed model ($$\beta$$ = 0.0481, p = 0.0013). This suggests that the association between greater than usual sleep difficulties and functional disability may be stronger during periods of greater than usual sleep medication use. 

------------------------------------------------------------------------

## 6. References

1. <a id="ref-1"></a>Centers for Medicare & Medicaid Services. (2026, December 16).
[*NHE fact sheet*](https://www.cms.gov/data-research/statistics-trends-and-reports/national-health-expenditure-data/nhe-fact-sheet).
2. <a id="ref-2"></a> U.S. Census Bureau.
   [2023 National Population Projections Tables: Main Series](https://www.census.gov/data/tables/2023/demo/popproj/2023-summary-tables.html).
   Table 2: Projected Population by Age Group and Sex.
   Accessed December 27, 2026.
3. <a id="ref-3"></a> Patel D, Steinberg J, Patel P.
   [Insomnia in the elderly: a review](https://doi.org/10.5664/jcsm.7172).
   *J Clin Sleep Med.* 2018;14(6):1017–1024.
   doi:10.5664/jcsm.7172.
4. <a id="ref-4"></a> Stone KL, Xiao Q.
   [Impact of poor sleep on physical and mental health in older women](https://doi.org/10.1016/j.jsmc.2018.04.012).
   *Sleep Med Clin.* 2018;13(3):457–465.
5. <a id="ref-5"></a> Spira AP, Kaufmann CN, Kasper JD, Ohayon MM,
   Rebok GW, Skidmore E, et al.
   [Association between insomnia symptoms and functional status in U.S. older adults](https://doi.org/10.1093/geronb/gbu116).
   *J Gerontol B Psychol Sci Soc Sci.* 2014;69(Suppl 1):S35–S41.
6. <a id="ref-6"></a> Idalino SCC, Cândido LM, Wagner KJP,
   Moreira BS, Bastone AC, Danielewicz AL, et al.
   [Association between sleep problems and functional disability in community-dwelling older adults](https://doi.org/10.1186/s12877-024-04822-8).
   *BMC Geriatr.* 2024;24:253.
7. <a id="ref-7"></a> Chen TY, Lee S, Buxton OM.
   [Late-life disability may increase with more frequent insomnia symptoms and sleep medications use over time](https://doi.org/10.1093/sleep/zsaf098).
   *Sleep.* 2025;48(8):zsaf098.
8. <a id="ref-8"></a> National Health and Aging Trends Study (NHATS). Methods & Documentation. https://www.nhats.org/nhats/methods-documentation. Accessed December 27, 2026.

