<div align="center">

#  Building Segmentation using Deep Learning

### Pixel-Level Building Extraction from Satellite Imagery using a Custom ResUNet Architecture

[![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)]()
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red?style=for-the-badge&logo=pytorch)]()
[![Computer Vision](https://img.shields.io/badge/Computer-Vision-green?style=for-the-badge)]()
[![Semantic Segmentation](https://img.shields.io/badge/Semantic-Segmentation-orange?style=for-the-badge)]()

</div>

---

#  Overview

Satellite imagery contains enormous amounts of information, but manually identifying every building is slow, expensive and difficult to scale.

This project uses **Deep Learning-based Semantic Segmentation** to automatically detect **building footprints at the pixel level** from aerial imagery.

Instead of predicting whether an image contains buildings, the model predicts **every individual building pixel**, producing precise segmentation masks that can be used in real-world GIS and remote sensing applications.

---

#  Project Highlights

- Built a **custom ResUNet architecture** in PyTorch
- Implemented **UNet baseline** for comparison
- Trained on the **Massachusetts Buildings Dataset**
- Automatic checkpoint saving of best performing model
- Complete inference pipeline for unseen satellite images
- Visualization of predictions with overlay masks
- Apple Silicon (MPS) GPU acceleration
- End-to-end semantic segmentation workflow

---

#  Model Architecture

This project compares two segmentation architectures.

| Model | Purpose |
|---------|----------|
| **UNet** | Baseline segmentation network |
| **ResUNet** | Improved architecture using Residual Blocks for better feature learning |

The final model predicts a binary segmentation mask where

⬛ Black → Background

⬜ White → Buildings

---

#  Performance

| Metric | Score |
|---------|---------:|
| Validation IoU | **84.15%** |
| Validation Accuracy | **93.86%** |
| Test IoU | **78.81%** |
| Test Accuracy | **90.61%** |

The model demonstrates strong generalization on unseen satellite imagery while maintaining high pixel-level accuracy.

---

#  Training Progress

<p align="center">
<img src="plots.png" width="900">
</p>

The training curves show:

- Stable convergence
- Consistent improvement in IoU
- Low validation loss
- Good generalization with minimal overfitting

---

#  Prediction Results

## Example 1

<p align="center">
<img src="output.png" width="1000">
</p>

---

## Example 2

<p align="center">
<img src="output2.png" width="1000">
</p>

Each prediction contains:

- Original Satellite Image
- Ground Truth Mask
- Predicted Building Mask
- Overlay Visualization

showing how accurately the model extracts building footprints.

---

#  Tech Stack

| Category | Technologies |
|-----------|--------------|
| Language | Python |
| Framework | PyTorch |
| Computer Vision | OpenCV |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib |
| Augmentation | Albumentations |
| Development | Jupyter Notebook |

---

#  Repository Structure

```
building-segmentation/
│
├── dataset/
│
├── ResUNet_Building_Segmentation.ipynb
│
├── massechusetDATA_UNet_model.ipynb
│
├── best_resunet_model.pth
│
├── best_model_mps.pth
│
├── resunet_complete_checkpoint.pth
│
└── training_history.csv
```

---

#  Getting Started

Clone the repository

```bash
git clone https://github.com/<your-username>/building-segmentation.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebooks

```bash
jupyter notebook
```

Train the model

```
ResUNet_Building_Segmentation.ipynb
```

or

```
massechusetDATA_UNet_model.ipynb
```

---

#  Applications

Building segmentation has numerous real-world applications including:

- Urban Planning
- Smart Cities
- Disaster Response
- Infrastructure Monitoring
- GIS Mapping
- Population Estimation
- Land Use Analysis
- Remote Sensing

---

#  Future Improvements

- DeepLabV3+
- Attention UNet
- Vision Transformers
- Multispectral Satellite Imagery
- Streamlit Web Application
- ONNX Deployment

---

#  Key Learnings

Through this project I gained hands-on experience with:

- Semantic Segmentation
- Computer Vision
- Deep Learning
- PyTorch
- Remote Sensing
- Model Training & Evaluation
- Data Augmentation
- Performance Analysis
- Research-Oriented Machine Learning

---

#  Why This Project?

This project demonstrates an end-to-end deep learning workflow for semantic segmentation—from data preprocessing and model development to evaluation and visualization. Beyond implementing a baseline UNet, I designed and trained a custom ResUNet architecture to improve feature extraction and segmentation quality. It highlights practical experience in computer vision, PyTorch, remote sensing, and building scalable machine learning pipelines.

---

# Author

**Madhav Khaitan**

Computer Science Engineering (AI & ML)

Manipal University Jaipur

GitHub: https://github.com/madhavkhaitan1105

LinkedIn: https://www.linkedin.com/in/madhavkhaitan

E-mail : madhavkhaitan@gmail.com