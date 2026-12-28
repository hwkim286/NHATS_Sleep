Sleep Disturbance and Functional Disability in Aging - A Longitudinal Study Using
NHATS Data
================
Hyun Woo Kim, BS MSE

------------------------------------------------------------------------

## 1. Motivation

I graduated with a BS in Applied Mathematics and Statistics in 2024, and MSE
in 2025. Upon graduation, I decided to join a primary care practice with the aim of gaining a 
better understanding of medicine. Workingin primary care has allowed me to interact with many 
of our patients on a regular basis, particularly those with complex medical needs and their
caregivers.

One concern that repeatedly came up in my conversations with patients was difficulty sleeping. 
Although these observations were anecdotal and limited to the population I worked with, they 
sparked my curiosity and motivated me to investigate the topic independently outside of work.
Through this project, I hope to draw on my quantitative background to explore a potentially 
clinically relevant question: whether sleep disturbances are associated with worsening functional
disability as older adults age.

This project was undertaken independently, without formal research supervision, and has not undergone
peer review. I view it as both an opportunity to investigate a question that arose from my experiences 
in primary care and a learning experience in applying statistical methods to clinical research. I
welcome constructive feedback from clinicians, statisticians, and researchers on the study design,
methodology, and interpretation of my findings.

------------------------------------------------------------------------

## 2. Background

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

## 3. Research Objectives

The primary objective of this study is examine whether greater frequency of insomnia symptoms is associated with
accelerated functional decline and whether changes in insomnia symptom frequency within an individual are associated
with changes in functional disability over time. The specific objectives are as follows:

------------------------------------------------------------------------

## 4. Methods

### Data Source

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
<img src="FlowChart.png" alt="Participants Included" />
<figcaption aria-hidden="true">Participants Included</figcaption>
</figure>

Official dataset documentation:
<https://www.nhats.org/nhats/methods-documentation>

------------------------------------------------------------------------

## 6. Research Interest & Direction

My interest in this question comes from a broader interest in how
everyday health experiences influence older adults’ ability to maintain
independence.

### Study Design

- **Design**: Longitudinal observational study\
- **Study Population**: Self Respondents In Selected NHATS study rounds\
- **Exposure of Interest**: Sleep difficulties\
- **Primary Outcome**: Change in functional independence\
- **Analytical Framework**: Longitudinal analysis of repeated
  observations

### Conceptual Framework

The proposed conceptual framework examines the relationship between
sleep difficulties and subsequent functional outcomes.

This framework is intended to guide variable selection and hypothesis
development. The analytical role of sleep medication use and other
health characteristics will be evaluated through literature review and
study design considerations rather than assumed in advance.

### Schematic Diagram

<figure>
<img src="FlowChart.png" alt="Participants Included" />
<figcaption aria-hidden="true">Participants Included</figcaption>
</figure>

------------------------------------------------------------------------

## 7. Preliminary Results

<figure>
<img src="Baseline_Characteristic.png" alt="Table 1: Demographic Characteristics" />
<figcaption aria-hidden="true">Demographic Characteristics</figcaption>
</figure>

<figure>
<img src="Cross_Sectional.png" alt="Figure 1: Cross Sectional Analysis at Baseline" />
<figcaption aria-hidden="true">Cross Sectional Analysis at Baseline</figcaption>
</figure>

<figure>
<img src="Regression_Model.png" alt="Table 2: Two-Way Fixed Effects Linear Regression" />
<figcaption aria-hidden="true">Two-Way Fixed Effects Linear Regression</figcaption>
</figure>

<figure>
<img src="Interaction.png" alt="Table 3: Sleep Medication Frequency as a Mediating Variable" />
<figcaption aria-hidden="true">Sleep Medication Frequency as a Mediating Variable</figcaption>
</figure>

<figure>
<img src="Sleep_Med.png" alt="Table 4: Association Between Sleep Medication Frequency and Disability Over Time" />
<figcaption aria-hidden="true">Association Between Sleep Medication Frequency and Disability Over Time</figcaption>
</figure>

------------------------------------------------------------------------

## 8. References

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

