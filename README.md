**Breast Cancer Classification using SVM**

This project implements a **Support Vector Machine (SVM)** classifier to predict whether a breast tumor is **malignant or benign** using the **Breast Cancer Wisconsin dataset** from `scikit-learn`.

---

**Dataset**
- Source: `sklearn.datasets.load_breast_cancer`
- Samples: 569
- Features: 30 numerical features
- Target:
  - `0` → Malignant
  - `1` → Benign

---

** Model Used**
- **Algorithm:** Support Vector Machine (SVM)
- **Kernel:** Linear
- **Preprocessing:** StandardScaler (feature normalization)

---

** How to Run**
** Clone the repository**
```bash
git clone https://github.com/your-username/breast-cancer-classification-svm.git
cd breast-cancer-classification-svm
2️⃣ Install dependencies
pip install -r requirements.txt
3️⃣ Run the model
python src/svm_classifier.py

