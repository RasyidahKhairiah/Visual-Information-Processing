# 🎓 Visual Information Processing  
### 🧠 Classical Image Processing Pipeline

## 📌 Project Overview

This project is developed for **CDS6334 — Visual Information Processing**.  
It demonstrates a complete **classical image processing pipeline** using fundamental computer vision techniques.

### 🧭 Pipeline Flow

---

## 🧠 Introduction

Real-world images often suffer from:

- 🌑 Low contrast  
- 🌫️ Noise  
- 💡 Poor illumination  

This project applies classical mathematical techniques to enhance and analyze images using a structured 3-stage pipeline:

1. ✨ Image Enhancement  
2. 🔵 Image Filtering  
3. 🟢 Edge Detection  

---

# ✨ Stage 1 — Image Enhancement

<p>
<img src="https://img.shields.io/badge/Stage-1%20Enhancement-ffb703?style=for-the-badge" />
</p>

### 🎯 Objective
Improve brightness and contrast of degraded images.

### 🔧 Techniques Used

#### 🌗 Gamma Correction
- Non-linear brightness adjustment  
- Enhances dark regions while preserving highlights  

#### 📈 Log Transformation
- Expands low-intensity pixel range  
- Improves visibility in dark regions  

### 📊 Results Summary
- Improved contrast distribution  
- Better histogram spread (0–255)  
- Enhanced structural clarity  

---

# 🔵 Stage 2 — Image Filtering

<p>
<img src="https://img.shields.io/badge/Stage-2%20Filtering-219ebc?style=for-the-badge" />
</p>

### 🎯 Objective
Remove noise while preserving image details.

### 🔧 Techniques Used

#### 🌫️ Average Blurring
- Linear smoothing filter  
- Reduces noise but blurs edges  

#### 🧬 Bilateral Filtering
- Edge-preserving smoothing filter  
- Combines spatial + intensity similarity  

### 📊 Comparison

| Method | Noise Reduction | Edge Preservation |
|--------|----------------|------------------|
| Average Blur | ⭐⭐⭐ | ⭐ |
| Bilateral Filter | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

# 🟢 Stage 3 — Edge Detection

<p>
<img src="https://img.shields.io/badge/Stage-3%20Edges-2a9d8f?style=for-the-badge" />
</p>

### 🎯 Objective
Extract meaningful object boundaries.

### 🔧 Techniques Used

#### 📐 Sobel Operator
- Gradient-based detection  
- Produces thick, less refined edges  

#### 🧭 Canny Edge Detector
- Multi-stage algorithm:
  - Gradient computation  
  - Non-maximum suppression  
  - Hysteresis thresholding  

### 📊 Results Summary
- Sobel → noisy, fragmented edges  
- Canny → thin, clean, continuous edges  

---

## 📈 Key Findings

- ✨ Gamma correction improves visibility in dark regions  
- 🔵 Bilateral filtering preserves edges better than average blur  
- 🟢 Canny edge detection produces the most accurate boundaries  

---

## 🧾 Conclusion

This project successfully implements a **complete classical image processing pipeline**.  

It demonstrates how combining:

- Enhancement  
- Filtering  
- Edge detection  

leads to significantly improved image quality and feature extraction.

---

## 🛠️ Tools & Technologies

<p>
<img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python" />
<img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=flat-square&logo=opencv" />
<img src="https://img.shields.io/badge/NumPy-Matrix%20Ops-013243?style=flat-square&logo=numpy" />
<img src="https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=flat-square" />
<img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter" />
</p>

---

## 👩‍💻 Author

<p align="center">
<strong>Rasyidah Khairiah Binti Md Raffae</strong><br>
CDS6334 — Visual Information Processing<br>
Multimedia University (MMU)
</p>

---

## ⭐ Acknowledgements

- OpenCV Documentation  
- Gonzalez & Woods — *Digital Image Processing*  
- Canny (1986) Edge Detection Algorithm  
- Tomasi & Manduchi — Bilateral Filtering  

---
