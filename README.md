# 🖼️ CIFAR-10 Image Classification using CNN

## 📌 Project Overview
This project focuses on image classification using **Convolutional Neural Networks (CNNs)** and Deep Learning.

The CIFAR-10 dataset is used to classify images into 10 different categories. The project explores CNN fundamentals, model training, data augmentation, and transfer learning using MobileNetV2.

## 📂 Dataset
- **Dataset:** CIFAR-10
- **Training Images:** 50,000
- **Testing Images:** 10,000
- **Image Size:** 32 × 32 pixels
- **Color Channels:** 3 (RGB)
- **Classes:** 10

### 🏷️ CIFAR-10 Classes
Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck.

## 🛠️ Technologies Used
- Python
- TensorFlow & Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## 📚 Project Tasks

### 1️⃣ Data Loading & Preprocessing
- Load the CIFAR-10 dataset.
- Visualize sample images.
- Analyze pixel distribution.
- Normalize image pixels.
- Apply one-hot encoding to labels.
- Understand CNN vs ANN.

### 2️⃣ Convolution Fundamentals
- Perform manual convolution.
- Understand VALID and SAME padding.
- Explore the effect of strides.
- Visualize CNN feature maps.

### 3️⃣ CNN Architecture
- Compare MaxPooling and AveragePooling.
- Understand Flatten layers.
- Implement LeNet-5.
- Build a custom CNN baseline.

### 4️⃣ Model Training & Evaluation
- Understand backpropagation in CNNs.
- Compile and train the custom CNN.
- Apply Early Stopping and ReduceLROnPlateau.
- Plot training and validation curves.
- Evaluate using test accuracy and a confusion matrix.
- Visualize misclassified images.

### 5️⃣ Data Augmentation
- Apply ImageDataGenerator transformations.
- Train a CNN with augmented images.
- Use Keras preprocessing layers.
- Compare augmentation methods.

### 6️⃣ Transfer Learning & Fine-Tuning
- Use pretrained MobileNetV2.
- Resize images to 96 × 96.
- Perform feature extraction.
- Fine-tune the top 30 layers.
- Compare model performance.
- Implement a residual connection.

## 🧠 Models Implemented

| Model | Approach |
|---|---|
| LeNet-5 | CNN from scratch |
| Custom CNN | Baseline CNN |
| CNN + ImageDataGenerator | Data augmentation |
| CNN + Keras Layers | Data augmentation |
| MobileNetV2 | Feature extraction |
| MobileNetV2 | Fine-tuning |

## 📊 Evaluation Metrics
Models are evaluated using:
- Training and validation accuracy
- Training and validation loss
- Test accuracy
- Confusion matrix
- Misclassified image visualization
- Model parameter count

A comparison table is created to analyze the performance of all implemented models.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open `DL_PR4A.ipynb` in Jupyter Notebook or Google Colab.
3. Install the required libraries if they are not already available.
4. Run the notebook cells in sequential order.
5. Use a GPU runtime for faster model training, if available.

The CIFAR-10 dataset is downloaded automatically through Keras.

## 🎯 Project Objective
To understand and implement CNN-based image classification, explore different deep learning techniques, and compare models trained from scratch with a pretrained MobileNetV2 model.

## 👨‍💻 Conclusion
This project provides practical experience with image preprocessing, convolution operations, CNN architecture design, model training, data augmentation, transfer learning, and model evaluation using the CIFAR-10 dataset.
