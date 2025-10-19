# 🧠 Human Action Detection using AI

## 📘 Overview

This project focuses on **Human Action Detection** using **Artificial Intelligence (AI)** and **Deep Learning** techniques.
The goal is to automatically recognize and classify different human actions from video frames or images using state-of-the-art **Convolutional Neural Network (CNN)** architectures.

The entire implementation is done in a **Google Colab Notebook (`.ipynb`)**, leveraging powerful **TensorFlow** and **Keras** frameworks.

---

## 🚀 Features

* Data imported directly from **Kaggle** datasets.
* Comprehensive **data preprocessing** and **train-test split**.
* Implementation of CNN-based feature extraction using:

  * `Conv2D`, `BatchNormalization`, `MaxPooling2D`, and `Padding` layers.
* Comparison of multiple **pre-trained models** for performance evaluation:

  * 🧩 VGG16
  * 🧩 VGG19
  * 🧩 ResNet50
  * 🧩 ResNet101
  * 🧩 MobileNet
  * 🧩 DenseNet201
  * 🧩 Xception
  * 🧩 EfficientNetB7
* Visualization of model performance using **matplotlib** and **pandas**.
* Model summaries and plots for analysis and comparison.

---

## 🧰 Technologies Used

| Category      | Tools / Libraries                                                                   |
| ------------- | ----------------------------------------------------------------------------------- |
| Language      | Python                                                                              |
| Environment   | Google Colab                                                                        |
| Frameworks    | TensorFlow, Keras                                                                   |
| Data Analysis | NumPy, Pandas                                                                       |
| Visualization | Matplotlib, Seaborn                                                                 |
| Models        | VGG16, VGG19, ResNet50, ResNet101, MobileNet, DenseNet201, Xception, EfficientNetB7 |

---

## 📂 Project Workflow

1. **Dataset Import**

   * Downloaded from **Kaggle** and imported into Google Colab.

2. **Data Preparation**

   * Data cleaning and preprocessing.
   * Image resizing, normalization, and augmentation.
   * Splitting into training and testing sets.

3. **Model Building**

   * Used CNN layers: `Conv2D`, `BatchNormalization`, `MaxPooling2D`, and `Dropout`.
   * Integrated multiple pre-trained architectures for comparison.

4. **Training and Evaluation**

   * Compiled and trained each model using categorical cross-entropy loss.
   * Evaluated accuracy and loss on test data.

5. **Visualization**

   * Displayed training history, accuracy, and loss curves.
   * Generated confusion matrices and classification reports.
   * Compared performance of all models.

---

## 📊 Results

* Achieved accurate human action classification using advanced CNN architectures.
* Detailed performance summaries and visualizations are included in the notebook.

---

## 📈 Example Outputs

* Model architecture summaries
* Accuracy and loss plots
* Confusion matrix visualizations
* Comparative performance table for all models

---

## 🧪 How to Run

1. Open the `.ipynb` file in **Google Colab**.
2. Make sure the required libraries are installed:

   ```bash
   !pip install tensorflow keras pandas matplotlib seaborn
   ```
3. Connect your notebook to GPU runtime (`Runtime > Change runtime type > GPU`).
4. Run all cells sequentially.
5. Visualize the final plots and performance metrics.

---

## 📁 Dataset

You can download the dataset used in this project from [Kaggle](https://www.kaggle.com/) — search for *Human Action Recognition* or a related dataset.
Make sure to update the dataset path in the notebook before running the code.

---

## 📸 Visualization Samples

Example visualizations include:

* Training vs Validation Accuracy
* Training vs Validation Loss
* Model comparison bar charts
* Sample prediction outputs

---

## 🧩 Future Work

* Extend to real-time video action detection.
* Integrate object detection with action recognition.
* Deploy model as a web app or API.

---

## 🧑‍💻 Author

**Neeharika Naramala**
📧 neeharikanaramala143@gmail.com
🔗 https://github.com/Neeharika026/

---
