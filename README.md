# Diabetes Risk Assessment: Turning Data into Health Awareness

## Project Description

This individual CSIS 4495 Applied Research project uses the 2025 CDC Behavioral Risk Factor Surveillance System (BRFSS) dataset to explore diabetes-related factors and classify self-reported diabetes status into three categories:

- No Diabetes
- Prediabetes
- Diabetes

The project combines data preparation, exploratory data analysis (EDA), machine learning, Power BI visualization, and web application development. The final model is a class-weighted Logistic Regression model using 13 demographic, socioeconomic, health, and lifestyle predictors.

The goal is to turn public health data into an accessible educational application that promotes diabetes risk awareness.

**This application is for research and educational purposes only. It is not a medical diagnostic tool, does not predict future diabetes onset, and does not replace clinical testing or professional medical advice.**

## Live Web Application

[Open Diabetes Risk Assessment](https://diabetes-risk-assessment-g28y.onrender.com/)

The application is hosted on Render. No local installation is required to use the public website. The first page may take a little time to load after a period of inactivity.

## Data Source

[CDC 2025 BRFSS Survey Data and Documentation](https://www.cdc.gov/brfss/annual_data/annual_2025.html)

- Original imported dataset: 356,158 records and 283 columns.
- Modeling dataset: 352,705 records after excluding pregnancy-only diabetes, unknown or refused target responses, and missing target values.
- Target variable: `DIABETE4`.

| Target class | Records | Unweighted sample proportion |
| --- | ---: | ---: |
| No Diabetes | 290,712 | 82.42% |
| Prediabetes | 10,166 | 2.88% |
| Diabetes | 51,827 | 14.69% |

The percentages may not add to exactly 100% due to rounding.

## Model Inputs

The final Model A uses 13 predictors, organized into three assessment sections.

| Section | Predictors |
| --- | --- |
| About You | Age, sex, race/ethnicity, education, annual household income |
| Health | BMI, high blood pressure, high cholesterol, general health |
| Lifestyle | Smoking status, physical activity, fruit intake frequency, vegetable intake frequency |

## Model Development and Evaluation

The dataset was divided using an 80/20 stratified split: 282,164 training records and 70,541 test records. The preprocessing pipeline uses median imputation and standardization for numeric features, and most-frequent imputation and one-hot encoding for categorical features. The preprocessor was fitted on the training data only.

The following model configurations were compared:

- Baseline Logistic Regression
- Weighted Logistic Regression
- Oversampled Logistic Regression
- Custom-weight Logistic Regression
- Baseline Random Forest
- Weighted Random Forest
- Oversampled Random Forest
- HistGradientBoosting

An alternative feature set (Model B), including additional healthcare access variables, was also explored.

Weighted Logistic Regression was selected because it improved prediabetes detection compared with baseline models and achieved results similar to oversampling without increasing the training dataset size.

| Selected model metric | Result |
| --- | ---: |
| Accuracy | 62.5% |
| Macro F1 | 0.423 |
| Prediabetes recall | 31.7% |
| Prediabetes F1 | 0.096 |

Prediabetes remains the most difficult class to identify. The reported metrics were used in model comparison and selection; independent validation is still needed.

## Web Application

The website contains three main sections:

### Risk Assessment

1. **About You:** enter demographic and socioeconomic information.
2. **Health:** enter height and weight using metric or imperial units. BMI is calculated automatically. Complete the remaining health questions.
3. **Lifestyle:** enter smoking status, physical activity, and daily fruit and vegetable intake frequencies.
4. **Review & Predict:** review the 13 model inputs and select **Predict Risk** to view the result.

Flask sessions retain inputs between assessment steps. The application converts the inputs into a pandas DataFrame, applies the saved preprocessor, and uses the saved model to generate the predicted category and three prediction scores.

The result page provides explanations of the predicted categories, diabetes education, Canadian and U.S. A1C reference values, official health resources, and a voluntary user feedback survey with a direct link for mobile users.

### Data Dashboard

Five Power BI pages explore:

- Diabetes risk overview
- Diabetes risk factors
- Machine learning model performance
- Socioeconomic and lifestyle patterns
- Key influencers and top segments

The public website displays exported dashboard screenshots with tab-based navigation. The original PBIX report is retained in the repository for interactive analysis in Power BI Desktop.

### About

The About page describes the project, objectives, data source, prediction model, and limitations.

## Technology Stack

| Component | Technologies |
| --- | --- |
| Data analysis and modeling | Python, pandas, NumPy, Jupyter Notebook, scikit-learn |
| Saved model artifacts | joblib |
| Web application | Flask, Jinja, HTML, CSS, JavaScript |
| UI design | Figma |
| Data visualization | Power BI |
| User feedback | Google Forms |
| Deployment and version control | Render, Gunicorn, GitHub |

## Project Structure

Key repository files and directories:

```text
F26_4495_S2_LiqinS/
├── DocumentsAndReports/        # Project reports and documentation
├── Implementation/
│   ├── DiabetesAnalysis.ipynb  # Data analysis and model development
│   ├── models/
│   │   ├── preprocessor.pkl
│   │   └── weighted_logistic_model.pkl
│   └── webapp/
│       ├── app.py
│       ├── requirements.txt
│       └── templates/         # Assessment and other page templates
└── README.md
```

The repository also contains the original Power BI report and website assets. The tree above shows the main files needed for the analysis and Flask application rather than every repository file.

## Installation Instructions

The public website requires no installation. To run the Flask application locally, follow the steps below. The documented working environment uses Python 3.13.9 and scikit-learn 1.7.2.

### 1. Clone the repository

```bash
git clone https://github.com/fujisoftboy2009/F26_4495_S2_LiqinS.git
cd F26_4495_S2_LiqinS
```

If the repository is private, authenticate using an authorized GitHub account. Alternatively, download the repository and open a terminal in its root directory.

### 2. Create and activate a Python environment

Using Anaconda or Miniconda:

```bash
conda create -n diabetes-app python=3.13.9 -y
conda activate diabetes-app
```

### 3. Install dependencies

From the repository root:

```bash
python -m pip install -r Implementation/webapp/requirements.txt
```

Use the repository requirements file to maintain compatibility with the saved preprocessing and model files.

### 4. Run the Flask application

```bash
cd Implementation/webapp
python app.py
```

Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/) in a browser.

### 5. Test the application

Complete the four assessment steps using a hypothetical profile and select **Predict Risk**. Verify that the result page displays a predicted category and all three prediction scores. Press `Ctrl+C` in the terminal to stop the local server.

The saved preprocessor and model files must be present in `Implementation/models/`. The original BRFSS dataset is not required to run the web application. It is required, together with the notebook and its analysis dependencies, to reproduce the data analysis or retrain the model.

## Render Deployment

The Flask application is deployed from the GitHub `main` branch.

Build command:

```bash
pip install -r Implementation/webapp/requirements.txt
```

Start command:

```bash
cd Implementation/webapp && gunicorn app:app --bind 0.0.0.0:$PORT
```

Configure the required environment variables, including `SECRET_KEY`, on the hosting platform. Do not commit private secrets to the repository.

## Scenario Testing

Two hypothetical profiles were compared with existing public diabetes risk assessment tools.

| Tool | Case 1 | Case 2 |
| --- | --- | --- |
| CDC Prediabetes Risk Test | 4/10 – Low risk | 9/10 – High risk |
| Canadian CANRISK | 27 – Moderate risk | 75 – High risk |
| BRFSS classifier | Prediabetes (52.0%) | Diabetes (50.6%) |

The tools broadly agreed in flagging the higher-risk profile but differed for the first profile. These comparisons are preliminary reasonableness checks, not clinical validation. The tools use different predictors, methods, and prediction targets.

## User Feedback and Improvements

A voluntary survey received 11 submissions as of December 5, 2026.

| Evaluation criterion | Responses | Average rating |
| --- | ---: | ---: |
| Ease of use | 11 | 4.64/5 |
| Website design and layout | 11 | 4.73/5 |
| Practical usefulness | 10 | 4.20/5 |

Based on user feedback, the application was updated to improve mobile survey accessibility and provide clearer prediction category explanations, diabetes education, and official health resources. These responses provide preliminary usability feedback, not a measure of clinical accuracy.

## Limitations

- BRFSS is a cross-sectional survey based on self-reported health information; it does not establish future diabetes incidence or laboratory-confirmed status.
- The target variable does not distinguish Type 1 from Type 2 diabetes.
- Undiagnosed cases may be included in the No Diabetes group.
- Prediabetes is a small minority class and remains difficult to identify.
- Prediction scores are not calibrated individual clinical probabilities.
- The model was trained on U.S. survey data; generalizability to other populations requires further evaluation.
- User feedback is based on a small, self-selected sample.

A No Diabetes prediction does not rule out diabetes. Do not delay medical screening or change treatment based on the model's results.

## Project Status and Documentation

The research, model development, five Power BI pages, Flask application, public deployment, user feedback collection, and website improvements are complete. The final website feature update was committed on December 1, 2026.

The `DocumentsAndReports/` directory is the location for project reports and final delivery documents. The Final Report includes an Installation Guide and a User Guide with screenshots.

## Author

Liqin Shi — Individual project, CSIS 4495 Applied Research Project, Douglas College.
