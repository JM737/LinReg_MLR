# Applying Simple and Multiple Linear Regression to a Synthetic Fitness Dataset

> **Academic learning activity — not a full research study.** The professor provided the dataset and starter code/notebook for this assignment. The purpose was to learn data-cleaning, feature-selection, and linear-regression concepts by following the supplied workflow. The supplied code is not presented as independently authored.

## Project snapshot

| | |
|---|---|
| **Task** | Explore prediction of a synthetic fitness outcome (`is_fit`) using health and lifestyle attributes |
| **Algorithms** | Simple Linear Regression (SLR) and Multiple Linear Regression (MLR) |
| **Data** | Synthetic Fitness Classification dataset; the paper describes 2,000 samples and 11 columns |
| **Target** | `is_fit` |
| **Workflow** | Data cleaning and encoding, correlation analysis, feature selection, train/test split, regression, and metric evaluation |
| **Paper-reported results** | SLR: MSE 0.23, R² 0.05; MLR: MSE 0.16, R² 0.33 |
| **Tools** | Python, Jupyter Notebook, pandas, NumPy, scikit-learn, Matplotlib, Seaborn |
| **Scope** | Course activity for learning data preparation and comparing two regression workflows |

**View the activity paper:** [Open the PDF](Report.pdf)

## Abstract

This course activity follows a professor-provided workflow to explore Simple and Multiple Linear Regression on a synthetic fitness dataset. The notebook demonstrates data inspection and cleaning, handling outliers and missing values, mapping categorical values, normalization and one-hot encoding, correlation analysis, feature selection, model training, and evaluation. The paper reports that the MLR model performed better than the SLR model in its reported experiment, with R² values of 0.33 and 0.05, respectively. These are figures reported in the activity paper and are not independently validated estimates of real-world performance.

## 1. Introduction

Linear regression models estimate relationships between input features and an outcome. SLR uses one input feature, while MLR uses multiple features. This activity applies both approaches to a synthetic dataset intended to represent health and lifestyle attributes associated with a binary fitness outcome.

The assignment focuses on understanding the workflow and the effects of data preparation and feature selection. It does not establish that either model is suitable for healthcare decisions or real-world deployment.

## Materials and attribution

The **professor provided the dataset and starter code/notebook**. The notebook code is not claimed as independently authored. The learning objective was to follow the provided workflow, understand the concepts, and interpret the resulting analysis. The paper and README document the course activity and its reported outcomes.

The notebook loads `Synthetic_Data.csv` with `pandas.read_csv`. The paper identifies the dataset as the synthetic Fitness Classification dataset from Kaggle and describes 2,000 samples and 11 columns. The attached files do not include an XLSX workbook or the CSV data file. If the professor originally distributed the data as an `.xlsx` workbook, that workbook is not currently included here; the notebook itself expects a CSV named `Synthetic_Data.csv`.

## 2. Methods

### Data and features

The paper describes health and lifestyle fields including age, height, weight, heart rate, blood pressure, sleep hours, nutrition quality, activity index, gender, smoking status, and `is_fit`. The notebook's SLR cell uses `activity_index` as its single feature. The paper reports that its MLR analysis uses multiple attributes selected based on their relationship with the target.

| Data role | Fields / details |
|---|---|
| Predictors (`X`) | Health and lifestyle attributes; the SLR notebook example uses `activity_index` |
| Target (`y`) | `is_fit`, the fitness outcome |
| Source | Professor-provided course data; the notebook expects `Synthetic_Data.csv` |

### Preparation and modeling workflow

The paper and notebook describe or demonstrate these concepts:

1. Load the dataset and inspect its fields and values.
2. Handle outliers and missing values, including dropping rows missing selected fields in the notebook's SLR example.
3. Map categorical values to numeric representations where required.
4. Normalize numeric columns and one-hot encode categorical data as described in the paper.
5. Use Pearson correlation analysis to examine feature relationships and inform selection.
6. Split data into training and test sets; the notebook's SLR example uses an 80/20 split with `random_state=42`.
7. Fit regression model(s), generate predictions, and evaluate with Mean Squared Error (MSE) and R-squared (R²).

### Technologies

- **Python** for the notebook workflow.
- **Jupyter Notebook** for the guided, executable activity.
- **pandas and NumPy** for data handling and numerical operations.
- **scikit-learn** for train/test splitting, linear regression, and evaluation metrics.
- **Matplotlib and Seaborn** for visualizations reported or referenced in the activity.

## 3. Results

The following values are **reported in the paper**:

| Model | MSE reported in paper | R² reported in paper |
|---|---:|---:|
| Simple Linear Regression | 0.23 | 0.05 |
| Multiple Linear Regression | 0.16 | 0.33 |

The paper reports a higher R² and lower MSE for MLR than for SLR in this activity. This comparison is limited to the paper's stated dataset and experimental setup; it should not be generalized to other data or interpreted as evidence of clinical utility.

### Reproducibility note

The paper and attached notebook do not provide a complete, directly matching record of both model runs. The notebook includes an SLR workflow using `activity_index` to predict `is_fit`, while the paper reports SLR and MLR results. The paper also contains inconsistencies in variable names and reported correlation values (for example, `nutrition_index` versus `nutrition_quality`, and rounded values described inconsistently). The attached files alone are therefore insufficient to verify that the paper's reported MLR result can be reproduced exactly. Keep the reported paper metrics distinct from any outputs generated by rerunning the notebook.

## 4. Discussion and limitations

This activity provides practice with common data preparation steps, correlation analysis, feature selection, regression modeling, and evaluation metrics. The paper's reported results illustrate how SLR and MLR can produce different outcomes under a particular setup.

This is a **course learning activity**, not a fully fledged research study. The professor supplied the data and starter code, and the task was to learn the concepts and understand the workflow. The results are not independently validated, and the described synthetic dataset does not support conclusions about patient health or clinical use.

The notebook and paper do not fully align in their documented workflows, and the MLR execution details are not sufficiently represented in the attached notebook for exact reproduction. The paper also describes one train/test experiment and does not report uncertainty estimates or repeated cross-validation. Reconciling the source data, notebook, variable names, and paper tables would be needed for a reproducible comparison.

## Reproduction

Open [`Jupyter_Notebook_pynb(1).ipynb`](Jupyter_Notebook_pynb%281%29.ipynb) in Jupyter Notebook or Google Colab. Place `Synthetic_Data.csv` in the notebook's working directory, or update the path in the notebook. The attached materials do not include this CSV or an XLSX workbook, so obtain the professor-provided data before running the notebook.

Install the main dependencies with:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

Run the cells in order. Reproducing the paper's reported SLR and MLR results requires checking that the data, feature choices, preprocessing, split, and model settings match the paper's intended setup.

## Repository files

| File | Purpose |
|---|---|
| [`Jupyter_Notebook_pynb(1).ipynb`](Jupyter_Notebook_pynb%281%29.ipynb) | Professor-provided notebook used to study linear regression and data preparation |
| [`Report.pdf`](Report.pdf) | Activity paper describing the workflow and reporting model metrics |
| `Synthetic_Data.csv` | Expected notebook input; professor-provided dataset, not included with the attached files |
| `README.md` | Activity overview, methods, results, attribution, and limitations |

## Citation and academic integrity

When reusing this repository, retain the attribution that the professor supplied the dataset and starter code/notebook. Do not present the supplied code or data as independently authored. The student contribution is the learning exercise, interpretation, and accompanying paper/documentation, as applicable to the course submission.

## License

No license is specified. The dataset and starter code are course-provided materials. Obtain permission from the instructor before redistributing or reusing them outside the intended academic context.
