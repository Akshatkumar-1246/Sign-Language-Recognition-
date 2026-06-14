# Sign-Language-Recognition-

## Overview

Built a Sign Language Recognition system that detects hand gestures and predicts the corresponding sign using computer vision and machine learning.
Instead of directly training on images, I used MediaPipe to extract hand landmarks and trained a machine learning model on those features, making the system faster and lightweight.

## Problem

Sign language is an important way of communication for hearing-impaired people, but not everyone understands it.
The goal of this project is to create a system that can recognize hand signs automatically and help bridge this communication gap.

## Approach

- Collected sign gesture images for different classes
- Used MediaPipe Hand Landmarker to detect hands
- Extracted 20 hand landmarks from each image
- Converted landmarks into numerical features
- Trained a Random Forest Classifier for prediction

Workflow:

Image/Webcam Input
→ Hand Detection
→ Landmark Extraction
→ Feature Generation
→ ML Model
→ Sign Prediction

## Model

Used Random Forest Classifier because:
- Works well with landmark data
- Fast prediction
- No feature scaling required
- Suitable for real-time applications

## Results

Training Accuracy: 100%
Testing Accuracy: 99%

The model successfully recognizes different hand gestures with high accuracy.

## Tech Stack

- Python
- OpenCV
- MediaPipe
- Scikit-Learn
- NumPy

## Future Improvements

- Add more gestures
- Add speech output
- Deploy as an application

