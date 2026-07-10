# 🩺 Diabetic Retinopathy Severity Analysis using Hybrid Digital Image Processing and CNN

> A hybrid Computer Vision framework that combines **Digital Image Processing (DIP)** techniques with **Deep Learning** to automatically analyze retinal fundus images and estimate diabetic retinopathy severity through an interpretable Retinal Damage Index (RDI).

---

## 📌 Overview

Diabetic Retinopathy (DR) is one of the leading causes of vision loss among diabetic patients. Traditional deep learning models often act as black boxes, making clinical interpretation difficult.

This project introduces a **hybrid Digital Image Processing (DIP) and Convolutional Neural Network (CNN)** pipeline that enhances lesion detection, improves interpretability, and provides continuous severity estimation using a novel **Retinal Damage Index (RDI)**.

The framework combines classical image processing with deep learning to assist clinicians in early diagnosis and data-driven decision making.

---

## ✨ Features

- Automated Diabetic Retinopathy severity analysis
- Hybrid Digital Image Processing + CNN pipeline
- Contrast enhancement using CLAHE
- Blood vessel and lesion extraction
- Morphological image processing
- Retinal Damage Index (RDI) computation
- Continuous disease severity estimation
- Explainable AI approach for medical image analysis
- Visualization of processed retinal images

---

## 🛠️ Tech Stack

- Python
- OpenCV
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab
- Jupyter Notebook

---

## 🔬 Methodology

### 1. Image Acquisition
- Load retinal fundus images.

### 2. Image Preprocessing
- Image resizing
- Noise reduction
- Contrast enhancement using CLAHE
- Green channel extraction
- Image normalization

### 3. Digital Image Processing
- Morphological operations
- Blood vessel enhancement
- Lesion detection
- Feature extraction

### 4. Deep Learning
- CNN-based retinal image classification
- Feature refinement
- Severity prediction

### 5. Retinal Damage Index (RDI)
A novel scoring mechanism designed to quantify retinal damage using lesion characteristics, enabling interpretable and continuous severity estimation.

---

## 📊 Workflow

```text
Retinal Fundus Image
          │
          ▼
 Image Preprocessing
          │
          ▼
 Digital Image Processing
          │
          ▼
 Lesion Detection & Feature Extraction
          │
          ▼
 CNN-Based Analysis
          │
          ▼
 Retinal Damage Index (RDI)
          │
          ▼
 Severity Prediction
```

---

## 📈 Applications

- Early Diabetic Retinopathy Screening
- Clinical Decision Support
- Computer-Aided Diagnosis (CAD)
- Medical Image Analysis
- Explainable AI in Healthcare

---

## 🚀 Future Improvements

- Integration with Vision Transformers (ViTs)
- Multi-class severity grading
- Attention-based deep learning models
- Deployment as a web application
- Clinical validation on larger datasets
- Integration with Electronic Health Records (EHR)

---

## 📚 Research Contribution

This project proposes a **hybrid explainable AI framework** by combining Digital Image Processing with Convolutional Neural Networks and introducing the **Retinal Damage Index (RDI)** for interpretable disease severity estimation.

The objective is to bridge the gap between traditional image processing and modern deep learning for transparent and reliable medical diagnosis.

---

## 📂 Repository Structure

```
├── Dataset/
├── Images/
├── Notebooks/
├── Results/
├── README.md
└── requirements.txt
```

---

## 👨‍💻 Author

**Kajjayam Tarun Adithya Koteswararao**

B.Tech Computer Science Engineering  
SRM University AP

GitHub: https://github.com/Kajjayamadithya

---

## ⭐ If you found this project useful, consider giving it a Star!
