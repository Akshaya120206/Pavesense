# PaveSense – Road Damage Detection Using Deep Learning

## Overview

PaveSense is a deep learning-based road damage detection project that identifies and classifies different types of road damage from images.

The system uses object detection models to locate road damage and draw bounding boxes around detected regions. It also generates a prediction report containing the damage type, confidence score, bounding box coordinates, and an illustrative severity level.

The project compares multiple object detection architectures to evaluate their detection performance, model size, and inference speed.

## Objectives

- Detect different types of road damage from images.
- Classify road damage into four categories.
- Compare multiple deep learning object detection models.
- Evaluate models using precision, recall, F1-score, mAP, and FPS.
- Generate visual detection results and prediction reports.

## Damage Categories

The model detects four types of road damage:

| Class ID | Damage Type |
|---|---|
| D00 | Longitudinal Crack |
| D10 | Transverse Crack |
| D20 | Alligator Crack |
| D40 | Pothole |

## Dataset

The project uses the PaveSense Synthetic Dataset with YOLO-format annotations.

Dataset distribution:

| Dataset Split | Images | Labels |
|---|---:|---:|
| Training | 960 | 960 |
| Validation | 120 | 120 |
| Testing | 120 | 120 |
| **Total** | **1,200** | **1,200** |

The dataset contains images and corresponding bounding-box annotations. Label validation was performed to check the YOLO annotation format.

*Note: The dataset ZIP file is not included in this repository.*

## Technologies Used

- **Python** – Programming language
- **PyTorch** – Deep learning framework
- **Ultralytics** – YOLO and RT-DETR model implementation
- **Torchvision** – Faster R-CNN implementation
- **EfficientDet** – EfficientDet-D0 implementation
- **OpenCV / PIL** – Image processing
- **NumPy** – Numerical operations
- **Matplotlib** – Visualization
- **Google Colab** – Model training using GPU

## Models Compared

Four object detection models were implemented and evaluated:

1. **YOLO11n:** A lightweight object detection model designed for fast inference.
2. **Faster R-CNN:** A two-stage object detection architecture.
3. **EfficientDet-D0:** An efficient object detection architecture.
4. **RT-DETR-L:** A real-time detection transformer architecture.

## Model Performance

The following results were obtained from the model comparison performed in the notebook.

| Model | Precision | Recall | F1-Score | mAP@50 | mAP@50:95 | FPS |
|---|---:|---:|---:|---:|---:|---:|
| YOLO11n | 0.9692 | 0.9828 | 0.9760 | 0.9914 | 0.8765 | 77.77 |
| Faster R-CNN | 0.8908 | 1.0000 | 0.9423 | 0.9999 | 0.8060 | 15.38 |
| EfficientDet-D0 | 0.1875 | 0.2384 | 0.2099 | 0.0171 | 0.0054 | 47.30 |
| RT-DETR-L | 0.9884 | 0.9912 | 0.9898 | 0.9952 | 0.9588 | 11.55 |

### Key Findings

- RT-DETR-L achieved the highest overall precision, recall, F1-score, and mAP@50:95 in the comparison.
- YOLO11n provided the fastest inference speed at approximately 77.77 FPS.
- Faster R-CNN achieved a recall of 1.00 in the reported comparison.
- EfficientDet-D0 showed comparatively lower detection performance on this dataset.

Based on the comparison, RT-DETR-L was used for the final prediction workflow.

## How It Works

1. Upload the synthetic road damage dataset.
2. Extract and validate the dataset structure and annotations.
3. Prepare training, validation, and testing datasets.
4. Train and evaluate the four object detection models.
5. Compare their performance using evaluation metrics.
6. Load the trained RT-DETR-L model.
7. Upload a road image for prediction.
8. Generate annotated images and a prediction report.

The prediction report includes:
- Detected damage category
- Confidence score
- Bounding box coordinates
- Illustrative severity level
- Damage summary

**Severity mapping used in the notebook:**

| Damage Type | Illustrative Severity |
|---|---|
| Longitudinal Crack | Minor |
| Transverse Crack | Moderate |
| Alligator Crack | Severe |
| Pothole | Severe |

*Severity levels are illustrative class-based mappings, not measurements of actual road condition.*

## How to Run

The notebook is designed to run in Google Colab.

1. Open the notebook in Google Colab.
2. Upload the PaveSense synthetic dataset ZIP when prompted.
3. Execute the dataset preparation and validation cells.
4. Run the model training and evaluation sections.
5. Mount Google Drive when prompted to access the trained RT-DETR-L weights.
6. Run the final prediction section.
7. Upload road images to obtain detection results.

## Repository Structure

```text
Pavesense/
│
├── README.md
│
└── PaveSense.ipynb
```

The dataset and trained model weights are stored separately and are not included in this repository.

## Future Enhancements

- Integrate real-world road damage datasets.
- Improve detection performance across different road and weather conditions.
- Develop a web-based interface for image uploads and predictions.
- Explore real-time road damage detection using video streams.
- Improve severity estimation using additional road condition information.

## Conclusion

PaveSense demonstrates the application of deep learning and computer vision for automated road damage detection. By comparing four object detection architectures, the project evaluates the trade-offs between detection accuracy, model size, and inference speed.

The comparison identifies RT-DETR-L as the strongest model by mAP@50:95 in the reported experiments, while YOLO11n offers a faster alternative.
