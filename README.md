# Healthcare Chronic Disease Prediction

**Project Status:** Planned

## Project Overview

An end-to-end, production-style machine learning system designed to predict the first occurrence of diabetes, hypertension and chronic kidney disease within a three-year prediction window.

The project combines large-scale synthetic healthcare data generation, leakage-safe feature engineering, machine learning classification, model calibration, fairness evaluation, automated ML pipelines and real-time prediction services.

## Technologies

### Programming and Data Processing

- Python
- Pandas
- NumPy
- PyArrow
- Parquet

### Machine Learning and Deep Learning

- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- TensorFlow

### Data Engineering and Storage

- Synthea
- Apache Kafka
- SeaweedFS (S3-compatible object storage)
- PostgreSQL
- Apache Airflow

### MLOps and Deployment

- MLflow
- FastAPI
- Docker Compose
- Prometheus
- Grafana
- GitHub Actions
- Pytest
- Ruff
- uv

## Dataset

The project uses Synthea to generate synthetic patient histories.

- Target population: 1,000,000 synthetic patients
- Batch size: 50,000 patients
- Total batches: 20
- Resumable batch generation
- Parquet-based feature storage

Patient data includes:

- Demographic information
- Medical encounters
- Historical diagnoses
- Laboratory observations
- Medication records
- Clinical measurements

The final eligible cohort size will depend on adult and disease-free cohort selection criteria.

No real patient records are required.

## Prediction Targets

- First-time diabetes
- First-time hypertension
- First-time chronic kidney disease

Prediction horizon: Three years.

## Data Leakage Prevention

- Fixed index date: December 31, 2022
- Historical records are used for feature generation
- Future disease outcomes are used for target labels
- Future information is excluded from model inputs
- Lifetime cumulative variables containing future information are excluded
- Existing disease history is considered during cohort selection

## Machine Learning Algorithms

- Logistic Regression
- Random Forest
- XGBoost
- LightGBM
- CatBoost
- TensorFlow Neural Network

## Project Objectives

- Generate one million synthetic patient histories
- Implement resumable batch data generation
- Build leakage-safe patient feature tables
- Develop three chronic disease prediction targets
- Store processed features in an S3-compatible data lake
- Compare multiple classification algorithms
- Evaluate model calibration
- Perform fairness auditing
- Select a champion model
- Track experiments using MLflow
- Automate training and deployment using Airflow
- Implement Kafka-based patient event streaming
- Deploy disease risk prediction endpoints
- Monitor model performance and data drift

## Project Architecture

### Batch Data Pipeline

Synthea Patient Generator
→ Raw Patient Records
→ Pandas Feature Builder
→ Cohort Selection
→ Feature Engineering
→ Disease Label Generation
→ Parquet Files
→ SeaweedFS Data Lake

### Model Training Pipeline

Feature Data
→ Model Training
→ Model Evaluation
→ Calibration and Fairness Checks
→ MLflow Model Registry
→ Champion Model Selection

PostgreSQL will store experiment and orchestration metadata.

SeaweedFS will store feature data and model artifacts.

### Real-Time Prediction Pipeline

Patient Events
→ Apache Kafka
→ Stream Scorer
→ FastAPI Prediction Endpoint
→ Disease Risk Scores

## ML Pipeline Orchestration

Apache Airflow will automate:

- Data ingestion
- Feature generation
- Data validation
- Model training
- Model evaluation
- Model registration
- Model deployment
- Model monitoring

## Model Evaluation Metrics

- ROC-AUC
- PR-AUC
- Recall at Top 10% Risk
- Brier Score
- Calibration Error
- Fairness Gap Across Groups

PR-AUC and calibration will be emphasized when evaluating rare disease outcomes.

## Responsible Machine Learning

- Synthetic patient data
- Temporal data leakage prevention
- Model calibration
- Fairness evaluation
- Race and ethnicity excluded from model inputs
- Demographic attributes retained where required for fairness auditing

## Deployment and Monitoring

- FastAPI for disease risk prediction
- MLflow for model tracking and registry
- Docker for application packaging
- Apache Kafka for streaming patient events
- Prometheus for metrics collection
- Grafana for monitoring dashboards
- GitHub Actions for automated testing and builds

## Monitoring Objectives

- API latency
- Prediction errors
- Data quality
- Feature drift
- Prediction distribution
- Prediction quality
- Pipeline success rate

## Implementation Roadmap

### Phase 1 - Foundation

- Development environment
- Docker infrastructure
- Synthea data generation
- Data lake configuration
- Feature engineering
- Cohort and label validation

### Phase 2 - Machine Learning

- Model training
- Model comparison
- Calibration
- Fairness evaluation
- Champion model selection
- MLflow experiment tracking

### Phase 3 - MLOps and Deployment

- Airflow DAGs
- FastAPI deployment
- Kafka streaming
- Prometheus metrics
- Grafana dashboards
- CI/CD workflows

## Implementation Status

Project implementation is planned.

Source code, pipeline configurations, trained models, evaluation reports and deployment documentation will be added progressively.

## Disclaimer

This project is intended for educational and machine learning research purposes only.

It uses synthetic healthcare data and is not a clinically validated diagnostic or medical decision-making system.
