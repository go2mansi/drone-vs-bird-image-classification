# Drone vs Bird Image Classification

## Project Overview
This project focuses on classifying images into two categories: **Birds** and **Drones**, using deep learning techniques.

The project compares a Multi-Layer Perceptron (MLP) and a Convolutional Neural Network (CNN).

## Dataset
- Dataset: [Drone vs Bird Detection – Roboflow Universe](https://universe.roboflow.com/drone-detection-project/drone-vs-bird-detection/dataset/5)
- Classes: Birds and Drones
- Selected images: 500 Birds + 500 Drones
- Train-test split: 80:20

## Preprocessing
1. Read YOLO bounding-box annotations.
2. Crop objects from images.
3. Convert images to grayscale.
4. Resize images to 32 × 32 pixels.
5. Normalize pixel values between 0 and 1.
6. Split data into training and testing sets.

## Models Used

### 1. Multi-Layer Perceptron (MLP)
- Input: 1024 features
- Hidden layer: 128 neurons
- Output: 2 classes
- Parameters: 131,458

### 2. Convolutional Neural Network (CNN)
- Convolutional layer
- ReLU activation
- Max pooling
- Fully connected output layer
- Parameters: 8,354

## Experiments
- MLP vs CNN performance comparison
- Regularization: No regularization, L2, and Dropout
- Loss function comparison: Cross-Entropy vs Mean Squared Error
- Confusion matrix and misclassified image analysis

## Technologies Used
- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Project Structure
```text
drone-vs-bird-image-classification/
├── notebooks/
├── results/
├── images/
└── README.md
```

## Results
The MLP achieved **70.5% test accuracy**.

Other model results are available in the CSV files inside the `results/` directory.

## Author
Mansi Rajput