# Cardiovascular Disease Risk Factors Analysis - Statistical Project (SM-Project-1)

## Project Overview
This repository contains a comprehensive statistical analysis project aimed at identifying and evaluating the factors influencing cardiovascular diseases [cite: 3]. The project utilizes descriptive and inferential statistical methods applied via IBM SPSS Statistics [cite: 3].

**Course:** Statistical Methods [cite: 3]
**Institution:** University of Tehran [cite: 3]
**Professor:** Dr. Kavehei [cite: 3]
**Date:** 1404/11/9 (Iranian Calendar) [cite: 3]
**Team:** 
- Bardia Barghi (Student ID: 610303118) [cite: 3]
- Sima Shavakandi (Student ID: 610303161) [cite: 3]

## Dataset Description
The dataset comprises health status information, demographic characteristics, and behavioral/biological factors extracted from an Excel file [cite: 3]. It originates from the 2022 CDC (Centers for Disease Control & Prevention) Behavioral Risk Factor Surveillance System (BRFSS) annual survey of 30,000 American adults [cite: 3].
*   **Source:** [Personal Key Indicators of Heart Disease (Kaggle)](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease) [cite: 3]

### Sample Size
Using the Morgan-Krejcie table for a very large population, a representative random sample of **379 individuals** was selected (95% confidence level, 5% margin of error) for inferential statistical analysis [cite: 3].

### Variables
*   **Dependent Variable:** Heart Disease Status (Binary: 1 = Yes, 0 = No) [cite: 3].
*   **Independent Variables:** Age (Quantitative), Gender (Qualitative), Blood Pressure (Quantitative), Cholesterol Level (Quantitative), BMI (Quantitative), Smoking Status (Qualitative), Physical Activity Level (Ordinal/Quantitative), Family History of Heart Disease (Qualitative), Mental Health, Physical Health, Sleep Time, Alcohol Drinking, Diabetic Status, Skin Cancer, Asthma, Kidney Disease, Difficulty Walking [cite: 3].

## Statistical Methods & Analysis
The data was analyzed using IBM SPSS Statistics, employing various techniques to understand the data and test hypotheses [cite: 3].

### 1. Descriptive Statistics
Key descriptive indicators (Mean, Standard Deviation, Min, Max) were calculated for quantitative variables:
*   **BMI:** Mean = 28.06 (indicates average BMI is above standard range) [cite: 3].
*   **Physical Health:** Mean = 3.65 bad days/month [cite: 3].
*   **Mental Health:** Mean = 3.98 bad days/month [cite: 3].
*   **Sleep Time:** Mean = 7.14 hours [cite: 3].

### 2. Normality Testing
Normality was assessed using Kolmogorov-Smirnov, Shapiro-Wilk tests, Histograms, and Q-Q Plots [cite: 3].
*   **Finding:** The BMI variable is not normally distributed and exhibits positive skewness [cite: 3]. However, based on the Central Limit Theorem and sample size, parametric tests were deemed acceptable [cite: 3].

### 3. Correlation Analysis (Pearson)
*   **Age and Heart Disease:** Positive and statistically significant correlation (r ≈ 0.136, p ≈ 0.008). Risk increases with age [cite: 3].
*   **BMI and Heart Disease:** No significant positive correlation found in this specific sample (r ≈ 0.093, p ≈ 0.072) [cite: 3].
*   **Physical Health and Heart Disease:** Highly significant positive correlation (r ≈ 0.192, p < 0.001) [cite: 3]. Maintaining physical fitness is crucial for prevention [cite: 3].

### 4. Regression Analysis
#### Simple Linear Regression
*   **Sleep Time vs. Heart Disease:** P(Heart Disease) = 0.176 - 0.013(Sleep_Time). Each additional hour of sleep reduces the risk by approximately 0.13% [cite: 3].

#### Multiple Regression
Evaluated the impact of Mental Health, Physical Health, Alcohol Drinking, Smoking, and Diabetes [cite: 3].
*   **Significant Predictors:**
    *   **Physical Health:** Each day of poor physical health increases heart disease risk by ~0.4% (p = 0.020) [cite: 3].
    *   **Diabetes:** Strongest predictor; having diabetes increases the risk by approximately 16.2% (p < 0.001) [cite: 3].
*   **Non-Significant Predictors:** Mental Health (p = 0.617), Alcohol Drinking (p = 0.334), Smoking (p = 0.974) [cite: 3].

#### Logistic Regression
Evaluated BMI, Age, Skin Cancer, and Difficulty Walking on the probability of Heart Disease [cite: 3].
*   **Significant Predictors:**
    *   **BMI:** Each unit increase raises risk by ~4.8% (Exp(B)=1.048, p=0.038) [cite: 3].
    *   **Age:** Each year of age increases risk by ~3.5% (Exp(B)=1.035, p=0.036) [cite: 3].
*   **Non-Significant Predictors:** Skin Cancer (p=0.873), Difficulty Walking (p=0.072) [cite: 3].

### 5. Independent T-Test
*   **Gender:** No significant difference in heart disease prevalence between males and females in this sample [cite: 3].
*   **Smoking:** No significant impact of smoking on heart disease observed in this specific sample analysis [cite: 3].

### 6. ANOVA (Analysis of Variance)
One-way ANOVA was utilized to compare heart disease indicators across different groups (e.g., Physical Activity levels) [cite: 3].
*   **Finding:** Physical activity is specifically linked to heart health (Sig. = 0.040), but shows no statistical relationship with skin cancer, asthma, or kidney disease [cite: 3]. Levene's test and Tukey's post-hoc tests were integrated into this workflow [cite: 3].

## Conclusion
Cardiovascular diseases are the result of a complex interaction of biological, behavioral, and lifestyle factors [cite: 3]. While age and biological indicators like BMI and diabetes play a major role, controllable factors such as physical activity and weight management significantly impact reducing the risk [cite: 3]. This study emphasizes the need for public health policies to address both medical and lifestyle factors simultaneously [cite: 3].

## References
1. Dataset: [Personal Key Indicators of Heart Disease (Kaggle)](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease) [cite: 3]
2. Field, A. (2018). Discovering Statistics Using IBM SPSS Statistics [cite: 3].
3. IBM Corp. (2023). IBM SPSS User Guide [cite: 3].
