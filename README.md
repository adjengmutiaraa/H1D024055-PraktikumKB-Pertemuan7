# README - Praktikum KB Pertemuan 7  
## Implementasi Jaringan Syaraf Tiruan (JST) Menggunakan TensorFlow dan Keras pada Dataset Iris

Project ini merupakan implementasi **Jaringan Syaraf Tiruan (JST)** menggunakan library TensorFlow dan Keras untuk melakukan klasifikasi spesies bunga Iris berdasarkan karakteristik morfologinya.

Dataset yang digunakan adalah **Iris Dataset** yang terdiri dari 150 data bunga dengan 4 fitur:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target klasifikasi terdiri dari 3 kelas:
- Iris Setosa
- Iris Versicolor
- Iris Virginica


---

## Teknologi yang Digunakan
- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Seaborn

---

## Struktur Model JST
Arsitektur model neural network yang digunakan:

Input Layer:
- 4 neuron (sesuai jumlah fitur)

Hidden Layer:
- Dense 1000 neuron → ReLU
- Dense 500 neuron → ReLU
- Dense 300 neuron → ReLU

Output Layer:
- 3 neuron → Softmax

---

## Instalasi Library

Install dependency:

```bash
pip install tensorflow pandas numpy matplotlib scikit-learn seaborn
```

---


## Visualisasi yang Dihasilkan
- Grafik Accuracy Training & Validation
- Grafik Loss Training & Validation
- Confusion Matrix

---

## Dataset
Dataset Iris diperoleh dari UCI Machine Learning Repository:

https://archive.ics.uci.edu/ml/datasets/iris