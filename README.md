# Explainable AI for Drug Adverse Event Prediction with a Focus on Drug Allergy and Hypersensitivity

**CS5998 – Capstone Project**

- **Student:** A.S. Kularathna
- **Student ID:** 268466E
- **Programme:** Master of Data Science and Artificial Intelligence (MDSAI)
- **University:** University of Moratuwa

## 1. Project Overview

This project explores how machine learning, deep learning and explainable AI can be used to identify drug hypersensitivity-related adverse event reports.

The project combines information from AEOLUS and FAERS to build a complete pipeline covering data preparation, model training, evaluation and interpretation.

An interactive dashboard was also developed to present the main results and findings in an understandable way.

## 2. Project Objectives

- Prepare and integrate real-world drug safety data.
- Identify reports containing selected hypersensitivity-related terms.
- Compare machine learning and deep learning models.
- Evaluate the contribution of different feature sets.
- Explain model predictions using SHAP.
- Investigate the influence of missing information and reporting bias.
- Present the final results through an interactive dashboard.

## 3. Datasets

The project uses two main data sources:

- **FAERS:** FDA Adverse Event Reporting System.
- **AEOLUS:** A standardized resource containing adverse drug event data derived from FAERS.

A single-quarter pilot dataset was initially developed using 2014 Q1. The dataset was later expanded to include the first three quarters of 2014.

### Final Dataset Summary

| Description | Value |
|---|---:|
| Total reports | 672,956 |
| Unique drug concepts | 1,647 |
| Hypersensitivity-related reports | 14,857 |
| Other adverse event reports | 658,099 |
| Positive class percentage | 2.21% |

The target variable was created using 10 selected hypersensitivity-related terms. These labels are provisional and have not been clinically validated.

## 4. Project Workflow

The project follows an end-to-end workflow:

1. Data exploration
2. Outcome labelling
3. Data cleaning and integration
4. Feature preparation
5. Model training
6. Model evaluation and comparison
7. SHAP-based model interpretation
8. Reporting bias and ablation analysis
9. Dashboard development

## 5. Experimental Feature Sets

Three feature sets were developed to understand how additional information affects model performance.

| Experiment | Features |
|---|---|
| E1 – Basic | Drug concept, age and gender |
| E2 – Extended | Basic features, administration route, dose form and dose frequency |
| E3 – Contextual | Extended features, medication counts and treatment indications |

## 6. Models

Three classification models were implemented and compared:

- Logistic Regression
- XGBoost
- Multilayer Perceptron (MLP)

Class weighting was used to address the imbalance between hypersensitivity-related and other adverse event reports.

Classification thresholds were selected using the validation dataset.

## 7. Temporal Evaluation

The final models were trained and evaluated using a time-based split.

| Dataset | Quarter | Reports |
|---|---|---:|
| Training | 2014 Q1 | 251,245 |
| Validation | 2014 Q2 | 215,301 |
| Testing | 2014 Q3 | 206,410 |

The data preprocessing steps were fitted using the training dataset to reduce the risk of data leakage.

## 8. Final Model Results

XGBoost with the contextual feature set (E3) was selected because it achieved the highest Average Precision on the validation dataset.

### Comparison on the Final Test Dataset

| Model | Feature Set | ROC-AUC | Average Precision | F1-score |
|---|---|---:|---:|---:|
| Logistic Regression | E1 | 0.7592 | 0.1109 | 0.1992 |
| Logistic Regression | E2 | 0.7675 | 0.1229 | 0.2137 |
| Logistic Regression | E3 | 0.7685 | 0.1236 | 0.2282 |
| XGBoost | E1 | 0.7487 | 0.1091 | 0.1813 |
| XGBoost | E2 | 0.7763 | 0.1516 | 0.2472 |
| XGBoost | E3 | **0.7807** | **0.1920** | 0.2580 |
| MLP | E1 | 0.7583 | 0.1163 | 0.2018 |
| MLP | E2 | 0.7600 | 0.1549 | 0.2410 |
| MLP | E3 | 0.7634 | 0.1871 | **0.2596** |

### Selected Model Performance

| Metric | Value |
|---|---:|
| Model | XGBoost – E3 Contextual |
| Classification threshold | 0.7996 |
| Accuracy | 96.59% |
| Precision | 25.46% |
| Recall | 26.14% |
| F1-score | 0.2580 |
| ROC-AUC | 0.7807 |
| Average Precision | 0.1920 |

Although MLP achieved a slightly higher test F1-score, XGBoost remained the selected model based on the validation results.

## 9. Explainable AI

SHAP (SHapley Additive exPlanations) was used to understand which features influenced the predictions of the selected model.

The analysis included:

- Global feature importance
- Grouped feature importance
- Individual prediction explanations
- Correct and incorrect classification examples

The results showed that missing administration information, age, gender, medication counts and drug-related information influenced model predictions.

## 10. Reporting Bias and Ablation Analysis

Additional experiments were carried out to understand whether the model was learning from the available information or from patterns in missing information.

A Logistic Regression model trained using only missing information indicators achieved an Average Precision of 0.0550 on the final test dataset, compared with the naive baseline of 0.0226.

This suggests that reporting practices and missing information can influence classification performance.

## 11. Interactive Dashboard

A Streamlit dashboard was developed to present the project findings.

The dashboard includes:

- Dataset overview
- Model performance comparison
- Final model evaluation
- ROC and precision-recall curves
- SHAP explanations
- Reporting bias and ablation results

### Running the Dashboard

Clone the repository:

`git clone https://github.com/apsarak26/capstone_project_CS5998.git`

Navigate to the dashboard folder:

`cd capstone_project_CS5998/dashboard`

Install the required libraries:

`pip install -r requirements.txt`

Start the application:

`streamlit run app.py`

The dashboard can then be accessed at:

http://localhost:8501

The dashboard uses saved results and figures and does not require model retraining.

## 12. Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- XGBoost
- PyTorch
- SHAP
- Matplotlib and Seaborn
- Streamlit
- Git and GitHub

## 13. Limitations

- Hypersensitivity labels are provisional and have not been clinically validated.
- FAERS contains missing information and potential reporting bias.
- The study uses historical data from the first three quarters of 2014.
- The dataset is highly imbalanced.
- Model predictions do not establish that a particular drug caused an adverse reaction.

The system is intended for research and academic demonstration. It is not a clinical diagnosis tool or an individual patient risk assessment system.

## 14. Future Improvements

Future work could include:

- Using more recent drug safety data.
- Clinically validating the hypersensitivity outcome definition.
- Including additional reliable drug-related information.
- Further investigating reporting bias.
- Evaluating the models using independent datasets.
- Improving model calibration and classification performance.

## 15. Conclusion

This project developed a complete AI pipeline for identifying hypersensitivity-related adverse event reports.

The results showed that including additional contextual information can improve classification performance. The explainability and reporting bias experiments also highlighted the importance of understanding data quality and model behaviour alongside evaluation metrics.

The project provides a foundation for further research into explainable AI for drug safety analysis.

## 16. Data Sources and References

- FDA FAERS: https://fis.fda.gov/extensions/FPD-QDE-FAERS/FPD-QDE-FAERS.html
- AEOLUS research publication: https://doi.org/10.1038/sdata.2016.26
- AEOLUS dataset: https://doi.org/10.5061/dryad.8q0s4
- XGBoost: https://doi.org/10.1145/2939672.2939785
- SHAP: https://github.com/shap/shap
- Streamlit: https://docs.streamlit.io/

## Acknowledgement

This project was completed as part of the CS5998 Capstone Project under the Master of Data Science and Artificial Intelligence programme at the University of Moratuwa.
