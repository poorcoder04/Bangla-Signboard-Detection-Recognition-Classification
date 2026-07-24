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
| Signboard Detection       | mAP        | 98%    |
| Region/Text Detection     | mAP        | 94.6%    |
| Bangla OCR                | Accuracy   | 74.3%    |
| Signboard Classification  | Accuracy   | 81.2%    |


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
