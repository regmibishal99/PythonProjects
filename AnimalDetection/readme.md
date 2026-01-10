
# Real-time Wildlife Detection and Alert System

This project implements an automated animal detection system designed for railway tracks to prevent collisions and ensure wildlife safety. It uses the YOLOv8 object detection architecture trained on a specialized wildlife dataset.

## 🚀 Overview

The system is capable of detecting multiple species of animals in real-time. It was developed and trained using:

* **Model**: YOLOv8 (specifically `yolov8n.pt` as the base).
* **Framework**: Ultralytics.
* **Dataset**: Real-time wildlife detection and alert system for railway tracks animal dataset (hosted on Roboflow).
* **Infrastructure**: Google Colab with T4 GPU acceleration.

## 🛠️ Features

* **Species Detection**: Trained to identify 12 different classes of animals.
* **Real-time Ready**: Uses the lightweight YOLOv8 nano model for high-speed inference.
* **Automated Data Pipeline**: Integrates directly with Roboflow for seamless dataset downloading and version control.

## 📋 Prerequisites

The following libraries are required to run the notebook:

```bash
pip install ultralytics roboflow

```

## ⚙️ Installation & Usage

1. **Clone the repository**:
```bash
git clone https://github.com/yourusername/AnimalDetection.git
cd AnimalDetection

```


2. **Dataset Setup**:
The project uses a dataset from Roboflow. You will need your API key to download it.
```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("realtime-wildlife-detection-and-alert-system-for-railway-tracks-animal-dataset").project("animal-detection-9dl1v")
dataset = project.version(1).download("yolov8")

```


3. **Training**:
The model is trained using the following configuration:
```python
from ultralytics import YOLO
model = YOLO('yolov8n.pt')
model.train(data='data.yaml', epochs=10, imgsz=640, batch=16)

```



## 📊 Training Details

* **Image Size**: 640x640
* **Epochs**: 10
* **Batch Size**: 16
* **Hardware**: Tesla T4 GPU

## 📁 Project Structure

* `animaldetection.ipynb`: Main Jupyter notebook containing training and setup code.
* `AnimalDetection/`: Directory where the dataset and training runs are stored.
* `runs/detect/`: Directory containing training results, including weights (`best.pt`) and performance metrics.

## 📝 License

[Specify your license here, e.g., MIT]
