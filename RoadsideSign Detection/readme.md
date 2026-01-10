
# Road Sign Detection System Using YOLOv8

This project implements a real-time object detection system specifically designed to identify various road signs and traffic signals. It leverages the **YOLOv8 (You Only Look Once)** architecture by Ultralytics for high-performance detection and is trained on a custom dataset sourced from Roboflow.

## Features

* **High Accuracy**: Utilizes the pre-trained `yolov8n.pt` (Nano) model as a backbone for transfer learning.
* **Custom Dataset**: Trained on a specialized traffic signal dataset with 7 distinct classes.
* **GPU Accelerated**: Designed to run efficiently on CUDA-enabled environments like Google Colab (Tesla T4).
* **Automated Workflow**: Includes scripts for dataset downloading, model training, and inference.

## Prerequisites

Before running the project, ensure you have the following installed:

* Python 3.10+
* PyTorch with CUDA support
* Ultralytics
* Roboflow Python SDK

## Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/road-sign-detection.git
cd road-sign-detection

```


2. Install the necessary dependencies:
```bash
pip install ultralytics roboflow

```



## Project Structure

```text
.
├── RoadSideDetector/         # Project workspace
│   ├── traffic-signal-7/    # Downloaded dataset and training runs
│   │   ├── train/           # Training images and labels
│   │   ├── valid/           # Validation images and labels
│   │   └── data.yaml        # Dataset configuration
├── Road_Sign_Detection.ipynb # Main development notebook
└── README.md

```

## How to Use

### 1. Dataset Preparation

The project uses a dataset from Roboflow. The notebook automatically handles the download using an API key:

```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("traffic-light-2grkt").project("traffic-signal-blyl9")
dataset = project.version(7).download("yolov8")

```

### 2. Training

The model is trained for 10 epochs with an image size of 640x640:

```python
from ultralytics import YOLO
model = YOLO('yolov8n.pt') 
results = model.train(data='data.yaml', epochs=10, imgsz=640, batch=16)

```

### 3. Inference

To test the model on a new image (`inputsign.jpg`):

```python
from ultralytics import YOLO
model = YOLO('path/to/best.pt')
results = model.predict(source='inputsign.jpg', conf=0.1, save=True)

```

## Results

The training process generates performance metrics (mAP, Precision, Recall) which are saved in the `runs/detect/train/` directory. Detection results on test images are saved to the specified project directory for visual verification.

## Acknowledgments

* [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the detection framework.
* [Roboflow](https://roboflow.com/) for providing the traffic signal dataset.
