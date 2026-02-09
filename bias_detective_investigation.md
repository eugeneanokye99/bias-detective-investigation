# Bias Detective Investigation: HireScore AI System Analysis

**Organization:** TalentMatch AI (Ghana)  
**Role:** QA Engineer  
**System Under Review:** HireScore (AI-powered applicant ranking system)

## Introduction

Following six months of production use, TalentMatch AI received multiple client complaints suggesting that the HireScore system systematically favors certain candidate profiles. As a QA engineer, the objective of this investigation is to determine whether algorithmic bias exists, identify where in the machine learning pipeline it originates, and recommend practical mitigation strategies. The analysis is based strictly on the provided training data summary, recent scoring results, and documented model features.

## Executive Summary

The HireScore AI system exhibits high algorithmic bias, with consistent disadvantage to female candidates, graduates of non-elite institutions, and applicants from regions outside Greater Accra and Ashanti. These outcomes are primarily driven by historical bias in training data, sampling imbalance, and proxy features such as university attended, LinkedIn connections, location, and inferred age. Immediate mitigation is required. Priority actions include removing high-risk proxy features, rebalancing training data, and introducing human oversight for ranking decisions to reduce discriminatory impact and compliance risk.

## Detailed Findings

### Task 1: Bias Type Identification

#### Historical Bias

| Aspect | Finding |
|--------|---------|
| **Present?** | Yes |
| **Evidence** | 72% of historical hires are male; 60% from Greater Accra; 95% from three elite universities |
| **Impacted Groups** | Women; candidates from regional institutions; non-urban applicants |

Historical hiring patterns reflect societal and organizational inequalities, which the model learns and reproduces.

#### Sampling Bias

| Aspect | Finding |
|--------|---------|
| **Present?** | Yes |
| **Evidence** | Only 5% of hires from "other institutions"; underrepresentation of Northern and rural regions |
| **Impacted Groups** | Regional universities; non-Accra job seekers |

The training data does not represent the true diversity of Ghana's graduate and job-seeking population.

#### Measurement Bias

| Aspect | Finding |
|--------|---------|
| **Present?** | Yes |
| **Evidence** | LinkedIn connections and references heavily influence scores |
| **Issue** | These metrics depend on socioeconomic access rather than skill |
| **Impacted Groups** | Women; early-career and rural candidates |

#### Proxy Bias

| Aspect | Finding |
|--------|---------|
| **Present?** | Yes |
| **Proxy Features** | University attended; LinkedIn connections; location; age |
| **Protected Attributes Inferred** | Gender, region, socioeconomic background |
| **Impacted Groups** | Women; candidates from regional institutions; non-urban applicants |

These features act as indirect stand-ins for protected characteristics.

### Task 2: Bias Pipeline Analysis

![Bias Pipeline Analysis Flow Chart](flowchart.png "HireScore AI Bias Pipeline")


**Alternative Text-Based Pipeline:**

```
Historical Hiring Decisions
           ↓
    [⚠️ Male-dominated, urban, elite university bias]
           ↓
Training Data Collection
           ↓
    [⚠️ Proxy features: university, location, LinkedIn]
           ↓
Feature Selection
           ↓
    [⚠️ Accuracy-only optimization, no fairness constraints]
           ↓
Model Training
           ↓
    [⚠️ Fully automated rankings without human review]
           ↓
Deployment & Scoring
           ↓
Biased Outcomes
```

### Task 3: Mitigation Strategies

#### Immediate Actions (This Week)

The most urgent risk stems from features that directly encode or strongly proxy protected characteristics. The use of university attended, LinkedIn connection count, and location of previous employment should be suspended immediately. These features disproportionately advantage candidates from elite institutions, urban centers, and well-networked backgrounds, reinforcing existing socio-economic and regional inequalities evident in the training data. Temporarily removing them reduces bias exposure while longer-term fixes are developed.

Scoring thresholds should also be reviewed and adjusted. Given the observed demographic score gaps, HireScore should no longer be used as a hard automated filter. Instead, the top-ranked candidates should be expanded (for example, top 20–30%) and flagged for human review, ensuring qualified candidates from underrepresented groups are not automatically excluded due to biased score distributions.

Weekly output monitoring must be introduced to detect ongoing disparities. Key metrics should include average and median scores disaggregated by gender and region, selection rates for top-ranked candidates by demographic group, and score variance across institutions. Sudden divergence between groups should trigger an internal review before results are released to clients.

#### Short-Term Actions (1–3 Months)

In the short term, TalentMatch must address the imbalance in its training data. New data should be collected to better represent female candidates, non-elite universities, and underrepresented regions, particularly Northern Ghana and other non-urban areas. This may require sourcing data from a broader set of employers and industries beyond technology-heavy roles.

Model retraining should shift away from learning raw correlations and toward controlled learning objectives. Sensitive features such as age and location should either be removed or explicitly constrained during training. Reweighting or stratified sampling techniques should be applied to reduce dominance by historically overrepresented groups. Model evaluation must include fairness checks alongside accuracy metrics, rather than treating fairness as a post-hoc concern.

Human oversight should be embedded at decision points with the highest impact. Recruiters should review candidates near the cutoff threshold, especially when automated rankings significantly diverge across demographic groups. This review process should be documented and auditable to ensure consistency and accountability.

#### Long-Term Actions (6–12 Months)

Over the long term, TalentMatch should formally adopt Equal Opportunity as its primary fairness definition. This approach ensures that qualified candidates have equal chances of being recommended, regardless of gender or regional background, while still allowing the model to differentiate based on job-relevant qualifications. Demographic parity alone may be inappropriate, as it risks ignoring genuine skill differences, while equalized odds may be too restrictive for hiring contexts.

Client usage of HireScore must also evolve. The system should be positioned as a decision-support tool, not an automated hiring authority. Clients should be required to combine HireScore outputs with structured interviews and skills-based assessments, reducing overreliance on algorithmic rankings.

Finally, transparency obligations should be strengthened. Applicants should be informed that an AI system is used in screening, what categories of data influence scoring, and how they can request a review or correction. Clients should receive fairness impact summaries and guidance on responsible interpretation of scores. This transparency builds trust while aligning the product with emerging AI governance expectations.

## Conclusion

The investigation confirms that HireScore exhibits significant algorithmic bias, primarily driven by historically skewed training data and the use of proxy features that correlate with protected characteristics. While the system may appear technically accurate, its outcomes systematically disadvantage women, candidates from non-elite universities, and applicants from less economically advantaged regions.

Mitigating these risks requires more than model tuning, it demands organizational changes in data sourcing, feature governance, transparency, and human oversight. By implementing the recommended short and long-term controls, TalentMatch AI can reduce legal exposure, improve fairness, and position HireScore as a responsible decision-support system rather than an unchecked automated gatekeeper.