# Automatic Bangla Signboard Detection and Classification

An end-to-end computer vision pipeline for detecting Bangla signboards from images and classifying them into predefined categories based on their visual content and recognized text.

This project is part of my undergraduate thesis research on **Automatic Bangla Signboard Detection and Classification Based on Keyword Recognition**.

## Overview

Bangla signboards contain valuable information about businesses, services, and public places. However, automatically understanding and classifying these signboards is challenging because of variations in fonts, image quality, lighting conditions, signboard layouts, and the complexity of Bangla text.

This project develops a complete computer vision pipeline that processes an input image and produces a classified signboard as the final output.

## Research Pipeline

```mermaid
graph TD
    A[Input Image] --> B[Signboard Detection]
    B -->|YOLO| C[Cropped Signboard]
    C --> D[Text/Region Detection]
    D --> E[Bangla Text Recognition]
    E --> F[Keyword Recognition]
    F --> G[Signboard Classification]
    G --> H[Classified Signboard]
```

## Key Features

- Detects signboards from input images
- Uses YOLO-based object detection
- Processes cropped signboard regions
- Recognizes relevant Bangla text and keywords
- Classifies signboards into predefined categories
- Uses a custom dataset created for this research
- Provides an end-to-end research pipeline from image input to final classification

## Dataset

A custom dataset was created and prepared for this research project.  
The dataset includes images of Bangla signboards collected for training and evaluating the detection and classification pipeline.

### Dataset Preparation

The dataset preparation process includes:
- Image collection
- Data cleaning
- Annotation
- Image augmentation
- Train-validation-test splitting
- Model-specific preprocessing

> **Note**: The complete dataset is not included in this repository because of its size and research/distribution considerations.

## Technologies and Tools

- Python
- YOLO
- OpenCV
- Deep Learning
- Computer Vision
- Bangla OCR
- Custom Dataset
- Jupyter Notebook

## Project Structure

```
bangla-signboard-detection-classification/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── data_exploration.ipynb
│   └── model_evaluation.ipynb
│
├── src/
│   ├── detection/
│   │   └── detect_signboard.py
│   │
│   ├── ocr/
│   │   └── bangla_ocr.py
│   │
│   └── classification/
│       └── classify_signboard.py
│
├── training/
│   ├── train_detection.py
│   └── train_classification.py
│
├── models/
│   └── README.md
│
├── results/
│   ├── sample_predictions/
│   └── evaluation_results.md
│
└── thesis/
    └── thesis_paper.pdf
```

## How the System Works

1. **Input Image**  
   The system receives an image containing one or more signboards.

2. **Signboard Detection**  
   A YOLO-based object detection model identifies the signboard region in the image.

3. **Signboard Cropping**  
   The detected signboard is cropped from the original image for further processing.

4. **Text and Region Processing**  
   Relevant regions of the signboard are processed to identify text areas and other important visual information.

5. **Bangla Text Recognition**  
   The Bangla text present on the signboard is recognized using the project's OCR pipeline.

6. **Keyword Recognition**  
   Important keywords are extracted from the recognized text.

   **Example**:
   ```
   Recognized Text
         │
         ▼
   Keyword Detection
         │
         ▼
   "ফার্মেসি" / "Pharmacy"
         │
         ▼
   Relevant Category
   ```

7. **Signboard Classification**  
   Based on the recognized keywords and visual information, the system assigns the signboard to a predefined category.

## Model

The project uses **YOLO**-based object detection models for signboard and relevant region detection.

- **Model**: YOLO
- **Task**: Object Detection
- **Dataset**: Custom Bangla Signboard Dataset

## Results

| Task                      | Metric     | Result |
|---------------------------|------------|--------|
| Signboard Detection       | mAP        | XX%    |
| Region/Text Detection     | mAP        | XX%    |
| Bangla OCR                | Accuracy   | XX%    |
| Signboard Classification  | Accuracy   | XX%    |

## Sample Results

Add sample prediction images to: `results/sample_predictions/`

**Example**:
```
results/
└── sample_predictions/
    ├── detection_result_1.jpg
    ├── detection_result_2.jpg
    └── classification_result_1.jpg
```

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
pip install -r requirements.txt
```

## Usage

```bash
# Run the detection pipeline
python src/detection/detect_signboard.py

# Run the OCR pipeline
python src/ocr/bangla_ocr.py

# Run the classification pipeline
python src/classification/classify_signboard.py
```

> Update these commands according to the actual entry points in your project.

## Research Contributions

This research focuses on developing an automated pipeline for understanding Bangla signboards through a combination of:
- Object detection
- Bangla text recognition
- Keyword-based analysis
- Signboard classification

The complete pipeline transforms an input image into a meaningful classified signboard category.

## Future Work

Potential future improvements include:
- Improving Bangla OCR accuracy
- Supporting more signboard categories
- Expanding the dataset
- Improving robustness to low-quality images
- Supporting real-time signboard classification
- Deploying the system as a web or mobile application

## Thesis

This repository contains the implementation and experimental code for my undergraduate thesis.

**Thesis Title**: Automatic Bangla Signboard Detection and Classification Based on Keyword Recognition

**Author**: Rakibul Hasan  
**Department**: Computer Science and Engineering  
**University**: Chittagong University of Engineering & Technology (CUET)

## License

This project is intended primarily for academic and research purposes.  
Add an appropriate license here if you plan to make the code