# Poker Cards Detection Using YOLOv8n

## CSC126 Final Project

**Project Title:** Poker Cards Detection Using YOLOv8n  
**Model:** YOLOv8 Nano (YOLOv8n)  
**Dataset:** Poker Cards Detection – Roboflow Universe  
**Training Epochs:** 30  
**Image Size:** 640 × 640  

## 1. Project Overview

This project focuses on developing an object detection model that identifies and classifies playing cards using the YOLOv8 object detection algorithm.

The model was trained using a customized Poker Cards dataset and tested using a separate test set and new real-world images.

## 2. Dataset Used

**Dataset:** [Poker Cards Detection – Roboflow Universe](https://universe.roboflow.com/roboflow-100/poker-cards-cxcvz/dataset/2)

- Original dataset: 1,285 images
- Number of classes: 53
- Customized dataset: 3,213 images
- Training images: 2,892
- Validation images: 193
- Testing images: 128
- Annotation format: YOLOv8

### Data Augmentation

The dataset was customized using:
- Rotation (-10° to +10°)
- Brightness and saturation adjustments
- Slight blur
- 3× augmentation multiplier

## 3. Model Training

The project used the pretrained YOLOv8n model from Ultralytics.

**Training Configuration:**
- Model: YOLOv8n
- Epochs: 30
- Image size: 640
- Batch size: 16
- Hardware: Google Colab Tesla T4 GPU

## 4. Evaluation Results

The trained model was evaluated using the separate test dataset.

| Metric | Test Result |
|---|---:|
| Precision | 97.9% |
| Recall | 97.1% |
| mAP50 | 99.5% |
| mAP50-95 | 90.6% |
| Inference Speed | 4.7 ms/image |

## 5. Real-World Testing

The trained model was also tested using eight new images that were not part of the training dataset.

The model successfully detected multiple playing cards in some images. However, some cards were misclassified or not detected, showing that the model still has limitations when handling real-world images.

## 6. Repository Contents

```text
CSC126-Poker-Cards-Detection/
│
├── README.md
├── train.py
├── predict.py
│
├── 01_Documentation/
│   └── Project documentation
│
├── 02_Presentation/
│   └── PowerPoint presentation
│
├── 03_Python_Scripts/
│   ├── train.py
│   └── predict.py
│
├── 04_Training_and_Test_Results/
│   ├── Training results
│   ├── Training graphs
│   ├── Confusion matrix
│   └── Test evaluation results
│
└── 05_Real_World_Predictions/
    └── Prediction results
```

## 7. Python Scripts

The repository includes two Python scripts:

- **train.py** – Loads the pretrained YOLOv8n model and trains it using the customized Poker Cards dataset.
- **predict.py** – Loads the trained model and performs object detection on unseen images.

## 8. Tools and Technologies

- Python
- Google Colab
- Ultralytics YOLOv8
- Roboflow
- PyTorch
- OpenCV

## 9. Video Demonstration

**Project Demonstration:** [Paste your YouTube video link here]

## 10. Author

**Jamaya Althea A. Reyes**

CSC126 – Final Project

---

*This project was developed for academic purposes as part of the CSC126 course requirements.*
