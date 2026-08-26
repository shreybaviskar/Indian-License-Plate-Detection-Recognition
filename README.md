# Indian License Plate Detection and Recognition using YOLO11 and Tesseract OCR

An end-to-end computer vision project for detecting Indian vehicle license plates and recognizing their registration numbers from vehicle images.

The project combines **YOLO11n** for license plate detection with **Tesseract OCR** for character recognition.

---

## Project Overview

The system is designed as a two-stage computer vision pipeline:

1. **License Plate Detection**  
   YOLO11n detects the location of a vehicle's license plate.

2. **License Plate Recognition**  
   The detected license plate is cropped and passed through image preprocessing and Tesseract OCR to extract the registration number.

The project also includes:

- Dataset preparation
- Pascal VOC to YOLO annotation conversion
- Train/validation/test splitting
- Annotation validation
- YOLO11n model training
- Object detection evaluation
- OCR integration
- OCR evaluation
- Character-level similarity analysis
- Failure analysis
- CSV result generation

---

## Pipeline

```text
Vehicle Images
      │
      ▼
Pascal VOC XML Annotations
      │
      ▼
XML → YOLO Annotation Conversion
      │
      ▼
70 / 15 / 15 Dataset Split
      │
      ▼
YOLO11n Training
      │
      ▼
License Plate Detection
      │
      ▼
License Plate Crop
      │
      ▼
Image Preprocessing
      │
      ▼
Tesseract OCR
      │
      ▼
Text Cleaning
      │
      ▼
OCR Evaluation
      │
      ▼
Final Results