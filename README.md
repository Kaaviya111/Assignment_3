# Assignment 3: Handwritten Digit Recognition using CNN

This repository contains a Colab notebook for training and evaluating a Convolutional Neural Network (CNN) on the Optical Recognition of Handwritten Digits dataset.

## Features
- End-to-end workflow: Data split, model building, training, and evaluation
- Metrics: Train/test accuracy, confusion matrix, precision, recall
- Visualizations: Loss curves, confusion matrix

## Usage
1. Download/open the notebook in Colab.
2. Run all cells; results and instructions are embedded.

## Model Summary
- Convolutional layers (ReLU activation, 3x3 kernel, 32 and 64 filters)
- Max pooling layer (2x2)
- Dense layer (64 units, ReLU, dropout=0.5)
- Output layer: 10 units (softmax for digit classes)

## Evaluation
- Accuracy, precision, recall, and confusion matrix available in the notebook output.
