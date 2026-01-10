
# Machine Learning & Computer Vision Projects

This repository contains a collection of machine learning and computer vision projects, focusing on deep learning architectures like **CNNs** and **YOLO** for real-time object detection and classification.

---

## 1. Road Sign Detection System

This project implements a high-performance road sign detection system using the **YOLOv8** (You Only Look Once) architecture. It is designed to identify and classify traffic signals in real-time to assist in autonomous driving or driver assistance systems.

### 🌟 Key Features

* **Architecture**: Utilizes the YOLOv8 (Nano) model for an optimal balance between speed and accuracy.
* **Hardware Acceleration**: Developed and optimized for NVIDIA **Tesla T4 GPUs**.
* **Custom Dataset**: Integration with **Roboflow** for automated dataset versioning and management.
* **Transfer Learning**: Fine-tuned on a specialized traffic signal dataset with 7 distinct classes.

### 🛠️ Tech Stack

* **Language**: Python 3.12
* **Framework**: PyTorch
* **Object Detection**: Ultralytics YOLOv8
* **Data Management**: Roboflow SDK
* **Environment**: Google Colab / Jupyter Notebook
