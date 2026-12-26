from pathlib import Path

content = r"""# TEMPRIS — Project Plan

## Project title

**TEMPRIS: An Explainable Ensemble Learning-Based Framework for Predictive Hard Drive Failure Detection Using SMART Data**

## 1. Project overview

TEMPRIS is a machine-learning-based system that aims to identify hard drives at elevated risk of failure using historical SMART (Self-Monitoring, Analysis and Reporting Technology) data.

The project will use real-world drive records, develop and evaluate predictive models, investigate ensemble-learning strategies, and provide interpretable risk information through a dashboard.

The initial prediction objective is to estimate whether a drive will fail within a defined future window (initially targeted at **7 days**). This target must be validated against the available data and documented carefully. A failure-risk classification is not the same as predicting the exact time a drive will fail.

### Main objectives

- Build a reproducible pipeline for processing SMART data.
- Explore and select useful SMART attributes and temporal features.
- Train and compare supervised classification models.
- Evaluate ensemble methods against appropriate baselines.
- Explain model predictions using explainability techniques such as SHAP.
- Present drive-level predictions and explanations in a dashboard.
- Evaluate generalization, false alarms, and missed failures using leakage-aware validation.

## 2. Proposed system workflow

```text
Backblaze SMART data
        |
        v
Data ingestion and validation
        |
        v
Cleaning and feature engineering
        |
        v
Leakage-aware dataset construction
        |
        v
Model training and evaluation
        |
        v
Ensemble model and risk estimates
        |
        v
Explainability (e.g. SHAP)
        |
        v
Streamlit dashboard
```

## 3. Team responsibilities

The team has three members. Each member owns a workstream and its deliverables. All members are expected to understand the overall system and participate in integration, testing, and the final presentation.

### Member 1 — ML Modeling Lead

**Primary responsibility:** Machine-learning algorithms, experimentation, and predictive model development.

Tasks:
- Learn and implement classification fundamentals.
- Establish a baseline using Logistic Regression.
- Experiment with Decision Trees and Random Forest.
- Experiment with XGBoost.
- Compare models using suitable evaluation metrics.
- Investigate ensemble strategies such as voting and stacking.
- Tune model hyperparameters where justified.
- Save the final trained model and document its expected input format.
- Work with the data engineer to ensure training and inference use identical features and preprocessing.

**Deliverables:**
- Reproducible training and evaluation code.
- Model comparison report.
- Selected trained model artifact.
- Documented prediction interface and feature order.
- Evaluation results with limitations.

### Member 2 — Data Engineering Lead

**Primary responsibility:** SMART data acquisition, cleaning, labeling, and feature engineering.

Tasks:
- Explore the Backblaze Drive Stats dataset and its schema.
- Document relevant fields and SMART attributes.
- Build a reproducible data-ingestion pipeline.
- Handle missing values, invalid records, and duplicates appropriately.
- Investigate SMART attribute meanings and drive-model differences.
- Develop useful temporal features from historical observations.
- Construct the target label for failure within the chosen prediction window.
- Check for label leakage and feature leakage.
- Produce consistent train, validation, and test datasets or a documented dataset-generation process.

**Deliverables:**
- Data dictionary.
- Reproducible preprocessing and feature-engineering pipeline.
- Documented target-label definition.
- Processed dataset specification.
- Data-quality and class-distribution report.

### Member 3 — Explainability and Application Lead

**Primary responsibility:** Model explanations and user-facing dashboard.

Tasks:
- Learn explainable-AI concepts and SHAP.
- Build global feature-importance visualizations.
- Build local explanations for individual drive predictions.
- Develop the Streamlit dashboard using mock predictions initially.
- Create drive-health and risk visualizations.
- Integrate the final model and its preprocessing interface.
- Display predictions, risk estimates, and explanations clearly.
- Test the dashboard with valid and invalid inputs.

**Deliverables:**
- Streamlit application.
- Explainability module and visualizations.
- Integration code for model inference.
- Dashboard usage instructions.

## 4. Integration contracts

Independent development is possible only if the workstreams agree on interfaces early. These contracts should be reviewed and updated by the team as implementation decisions are finalized.

### 4.1 Data contract

The data-engineering workstream must document:
- The exact feature names and data types.
- Feature units and definitions where known.
- Feature ordering expected by the model.
- Missing-value representation and preprocessing rules.
- The target definition and prediction horizon.
- How records are grouped by drive and ordered in time.
- Which columns are identifiers or metadata rather than model features.

The illustrative names below are examples only. The final schema must be based on the selected dataset and experiments.

| Example field | Purpose |
|---|---|
| `date` | Observation date |
| `serial_number` | Drive identifier; generally not a predictive feature |
| `model` | Drive model metadata |
| `smart_5_raw` | Example SMART attribute |
| `smart_187_raw` | Example SMART attribute |
| `smart_197_raw` | Example SMART attribute |
| `failed_within_7_days` | Example target label |

### 4.2 Model contract

The ML workstream should expose a stable inference interface. The dashboard should not need to know the internal details of each algorithm.

Example interface (to be adapted to the final preprocessing pipeline):

```python
# Illustrative interface only.
prediction = predictor.predict(input_data)
probability = predictor.predict_proba(input_data)
```

The model package must document:
- Required input columns and their order.
- Preprocessing steps.
- Model and library versions.
- Meaning of output classes.
- Meaning and calibration status of predicted probabilities.
- How to load the model artifact safely and reproducibly.

The preprocessing used during inference must be the same as the preprocessing used during training. Prefer saving the preprocessing and estimator together in a single reproducible pipeline.

### 4.3 Explainability contract

The explainability workstream needs:
- The exact trained model or supported prediction pipeline.
- The same feature representation used by the model.
- Feature names and ordering.
- A documented explanation method compatible with the selected model.

SHAP explanations must be tied to the actual model and inputs. Feature importance should not be presented as proof of causation.

## 5. Validation and leakage prevention

This project uses historical, repeated observations of drives. Randomly splitting individual daily rows can cause observations from the same drive to appear in both training and testing sets, leading to overly optimistic evaluation.

The team should:
- Consider chronological validation to simulate predicting future outcomes from past data.
- Keep drive identities separated across partitions where appropriate for the intended generalization claim.
- Ensure features use only information available at prediction time.
- Generate future failure labels without allowing future observations into the input features.
- Define how drives that disappear from the dataset are treated; disappearance alone should not automatically be labelled as failure.
- Report class imbalance and use metrics beyond accuracy.

Potential evaluation metrics:
- Precision
- Recall
- F1-score
- Confusion matrix
- PR-AUC / average precision
- ROC-AUC where appropriate
- False-positive and false-negative rates

The team should choose metrics based on the operational cost of missed failures and false alarms. Do not claim a model is reliable based on accuracy alone.

## 6. GitHub collaboration workflow

Use one shared GitHub repository and separate feature branches.

Suggested branches:

| Member | Branch |
|---|---|
| Member 1 — ML | `feature/ml-modeling` |
| Member 2 — Data | `feature/data-pipeline` |
| Member 3 — App and XAI | `feature/dashboard-xai` |

Workflow:
1. Keep `main` as the stable integrated branch.
2. Each member creates and works on their own feature branch.
3. Commit changes in small, meaningful units.
4. Push the feature branch regularly.
5. Open a Pull Request when a component is ready for review.
6. Have another member review the changes.
7. Resolve conflicts and run relevant tests before merging.
8. Merge into `main` only when the component is compatible with the agreed contracts.

Do not commit large raw datasets, secrets, virtual environments, or unnecessary generated artifacts. Use `.gitignore` and document how to obtain the data. If model artifacts are too large for normal Git, agree on an appropriate artifact-storage approach.

## 7. Suggested repository structure

```text
TEMPRIS/
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── reference/
├── notebooks/
├── src/
│   ├── data_pipeline/
│   ├── ml_models/
│   └── explainability/
├── models/
├── app/
├── reports/
├── tests/
├── README.md
├── PROJECT_PLAN.md
└── requirements.txt
```

The exact structure may evolve. Keep reusable code in `src/`, exploratory work in `notebooks/`, the dashboard in `app/`, and reports in `reports/`.

## 8. Initial independent sprint

All three members can begin in parallel using agreed interfaces.

| Member | Initial task |
|---|---|
| Member 1 — ML | Learn and experiment with baseline classifiers using a small sample or clearly documented mock dataset. |
| Member 2 — Data | Inspect Backblaze data, document the schema, and prototype the ingestion and preprocessing pipeline. |
| Member 3 — App and XAI | Learn SHAP concepts and build the dashboard layout using mock predictions and clearly labelled sample data. |

At the end of the sprint, hold an integration meeting to agree on:
- The first processed feature schema.
- The target-label definition and prediction horizon.
- The model inference interface.
- The explanation output expected by the dashboard.
- Tests needed before integration.

## 9. Team working rules

- Each member owns their assigned workstream but should understand the complete project.
- Share progress and blockers regularly.
- Do not silently change feature names, target definitions, or interfaces.
- Document assumptions and decisions.
- Use mock data only for UI development and label it clearly.
- Do not report illustrative metrics as experimental results.
- Review each other's work before merging.
- Test the complete pipeline together before the final submission.

## 10. Milestones

1. **Project setup:** Repository, environment, team roles, and project plan.
2. **Data milestone:** Documented schema and reproducible processed dataset.
3. **Baseline ML milestone:** First real model and leakage-aware evaluation.
4. **Model experimentation milestone:** Comparison of multiple algorithms.
5. **Ensemble milestone:** Selected and evaluated ensemble strategy.
6. **Explainability milestone:** Global and individual prediction explanations.
7. **Application milestone:** Integrated dashboard and inference pipeline.
8. **Final validation:** Tests, limitations, documentation, and reproducibility.
9. **Portfolio launch:** Final README, screenshots/demo, resume entry, and LinkedIn announcement.

## 11. Definition of done

TEMPRIS is ready for final presentation when:
- The data pipeline can be reproduced from documented inputs.
- The target and prediction horizon are clearly defined.
- Training and testing avoid identified leakage risks.
- Baselines and candidate models are compared fairly.
- The final model's performance and limitations are reported honestly.
- The dashboard uses the actual model pipeline.
- Explanations correspond to actual predictions.
- Setup, usage, and reproduction instructions are documented.
- All three members can explain the architecture and their contributions.

---

**Project principle:** Learn, implement, document, review, and integrate. The goal is not just to combine three codebases, but to deliver one reproducible and explainable hard-drive failure prediction system.
"""

path = Path("/mnt/data/TEMPRIS_PROJECT_PLAN.md")
path.write_text(content, encoding="utf-8")
print(f"Created: {path}")
