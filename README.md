# Hand Gesture Recognition using YOLOv5 for People with Disability

## Overview
This repository contains the implementation and training code for the YOLOv5 hand gesture recognition model developed for the research paper "Hand Gesture Recognition using YOLOv5 for People with Disability." The project demonstrates how YOLOv5 can be trained on a custom dataset to recognize hand gestures in real time, allowing accessible smart home automation for people with physical disabilities.

## Features
- Real-time gesture recognition using YOLOv5
- Custom dataset built from HaGRID Sample 30k (Kaggle)
- Data augmentation with multiple rotations
- Evaluation metrics: precision, recall, mAP

## Dataset
- **Source:** [HaGRID Sample 30k 384p](https://www.kaggle.com/datasets/innominate817/hagrid-sample-30k-384p)
- **Classes:** like, dislike, palm, rock, one, two
- **Augmentation:** Rotations at 90°, 180°, and 270°
- **Resolution:** 512×512
- **Split:** 80% training / 20% validation

## Model Details
- **Framework:** YOLOv5s
- **Training Environment:** Kaggle (T4x2 GPU)
- **Epochs:** 50  
- **Batch Size:** 16  
- **Learning Rate:** 0.00333 -> 0.00049 

## Results
| Metric | Value |
|---------|-------|
| Precision | 1.0 (at 0.651 confidence) |
| Recall | 0.586 |
| mAP@0.5 | 0.5758 |
| mAP@0.5:0.95 | 0.4498 |

These results show that YOLOv5 achieves high precision and competitive recall, suitable for real-time, safety-critical control tasks.
