# 🚗 Car Insurance Claim Prediction

## 📘 Overview

Insurance companies invest heavily in optimizing their pricing and accurately estimating the likelihood that customers will make a claim.
In this project, **On the Road Car Insurance** requested a model to identify the **single feature** that best predicts whether a customer will make a claim during the policy period.

The dataset (`car_insurance.csv`) contains anonymized customer data, including demographic information, vehicle attributes, and previous claim history.

---

## 🎯 Objective

* Identify the **single most predictive feature** for the `outcome` variable (whether a customer made a claim).
* Evaluate accuracy for each single-feature model.
* Output a DataFrame (`best_feature_df`) containing:

  * `best_feature`: Name of the top-performing feature.
  * `best_accuracy`: Corresponding accuracy score.

---

## 🧰 Tools and Libraries

* Python 3.x
* pandas
* statsmodel
* numpy

---

## 📊 Methodology

1. **Data Loading:** Read and explore `car_insurance.csv`.
2. **Preprocessing:** Handle missing values and encode categorical columns.
3. **Feature Testing:**

   * For each feature (except `id` and `outcome`), train a simple model (e.g., Logistic Regression or Decision Tree).
   * Evaluate accuracy using `train_test_split`.
4. **Result:** Store the best feature and accuracy in a DataFrame called `best_feature_df`.

---

## 🧩 Example Output

| best_feature    | best_accuracy |
| --------------- | ------------- |
| driving_experience | 0.7771     |

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/NeneTheAnalyst/car-insurance-prediction.git
   cd car-insurance-prediction
   ```
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook:

   ```bash
   jupyter notebook notebooks/Modeling Car Insurance Claim Outcomes.ipynb
   ```

---

## 🧠 Future Improvements

* Build a full multi-feature model using feature selection.
* Implement model deployment (e.g., FastAPI or Streamlit).
* Evaluate fairness and interpretability.

---


## 👩🏽‍💻 Author

**Mariam Ohunene Yusuf**
📍 Berlin, Germany
💼 Data Science & Analytics Enthusiast
📧 [[maryamohuneneyusuf@gmail.com](mailto:maryamohuneneyusuf@gmail.com)]
