
# Predicting Heart Disease Risk with Hadoop and Spark  
*A Comparative Study of Tree-Based Models*

## 📌 Overview
This project presents a **distributed machine learning framework** for predicting **heart disease risk** using large-scale electronic health records (EHR). Built on the **Hadoop ecosystem** and powered by **Apache Spark**, the system efficiently processes clinical data from the **MIMIC-III demo dataset** and applies tree-based machine learning models for predictive analytics.

The study compares **Decision Tree**, **Random Forest**, and **Gradient Boosted Tree (GBT)** models using Spark MLlib, highlighting the effectiveness of boosting techniques in healthcare analytics.

---

## 🎯 Objectives
- Predict heart disease risk using large-scale EHR data  
- Leverage Hadoop and Spark for scalable, fault-tolerant processing  
- Compare tree-based machine learning models  
- Demonstrate the feasibility of distributed ML in healthcare decision support  

---

## 🧠 Methodology
### 1. Dataset
- **MIMIC-III Demo Dataset**
- De-identified ICU patient records
- Structured clinical data (admissions, vitals, labs, diagnoses)

### 2. Big Data Infrastructure
- **HDFS** for distributed storage
- **Apache Hive** for SQL-based data querying
- **Apache Spark** for in-memory distributed processing

### 3. Data Preprocessing
- Missing value imputation (mean/median)
- Removal of high-missingness features (>30%)
- One-hot encoding for categorical variables
- Z-score normalization for numerical features
- Temporal aggregation of vitals and lab results

### 4. Feature Engineering
- Demographics: age, gender
- Vital signs: heart rate, blood pressure
- Lab results: cholesterol, glucose
- Comorbidities and ICD-9 diagnosis codes
- Derived features (BMI estimates, variability metrics)

### 5. Models (Spark MLlib)
- Decision Tree
- Random Forest (100 trees)
- Gradient Boosted Tree (50 iterations, learning rate = 0.1)

### 6. Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

---

## 📊 Results
### Model Accuracy Comparison
| Model | Accuracy |
|------|----------|
| Decision Tree | 70% |
| Random Forest | 67% |
| Gradient Boosted Tree | **71%** |

- **GBT achieved the best overall performance**
- Decision Tree provided strong interpretability
- Random Forest showed slight overfitting on training data

### ⏱ Execution Time (Spark Cluster)
- Decision Tree: ~2 minutes  
- Random Forest: ~5–6 minutes  
- GBT: ~4 minutes  

---

## 📈 Visual Analysis
- Admission type distribution  
- Patient age and gender distribution  
- Mortality rate by age group  
- Model structure visualizations (DT, RF, GBT)  

---

## 🛠️ Tech Stack
- **Apache Hadoop (HDFS)**
- **Apache Spark**
- Spark MLlib
- Apache Hive
- Python
- Spark SQL

---

## 📁 Project Structure
```

├── data/
│   └── mimic_demo/
├── hive/
│   └── queries.sql
├── spark/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── train_dt.py
│   ├── train_rf.py
│   └── train_gbt.py
├── results/
│   └── figures/
├── README.md
└── requirements.txt

````

---

## 🚀 How to Run
```bash
# Start Hadoop and Spark services
start-dfs.sh
start-yarn.sh
spark-shell

# Submit Spark job
spark-submit train_gbt.py
````

---

## 🔮 Future Work

* Expand to full MIMIC-III dataset
* Integrate deep learning models
* Deploy on cloud platforms (AWS / Azure)
* Enable real-time streaming with Spark Streaming or Flink
* Extend to mortality and length-of-stay prediction

---

## 📚 References

* MIMIC-III Clinical Database
* Apache Hadoop & Apache Spark Documentation
* Spark MLlib Machine Learning Library

---

## 👤 Author

**Muhammad Ibraheem**
*Big Data Analytics | Machine Learning | Healthcare Systems*

