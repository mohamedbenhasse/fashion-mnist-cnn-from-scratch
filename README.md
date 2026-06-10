# Fashion-MNIST CNN from Scratch with PyTorch

## Overview

This project implements a Convolutional Neural Network CNN from scratch using PyTorch for Fashion-MNIST image classification.

The goal of the project is not only to achieve good accuracy, but also to test how the model behaves under different deep learning conditions such as activation functions, training data size, and learning rate changes.

## Dataset

The project uses the Fashion-MNIST dataset, which contains 28x28 grayscale images of clothing items from 10 different classes.

The task is supervised multi-class image classification.

## Model Architecture

The CNN architecture used in this project:

- Conv2D layer with 32 filters
- Activation function: ReLU or Tanh
- MaxPooling layer
- Conv2D layer with 64 filters
- Activation function: ReLU or Tanh
- MaxPooling layer
- Fully connected layer with 128 units
- Output layer with 10 classes

## Experiments

Three main experiments were conducted:

1. Activation function comparison: ReLU vs Tanh
2. Training data size sensitivity: 100%, 25%, 10%, and 5%
3. Learning rate sensitivity: 1e-2, 1e-3, and 1e-4

## Results

### Activation Function Comparison

| Activation | Test Accuracy |
|---|---:|
| ReLU | 91.52% |
| Tanh | 91.83% |

Tanh achieved slightly higher accuracy under the short training setup used in this experiment.

### Training Data Size Sensitivity

| Training Data Used | Test Accuracy |
|---|---:|
| 100% | 91.83% |
| 25% | 87.47% |
| 10% | 86.09% |
| 5% | 83.59% |

The results show that accuracy decreases as the training data is reduced, showing weaker generalization with limited data.

### Learning Rate Sensitivity

| Learning Rate | Test Accuracy |
|---|---:|
| 1e-2 | 79.61% |
| 1e-3 | 91.83% |
| 1e-4 | 87.94% |

The best learning rate was 1e-3. A learning rate that was too large caused unstable optimization, while a smaller learning rate learned more slowly.

## Key Takeaways

- A simple CNN can achieve strong performance on Fashion-MNIST.
- Accuracy alone does not fully explain model behavior.
- Activation functions should be tested instead of assumed.
- Reducing training data lowers generalization performance.
- Learning rate selection has a strong effect on optimization stability.
- AI-generated assumptions should be validated experimentally.

## Files

- `fashion_mnist_cnn_experiments.ipynb`: full Kaggle notebook with implementation and experiments.
- `docs/fashion_mnist_cnn_report.pdf`: full project report.

## Kaggle Notebook

Original Kaggle notebook:

https://www.kaggle.com/code/mohamedbenhassen/simple-cnn-project

## Author

Mohamed Ben Hassen
