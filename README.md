# VulnSeverityPredictor

**Evaluating the Effectiveness of SecureBERT and SMOTE for Vulnerability Severity Prediction on Imbalanced Datasets**

This project explores the use of **domain-specific language models (SecureBERT)** and **data balancing techniques (SMOTE)** to improve the prediction of vulnerability severity levels from CVE descriptions. The work is based on our research accepted at **AAMAS 2025**.

---

## 📌 Abstract
Accurate classification of vulnerability severity is essential for prioritizing cybersecurity measures. However, **imbalanced datasets**—where critical vulnerabilities are underrepresented—pose significant challenges.  
This study investigates the incorporation of **SecureBERT** as a semantic feature extractor and compares it with **TF-IDF** across two classifiers: Random Forest and Logistic Regression.  
We also apply **SMOTE (Synthetic Minority Oversampling Technique)** to enhance recall for minority classes.

**Key findings:**
- **TF-IDF + Random Forest** achieved the best performance (F1-Macro ≈ 75%).  
- **SecureBERT** embeddings showed limited effectiveness in this setting.  
- **SMOTE** improved minority class recall significantly for TF-IDF-based models.  

---

## 🏗️ Project Structure
```
├── Project's Code.ipynb        # Jupyter Notebook with full implementation
├── Evaluating...Dataset.pdf    # Research paper describing the methodology
├── README.md                   # Project documentation (this file)
```

---

## ⚙️ Methodology
1. **Data Preprocessing** – Clean and normalize CVE descriptions.  
2. **Feature Extraction** – Compare:
   - TF-IDF (traditional approach)
   - SecureBERT (domain-specific BERT embeddings)  
3. **Data Balancing** – Apply **SMOTE** to generate synthetic samples for minority classes.  
4. **Model Training** – Train and evaluate:
   - Random Forest  
   - Logistic Regression  
5. **Evaluation Metrics** – Accuracy, Precision, Recall, and F1-score.

---

## 📊 Results
- **TF-IDF + Random Forest**:  
  - Accuracy: ~80%  
  - Macro F1-score: ~75%  
- **SecureBERT-based models**: Underperformed due to dense embeddings and imbalance sensitivity.  
- **SMOTE**: Strong positive impact on TF-IDF models, minimal effect on SecureBERT.

---

## 📦 Dependencies
The project uses the following Python libraries:
- `pandas`, `numpy` – Data preprocessing
- `scikit-learn` – ML models & TF-IDF
- `imbalanced-learn` – SMOTE
- `transformers` – SecureBERT embeddings
- `matplotlib`, `seaborn` – Visualization

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project
Open the notebook:
```bash
jupyter notebook "Project's Code.ipynb"
```

---

## 📚 Reference
This project is based on the paper:  
**“Evaluating the Effectiveness of SecureBERT and SMOTE for Vulnerability Severity Prediction on Imbalanced Datasets”**  
AAMAS 2025, Detroit, Michigan.

---

## ✨ Authors
- **Noam Tarshish** – Ben-Gurion University  
- **Nofar Selouk** – Ben-Gurion University  
- **Kathy Eva Agafonov** – Ben-Gurion University  
- **Elad Duani** – Ben-Gurion University  

---

## 📌 License
This project is licensed under **CC-BY 4.0**, same as the published paper.
