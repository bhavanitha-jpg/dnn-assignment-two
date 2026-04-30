# Plant Disease Detection using Transfer Learning

This repository contains the implementation for the Deep Neural Networks Assignment II (KPRIET). It utilizes Transfer Learning on a pre-trained ResNet-18 model to classify plant diseases using a subset of the PlantVillage dataset.

## Features Implemented
* **Transfer Learning:** Utilizes PyTorch's `torchvision.models` (ResNet-18).
* **Layer Freezing:** The base convolutional layers are frozen to act as fixed feature extractors.
* **Custom Classifier Head:** Includes Dropout regularization to prevent overfitting.
* **Optimization:** Implements Adam optimizer with Weight Decay (L2 Regularization).
* **Data Augmentation:** Applies random resized crops and horizontal flips during training.

## Setup & Execution
1. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
