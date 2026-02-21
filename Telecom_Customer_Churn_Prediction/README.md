# Telecom Customer Churn Prediction

Predicting customer churn for a telecommunications provider using machine learning to enable proactive retention strategies.

---

## Project Overview

Customer churn prediction identifies subscribers likely to leave, allowing companies to act before revenue is lost.  

This project implements a **full ML workflow** using the Telco Customer Churn dataset:

- Data cleaning & preprocessing  
- Exploratory Data Analysis (EDA)  
- Feature engineering  
- Model comparison & cross-validation  
- Hyperparameter tuning  
- Threshold optimization  
- Business-aligned interpretation  

**Models Evaluated:**  
- **Logistic Regression** – interpretable, strong recall  
- **Tuned Random Forest** – captures non-linear relationships  

---

## Key Results (Threshold = 0.35)

| Model                  | ROC-AUC | Recall | Precision |
|------------------------|---------|--------|-----------|
| **Logistic Regression**    | 0.83    | 0.71   | 0.54      |
| **Tuned Random Forest**    | 0.84    | 0.73   | 0.56      |

**Final Model:** Logistic Regression  
**Reason:** Interpretability, ease of deployment, and strong recall make it suitable for actionable business decisions.

---

## Top Features Influencing Churn

1. **Tenure** – Shorter-tenure customers are more likely to churn  
2. **TotalCharges** – Higher total charges correlate with churn  
3. **MonthlyCharges** – Higher monthly charges increase churn likelihood  
4. **InternetService_Fiber optic** – Fiber internet users churn more  
5. **PaymentMethod_Electronic check** – Customers paying via electronic check are at higher risk  

> Shorter-tenure customers with higher bills, fiber internet, or electronic check payments are priority targets for retention efforts.

---

## Conclusion

- **Final Model:** Logistic Regression (Threshold = 0.35) is chosen for deployment due to **interpretability, ease of deployment, and strong recall**.  
- **Tuned Random Forest:** Slightly higher ROC-AUC (0.84) and recall (0.73), confirming non-linear effects exist but are marginal.  
- **Threshold Optimization:** Lowering threshold from 0.5 → 0.35 significantly improves recall for churned customers, aligning the model with business goals.  
- **Cross-Validation:** Confirms stability of both models across multiple data splits.  
- **Business Insights:** Month-to-month contracts, short tenure, high monthly charges, and lack of online security are strong churn predictors.  
- **Recommended Actions:** Early-tenure onboarding, contract incentives, retention offers for high-charge customers, and recall-optimized churn alerts.
