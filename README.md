# 📊 SVHN Classifiers Comparison
### Intermediate Assignment – Course: Neural Networks & Deep Learning  
**Dataset:** Street View House Numbers (SVHN) – Cropped Digits (`train_32x32.mat`, `test_32x32.mat`)

---

## 🎯 Objective
This project compares the performance of three basic classifiers on the SVHN dataset:

- **K-Nearest Neighbors (KNN)** with **k=1** and **k=3**
- **Nearest Centroid**

The dataset contains real-world images of digits (0–9) extracted from Google Street View photos,  
each resized to **32×32×3 RGB**.

---

## ⚙️ Methodology
1. **Data loading** from `.mat` files (`train_32x32.mat`, `test_32x32.mat`)
2. **Reshaping** images to 1D vectors of 3072 elements (32×32×3)
3. **Normalization** using `StandardScaler` to standardize pixel intensity
4. **Training & Evaluation** of the classifiers:
   - KNN (k=1)
   - KNN (k=3)
   - Nearest Centroid
5. **Performance metrics**: Accuracy and Execution Time
6. **Visualization**: Confusion Matrices and example predictions

---

## 🧪 Results

### 🔹 Subset (10,000 training / 2,000 test samples)

| Model | Accuracy (%) | Time (sec) |
|--------|---------------|------------|
| **KNN (k=1)** | 33.45 | 6.23 |
| **KNN (k=3)** | 35.30 | 4.45 |
| **Nearest Centroid** | 9.05 | 0.47 |

---

### 🔹 Full Dataset (73,257 training / 26,032 test samples)

| Model | Accuracy (%) | Time (sec) |
|--------|---------------|------------|
| **KNN (k=1)** | 42.86 | 478.71 |
| **KNN (k=3)** | 44.52 | 482.36 |
| **Nearest Centroid** | 10.24 | 4.45 |

---

## 📈 Conclusions

- **KNN (k=3)** achieved the **highest accuracy** in both dataset scales.  
  Using three neighbors improves stability through majority voting.  
- **KNN (k=1)** performed slightly worse, as it relies on a single neighbor —  
  very sensitive to noisy samples.  
- **Nearest Centroid** showed a **very low accuracy**,  
  since a single centroid cannot represent the large intra-class variation in SVHN images.  
- However, **Nearest Centroid** completed **~100× faster**,  
  making it useful when computational speed is more critical than precision.

---

## 🧠 Technical Summary

| Method | Time Complexity | Strength | Weakness |
|---------|----------------|-----------|-----------|
| **KNN (k=1,3)** | O(N_train × N_test × D) | High accuracy | Very slow |
| **Nearest Centroid** | O(K × D × N_test) | Extremely fast | Poor accuracy |

---

## 🖼️ Visualizations
- **Confusion Matrices** for each classifier  
- **Example Predictions**: Real vs Predicted digits

![Example Confusion Matrix](https://upload.wikimedia.org/wikipedia/commons/2/2b/Confusion_matrix.png)

---

## 🚀 Run on Google Colab

You can open the notebook directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iliasmix/AIstuff/blob/main/SVHN_KNN_Comparison.ipynb)

---

## 🧾 Libraries Used

- `numpy`  
- `scipy.io`  
- `scikit-learn`  
- `pandas`  
- `matplotlib`

---

## 📚 Dataset Source
**SVHN – Street View House Numbers Dataset**  
http://ufldl.stanford.edu/housenumbers/
