# product-metrics-analysis-week1.3 - Mini Business Analysis

## Business Question
Do users who log in more during their first week have a higher probability of being active after four weeks?

## Dataset
This dataset contains user login activity during the first week and their activity status after four weeks.

**Columns:**
- `logins_7d`: number of logins in the first week  
- `active_week_4`: 1 if the user was active in week 4, 0 if not  

---

## Analysis Steps

### 1. Distribution Analysis
The mean number of logins in the first week is significantly higher than the median, indicating the presence of outliers.  
- Median = 3 (typical user)  
- 90th percentile (P90) = 10.5 (heavy users)

> The median and P90 provide a more accurate representation of typical user behaviour and high-engagement outliers, respectively.

### 2. Comparison Between Low and High Engagement Users
- Users with low first-week engagement (<3 logins) are unlikely to remain active in week 4.  
- Heavy users (>10 logins) maintain activity, confirming that early engagement is critical for retention.

### 3. Retention Calculation
- Overall retention: 60%  
- Churn: 40%  

> While 60% retention shows some initial success, the 40% churn highlights a clear opportunity to improve early engagement and product understanding.

---

## Insights

1. **Skewed Engagement Distribution:** The first-week login distribution is highly skewed, with a few heavy users generating the majority of activity, while the typical user logs in only three times.  
2. **Early Engagement Drives Retention:** Users with higher first-week engagement are significantly more likely to remain active after four weeks, emphasising the importance of onboarding and initial activation.  
3. **Churn Indicates Value Gap:** A 40% churn rate suggests many users do not perceive sufficient value in the early days, highlighting the need for guided experiences, tutorials, and in-app support during initial logins.

---

## Recommended Actions

- Implement **guided onboarding** to ensure users reach a minimum of 3 logins in the first week.  
- Introduce **activation checkpoints** and reminders to encourage early engagement.  
- Offer **assisted usage** via in-app guidance or tutorials to communicate product value quickly.  
- Monitor impact using **A/B tests** focused on week 4 retention.
