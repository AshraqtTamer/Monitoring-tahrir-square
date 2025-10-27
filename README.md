# 🧠 PixelLib Traffic Instance Segmentation (Mask R-CNN)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Model](https://img.shields.io/badge/Model-Mask--R--CNN-orange.svg)](https://github.com/matterport/Mask_RCNN)
[![Library](https://img.shields.io/badge/Library-PixelLib-green.svg)](https://github.com/ayoolaolafenwa/PixelLib)
[![Dataset](https://img.shields.io/badge/Data-Tahrir%20Square%20Video-blue.svg)](#)
[![GPU](https://img.shields.io/badge/Powered%20by-GPU%20Tesla%20T4-purple.svg)](https://cloud.google.com/compute/docs/gpus)

---

## 🧭 1. Introduction

This repository documents the implementation of **instance segmentation** on a **traffic video from Tahrir Square (Cairo, Egypt)** using **PixelLib**, a Python library built upon **Mask R-CNN** for real-time image and video segmentation.

The project identifies multiple traffic-related objects such as **cars, people, buses, and motorbikes**, applying segmentation masks and bounding boxes frame-by-frame to generate a processed output video.

---

## ⚙️ 2. Setup and Prerequisites

### A. Environment Setup

Install all dependencies in your Python environment:

```bash
pip install pixellib opencv-python numpy pandas
```

Download the **Mask R-CNN COCO pre-trained weights**:

```bash
wget https://github.com/matterport/Mask_RCNN/releases/download/v2.0/mask_rcnn_coco.h5
```

> ⚠️ Ensure that `mask_rcnn_coco.h5` is in the same directory as your notebook or script.

---

### B. Dependencies

| Library        | Purpose                                               |
| -------------- | ----------------------------------------------------- |
| PixelLib       | High-level API for instance and semantic segmentation |
| Mask R-CNN     | Deep learning model for object instance segmentation  |
| OpenCV (`cv2`) | Video reading and saving                              |
| NumPy          | Array operations                                      |
| Pandas         | Optional: data analysis and handling                  |

---

## 🗂️ 3. Dataset / Input Information

The project uses a real-world video dataset showing **traffic at Tahrir Square**.

| Detail      | Value                                                   |
| ----------- | ------------------------------------------------------- |
| Source      | `/kaggle/input/tahrir-square/egyroadmain(students).mp4` |
| Description | Footage of traffic in Cairo, Egypt                      |
| Format      | `.mp4`                                                  |
| Duration    | ~30 seconds                                             |
| Resolution  | 720p                                                    |

---

## 🧠 4. Model Details

The project uses **Mask R-CNN** (pre-trained on COCO) via PixelLib.

| Parameter | Value                    |
| --------- | ------------------------ |
| Model     | `mask_rcnn_coco.h5`      |
| Framework | TensorFlow / Keras       |
| Dataset   | COCO (80 object classes) |
| Type      | Instance Segmentation    |
| Device    | GPU (Tesla T4)           |

---

## 🧩 5. Implementation Workflow

### Example Code

```python
from pixellib.instance import instance_segmentation
import cv2

# Load model
segment_video = instance_segmentation()
segment_video.load_model("mask_rcnn_coco.h5")

# Process video
segment_video.process_video(
    "/kaggle/input/tahrir-square/egyroadmain(students).mp4",
    show_bboxes=True,
    frames_per_second=20,
    output_video_name="TahrirSquare.mp4"
)
```

> The output (`TahrirSquare.mp4`) displays segmented objects with colored masks and bounding boxes.

---

## 📊 6. Output Results

### A. Output Description

* **Input:** Original traffic video
* **Output:** Segmented video showing detected objects (cars, people, buses, etc.)

### B. Example Metrics

| Metric            | Value              |
| ----------------- | ------------------ |
| Frames per Second | 20                 |
| Processed Frames  | ~600               |
| Output Video      | `TahrirSquare.mp4` |

---

## 🚀 7. Next Steps & Future Work

* **Custom Training:** Fine-tune Mask R-CNN on a local traffic dataset.
* **Class Filtering:** Focus on traffic-relevant classes only (vehicles, lights, pedestrians).
* **Model Optimization:** Export to TensorRT or ONNX for faster inference.
* **Tracking:** Integrate with trackers (DeepSORT, ByteTrack) for motion tracking.
* **Edge Deployment:** Run on Jetson Nano or Raspberry Pi for real-time segmentation.

---

## 📁 8. Repository Structure

```text
📦 PixelLib-Traffic-Segmentation
├── input/
│   └── egyroadmain(students).mp4
├── mask_rcnn_coco.h5
├── TahrirSquare.mp4
├── traffic_segmentation.ipynb
├── requirements.txt
└── README.md
```

---

## 🧾 9. Acknowledgements

* [PixelLib](https://github.com/ayoolaolafenwa/PixelLib) by Ayoola Olafenwa
* [Mask R-CNN (Matterport)](https://github.com/matterport/Mask_RCNN)
* [OpenCV](https://opencv.org/)
* [Kaggle](https://www.kaggle.com/) for dataset hosting
