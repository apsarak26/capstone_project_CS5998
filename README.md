# capstone_project_CS5998
This repository created for In26-S3-CS5998 Capstone project

# Explainable AI for Drug Adverse Event Prediction with a Focus on Drug Allergy and Hypersensitivity

CS5998 – Capstone Project  
Master of Data Science and Artificial Intelligence  
University of Moratuwa

## Project Overview

This project explores the use of Machine Learning and Explainable AI to identify hypersensitivity-related adverse drug event reports using real-world drug safety data.

The main aim is to investigate how drug information, patient characteristics and treatment-related information contribute to model predictions and understand the factors influencing these predictions.

## Objectives

- Identify hypersensitivity-related adverse event reports.
- Prepare a structured dataset using AEOLUS and FAERS.
- Investigate the contribution of different feature sets to model performance.
- Develop and compare machine learning models.
- Explain model predictions using SHAP.

## Datasets

Two main datasets are used in this project:

- **AEOLUS:** Provides standardized drug concepts and adverse reaction information.
- **FAERS:** Provides additional patient demographics, medication and treatment-related information.

FAERS data from the first quarter of 2014 is used for the initial pilot study.

The integrated dataset contains 251,245 reports, of which 5,326 are provisionally labelled as hypersensitivity-related.

## System Architecture

![System Architecture](System%20Architecture_%20Diagram.png)

## Methodology

The project is divided into the following stages:

1. Data exploration and identification of hypersensitivity-related reaction terms.
2. Data cleaning, outcome labelling and primary suspect drug selection.
3. Integration of AEOLUS and FAERS data.
4. Exploratory data analysis.
5. Feature selection and model preprocessing.
6. Model training and evaluation.
7. Model comparison and explainability analysis.

### Feature Sets

Three feature sets are used to study how additional information affects model performance.

| Experiment | Features |
| --- | --- |
| E1 – Basic | Drug concept, age and gender |
| E2 – Extended | E1 with administration route, dose form and dose frequency |
| E3 – Contextual | E2 with medication counts and indication information |

### Machine Learning Models

- Logistic Regression – Baseline model
- XGBoost – Tree-based classification model

Class weighting is used to address class imbalance. The dataset is divided into training (70%), validation (15%) and test (15%) sets.

Preprocessing transformations are fitted using only the training data to reduce the risk of data leakage.

## Preliminary Results

XGBoost with the contextual feature set (E3) was selected based on its validation performance.

The initial results suggest that additional treatment and medication-related information can improve classification performance.

SHAP analysis also identified the influence of missing information on model predictions, highlighting potential reporting bias in the dataset.

Detailed results and visualizations are available in the model evaluation and explainability notebooks.

## Repository Structure

| Notebook | Description |
| --- | --- |
| `Data_exploration.ipynb` | Initial AEOLUS data exploration |
| `Outcome_labeling.ipynb` | Hypersensitivity labelling and primary suspect drug selection |
| `aeolus_feature_exploration.ipynb` | Exploration of additional AEOLUS features |
| `FAERS_Preprocessing_EDA_and_AEOLUS_Integration.ipynb` | FAERS preprocessing, integration and EDA |
| `Pilot_Model_Preprocessing.ipynb` | Feature preparation and dataset splitting |
| `Baseline_Logistic_Regression.ipynb` | Baseline model implementation |
| `XGBoost_Model.ipynb` | XGBoost model implementation |
| `Model_Evaluation_and_Comparison_ipynb.ipynb` | Model evaluation and comparison |
| `Explainable_AI_SHAP.ipynb` | Model explainability using SHAP |

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib
- Google Colab
- Google Drive
- GitHub

## How to Run

1. Obtain the AEOLUS and FAERS 2014 Q1 datasets.
2. Upload the datasets to Google Drive.
3. Open the notebooks in Google Colab.
4. Mount Google Drive and update the file paths if required.
5. Execute the notebooks in the order listed above.

Large datasets, trained models and generated outputs are stored separately in Google Drive.

## Limitations

- The hypersensitivity labels are provisional and require further validation.
- The dataset contains missing information, class imbalance and potential reporting bias.
- The current implementation is limited to a single reporting quarter.
- Reported drug-reaction associations do not establish causality.

The current model classifies adverse event reports rather than predicting individual clinical allergy risk.

## Future Work

- Extend the dataset to include additional reporting periods.
- Refine the hypersensitivity labelling approach.
- Explore deep learning models.
- Improve model performance and perform further validation.
- Investigate the influence of missing information.

## Project Status

**Milestone 2 – Completed Pilot Implementation**

Data preprocessing, exploratory analysis, baseline and improved model development, model evaluation and initial explainability analysis have been completed.

Further development and validation are planned for the final submission.
