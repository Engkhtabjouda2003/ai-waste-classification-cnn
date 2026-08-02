# ♻️ AI Waste Classification Using CNN

A Computer Vision and Deep Learning project that classifies waste images into two categories:

- Organic Waste
- Recyclable Waste

The project was developed as my final project for the Artificial Intelligence course using Python, TensorFlow, and Keras.

## 📌 Project Background

During the Artificial Intelligence course, I studied several important areas, including Data Analysis, Machine Learning, Deep Learning, Natural Language Processing, and Computer Vision.

I selected Computer Vision for this project because it connects strongly with my interest in Intelligent Systems and Embedded Systems.

My long-term interest is not limited to training AI models in software. I am also interested in integrating these models with cameras, sensors, microcontrollers, and embedded devices to build intelligent systems that can observe their environment and make useful decisions.

This project reflects part of the practical skills I have developed in Artificial Intelligence, image processing, model training, evaluation, and technical documentation.

## 💡 Project Idea

Waste sorting is an important part of recycling, but manual sorting can be slow, costly, and affected by human error.

The idea of this project is to train an Artificial Intelligence model that can analyze a waste image and classify it as either:

- Organic waste, such as food, vegetables, and leaves
- Recyclable waste, such as plastic, paper, and metal

This type of model could later be integrated into a camera-based embedded system or smart recycling machine.

## 🧠 Project Workflow

The project was completed through the following stages:

1. Connecting Google Colab with Google Drive
2. Loading the training and testing images
3. Resizing all images to `64 × 64` pixels
4. Reading images in batches of 32
5. Normalizing pixel values from `0–255` to `0–1`
6. Building a Convolutional Neural Network
7. Training the model for 10 epochs
8. Evaluating the model using unseen test images
9. Visualizing the Accuracy and Loss results

## 🏗️ Model Architecture

The model was built using the Keras Sequential architecture.

### Conv2D Layer

The first layer uses 32 filters to extract visual features such as edges, shapes, colors, and textures from the images.

The ReLU activation function was used to introduce non-linearity and help the model learn more complex patterns.

### MaxPooling2D Layer

The Max Pooling layer reduces the dimensions of the extracted feature maps while preserving the strongest detected features.

This helps reduce computational requirements and simplifies the information passed to the next layers.

### Flatten Layer

The Flatten layer converts the extracted feature maps into a one-dimensional vector that can be processed by the fully connected layers.

### Dense Layers

The model contains:

- A hidden Dense layer with 128 neurons and ReLU activation
- An output Dense layer with two neurons and Softmax activation

The Softmax function produces a probability for each waste category.

## 📊 Model Training and Results

The model was compiled using:

- Adam Optimizer
- Sparse Categorical Crossentropy
- Accuracy Metric

The model was trained for 10 epochs.

During training:

- The accuracy increased gradually
- The loss decreased with each epoch
- Final training accuracy reached approximately `97.27%`
- Test accuracy reached approximately `85.82%`

The test result is important because it measures the model's performance on images that were not used during training.

## 🔬 Research Component

In addition to the practical implementation, I prepared theoretical research about:

- Waste management and automated sorting
- Computer Vision in recycling
- Convolutional Neural Networks
- Feature extraction using Conv2D
- ReLU activation
- Max Pooling
- Flatten and Dense layers
- The role of CNN models in intelligent waste classification

The research also includes an explanation of the methodology and the final practical results.

## 🛠️ Technologies and Skills

- Python
- TensorFlow
- Keras
- Matplotlib
- Google Colab
- Google Drive
- Computer Vision
- Deep Learning
- Convolutional Neural Networks
- Image Preprocessing
- Model Training and Evaluation
- Technical Research and Documentation

## 📁 Dataset

The dataset contains thousands of colored waste images divided into Organic and Recyclable categories.

[Open the Dataset and Project Resources](https://drive.google.com/drive/folders/1SQnvGOkZjPBfwKKtQA7i-V_RmbhHDm4O?usp=drive_link)

## 🎥 Video Presentation

The video includes an explanation of:

- The Artificial Intelligence course areas
- The project idea
- Image preprocessing
- CNN architecture
- Model training
- Accuracy and Loss results
- The connection between AI and Embedded Systems

[Watch the Video Presentation](https://youtu.be/KiVG0rJx_Xo)

## ▶️ How to Run

1. Open the `.ipynb` file using Google Colab.
2. Connect Google Drive.
3. Make sure the dataset contains `TRAIN` and `TEST` folders.
4. Update the dataset path if necessary.
5. Run the notebook cells in order.
6. Train the model.
7. Evaluate the model and view the result graphs.

## 📂 Repository Contents

- Jupyter Notebook
- Theoretical CNN research
- Training results
- Accuracy and Loss graphs
- Dataset link
- Video presentation
- Project README

## 👨‍💻 Author

**Khattab Jouda**  
Computer Engineering and Intelligent Systems Student

My interests include Artificial Intelligence, Embedded Systems, IoT, Computer Vision, and building intelligent solutions that connect software with hardware.

- [GitHub](https://github.com/Engkhtabjouda2003)
- [LinkedIn](https://www.linkedin.com/in/khtab-m-jouda-457702405)
- Gaza, Palestine 🇵🇸

- [GitHub](https://github.com/Engkhtabjouda2003)
- [LinkedIn](https://www.linkedin.com/in/khtab-m-jouda-457702405)
- Gaza, Palestine 🇵🇸
