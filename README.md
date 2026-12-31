# Breast Cancer Prediction System

### From Diagnostic Measurements to Predictive Insight

How can patterns in diagnostic measurements be translated into
meaningful predictions?

This project explores that question through statistical analysis and
supervised machine learning, using the Wisconsin Diagnostic Breast
Cancer (WDBC) dataset to classify breast tumours as **benign or
malignant**.

The work brings together data preparation, predictive modelling, model
evaluation and interactive application development, making the resulting
classification system accessible through a Streamlit interface.

**[Explore the Live
Application](https://missprecb-breast-cancer-prediction.streamlit.app/)**
· **[View the Source
Code](https://github.com/MissPrecB/Breast-Cancer-Prediction-System)**

------------------------------------------------------------------------

## The Project

Data becomes useful when it helps us understand a problem, recognise
patterns and evaluate possible outcomes.

In this project, diagnostic measurements provide the basis for exploring
how supervised machine learning can distinguish between two breast
tumour classifications.

Rather than stopping at model development, the project extends the
analytical process into an interactive application where users can
explore the system's predictive functionality.

The result is a practical demonstration of how statistical thinking and
technology can work together to address a real-world classification
problem.

## What the Project Explores

-   How diagnostic measurements relate to benign and malignant tumour
    classifications.
-   How preprocessing and feature scaling contribute to machine learning
    workflows.
-   How supervised classification algorithms can be developed and
    evaluated.
-   How model performance can inform predictive model selection.
-   How a trained model can be integrated into an interactive
    application.

## Understanding the Data

**Dataset:** Wisconsin Diagnostic Breast Cancer (WDBC)

The dataset contains numerical measurements derived from digitised
images of fine needle aspirates (FNA) of breast masses.

These measurements describe characteristics of cell nuclei, including:

-   Radius
-   Texture
-   Perimeter
-   Area
-   Smoothness
-   Compactness
-   Concavity
-   Symmetry
-   Fractal dimension

The classification target consists of two categories:

  Class           Meaning
  --------------- ---------------
  Benign (B)      Non-malignant
  Malignant (M)   Malignant

The dataset provides the foundation for developing and evaluating the
classification models.

## From Data to Prediction

The project follows a structured machine learning workflow:

**01 --- Data Preparation**

Loading and preparing the diagnostic dataset for analysis.

**02 --- Preprocessing**

Applying appropriate preprocessing techniques, including feature
scaling.

**03 --- Model Development**

Training supervised classification algorithms using the prepared data.

**04 --- Model Evaluation**

Assessing predictive performance using classification evaluation
techniques.

**05 --- Model Selection**

Identifying a suitable model based on the reported evaluation results.

**06 --- Application Development**

Integrating the trained model and fitted scaler into a Streamlit
application.

## The Predictive Model

The project explores supervised classification, with **Support Vector
Machine (SVM)** as the selected model.

SVM is a classification algorithm that identifies decision boundaries
between observations belonging to different classes.

The selected model achieved approximately **98% accuracy in the reported
evaluation**.

However, accuracy alone does not fully describe classification
performance. Measures such as sensitivity, specificity, precision,
recall, F1-score and confusion matrix analysis provide additional
perspectives, particularly when the consequences of classification
errors differ.

## Exploring the Application

The Streamlit application translates the trained model into an
interactive experience.

Its functionality includes:

-   **Input and prediction:** Enter diagnostic measurements and generate
    a model prediction.
-   **Automated preprocessing:** Apply the fitted scaler to input
    features.
-   **Classification output:** Display a benign or malignant prediction.
-   **Data exploration:** View visual summaries of diagnostic
    measurements.
-   **Feature distributions:** Explore feature distributions through
    histogram visualisations.

**[Open the Breast Cancer Prediction
System](https://missprecb-breast-cancer-prediction.streamlit.app/)**

## Technology Stack

  Tool           Role in the Project
  -------------- ------------------------------------
  Python         Programming and model development
  Pandas         Data preparation and manipulation
  NumPy          Numerical operations
  Scikit-learn   Machine learning and preprocessing
  Streamlit      Interactive application
  Matplotlib     Data visualisation
  Seaborn        Statistical visualisation

*Dependencies should be verified against the repository's actual
implementation.*

## Repository Structure

``` text
Breast-Cancer-Prediction-System/
│
├── app.py
├── breast_cancer_prediction.py
├── breast_cancer_model.pkl
├── scaler.pkl
├── requirements.txt
├── Breast_Cancer_Prediction_Guide.md
└── README.md
```

The repository brings together the application, model development
script, saved model artefacts, dependencies and project documentation.
The structure above should be reconciled with the actual deployment
branch.

## Run Locally

### Requirements

-   Python
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/MissPrecB/Breast-Cancer-Prediction-System.git
```

### 2. Navigate to the project

``` bash
cd Breast-Cancer-Prediction-System
```

### 3. Create a virtual environment

``` bash
python -m venv venv
```

### 4. Activate the environment

**Windows**

``` bash
venv\Scripts\activate
```

**macOS / Linux**

``` bash
source venv/bin/activate
```

### 5. Install dependencies

``` bash
pip install -r requirements.txt
```

### 6. Run the application

``` bash
streamlit run app.py
```

## Considerations and Limitations

This project is an educational machine learning application, not a
clinically validated diagnostic system.

Predictions reflect patterns learned from the dataset used in model
development. They should not be interpreted as medical conclusions or
used to guide treatment decisions.

Further independent validation, assessment of model generalisation,
clinical evaluation and investigation of potential bias would be
necessary before considering any real-world clinical application.

## Where the Work Could Go Next

Potential areas for further development include:

-   More comprehensive model comparison and hyperparameter optimisation.
-   Evaluation using additional classification metrics.
-   Explainable machine learning to examine the factors influencing
    predictions.
-   Independent validation to investigate model generalisation.
-   Improved application usability and automated testing.
-   More robust model monitoring and deployment practices.

## About the Author

**Precious Bobie Ansah**

*Statistician \| Data & Risk Analytics*

Interested in the space where statistical thinking, technology and
practical decision-making meet.

I am particularly interested in using data to investigate questions,
understand patterns and develop analytical solutions to practical
problems.

[GitHub](https://github.com/MissPrecB) ·
[LinkedIn](https://www.linkedin.com/in/missprecb/)

------------------------------------------------------------------------

*An exploration of how statistical methods and machine learning can
translate data into predictive insight.*
