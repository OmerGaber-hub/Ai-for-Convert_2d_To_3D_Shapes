# 📄 Project Abstract

## 📌 General Information

**Project Name:** SharpModel - Novel View Synthesis using Deep Learning
**Project Category:** Computer Vision / Generative AI
**Core Technologies:** Python, PyTorch, CNN, Deep Learning, Computer Vision

---

# 🎯 Project Objective

This project aims to develop a **Computer Vision-based Artificial Intelligence model** capable of performing **Novel View Synthesis**, which means generating new perspectives of objects from unseen camera viewpoints.

The model receives a **2D grayscale image** of an object along with a specific camera position represented by **(X, Y, Z) coordinates**, and generates a synthesized image showing how the object would appear from the requested viewpoint with a resolution of **128×128 pixels**.

The main goal is to enable the model to understand the object's visual features and spatial structure, allowing it to predict realistic views from different camera angles.

---

# 🧠 Model Architecture

The proposed model, named **SharpModel**, was implemented using the **PyTorch deep learning framework**. The architecture consists of three main components:

## 1. Image Encoder (CNN)

A Convolutional Neural Network (CNN) responsible for extracting visual features from the input image.

The encoder consists of multiple layers including:

* Convolutional Layers (**Conv2D**)
* Batch Normalization
* LeakyReLU Activation
* Max Pooling

Its primary function is to learn meaningful visual representations from the input grayscale image.

---

## 2. Camera Coordinate Processor (Camera MLP)

A fully connected neural network (**Multi-Layer Perceptron**) that processes the camera coordinates:

* X-axis
* Y-axis
* Z-axis

The network transforms these coordinates into a mathematical feature representation that describes the desired camera viewpoint.

---

## 3. Image Decoder

The decoder combines:

* Extracted image features from the CNN encoder.
* Camera viewpoint features from the MLP network.

Then, it reconstructs the final generated image using:

* Transposed Convolution Layers (**ConvTranspose2D**)

to produce the desired novel view of the object.

---

# 📉 Hybrid Loss Function

To improve image quality, preserve sharp edges, and avoid blurry generated results, the project uses a hybrid loss function that combines three different metrics:

## 1. L1 Loss

Measures the absolute pixel-level difference between:

* The generated image.
* The target image.

It helps minimize reconstruction errors.

---

## 2. Sobel Edge Loss

Uses Sobel filters to extract object edges and calculate edge differences using Mean Squared Error (**MSE**).

This encourages the model to generate:

* Sharper boundaries.
* More accurate object structures.

---

## 3. SSIM Loss (Structural Similarity Index)

Measures the structural similarity between generated and original images.

It helps preserve:

* Visual quality.
* Image structure.
* Overall appearance consistency.

---

# 📊 Dataset & Training Pipeline

## Synthetic Data Generation

The project uses a custom tool called **ShapeGenerator** to generate synthetic 3D object renderings from different camera viewpoints.

The generated dataset includes variations in:

* Elevation angles.
* Azimuth angles.
* Camera positions.

---

## Online Dataset Pipeline

Instead of storing all generated images beforehand, the project uses an **OnlineDataset (IterableDataset)** approach.

This allows:

* Dynamic sample generation during training.
* Reduced memory consumption.
* More efficient training workflow.

---

## Model Evaluation

The model performance is evaluated using:

### PSNR (Peak Signal-to-Noise Ratio)

A metric used to measure the quality of generated images by comparing the reconstructed view with the ground truth image.

The project also includes performance visualization results, such as:

* Training progress images.
* Generated view comparisons.
* Model improvement analysis during different training stages.

---

# 🛠️ Technologies & Libraries Used

## Deep Learning Framework

**PyTorch**

* `torch`
* `torch.nn`

Used for building, training, and optimizing the neural network model.

---

## Image Quality Evaluation

**pytorch-msssim**

Used specifically for calculating the SSIM loss function.

---

## Interactive AI Interface

**Gradio**

Used to create an interactive web-based interface that allows users to:

* Upload input images.
* Enter camera coordinates.
* Generate new object viewpoints easily.

---

## Image Processing & Visualization

**Matplotlib**

* Plotting training results.
* Visualizing generated images.

**PIL (Python Imaging Library)**

* Image processing and manipulation.

**NumPy**

* Mathematical operations.
* Array and tensor processing.

---

## Development Environment

**Google Colab**

Used as the primary development and training environment, providing GPU acceleration and an efficient workflow for deep learning experiments.

---

# 🚀 Conclusion

The **SharpModel** project demonstrates the application of deep learning techniques in **Novel View Synthesis and Computer Vision**.

By combining CNN-based image encoding, camera coordinate processing, advanced reconstruction methods, and a hybrid loss function, the model is capable of generating new object perspectives while maintaining visual accuracy and structural details.

This project highlights practical experience in:

* Deep Learning Model Design.
* Computer Vision.
* Synthetic Data Generation.
* Image Reconstruction.
* AI Model Evaluation and Deployment.
