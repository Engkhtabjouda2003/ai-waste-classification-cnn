# ♻️ AI Waste Classification Using CNN

A Computer Vision project that uses a Convolutional Neural Network to classify waste images into two categories:

- Organic Waste
- Recyclable Waste

The project was developed as a final Artificial Intelligence project using Python, TensorFlow, and Keras.

## 📌 Project Idea

The main idea is to train an AI model that can recognize the type of waste from an image.

This type of system can support automated waste sorting and help improve recycling processes.

## 🧠 Model Workflow

The project includes the following steps:

- Loading training and testing images
- Resizing images to `64 × 64`
- Normalizing pixel values from `0–255` to `0–1`
- Extracting image features using `Conv2D`
- Reducing image dimensions using `MaxPooling2D`
- Converting features using `Flatten`
- Classifying images using Dense layers and Softmax
- Training the model for 10 epochs
- Evaluating the model on test images
- Plotting Accuracy and Loss results

## 📊 Results

The model showed clear improvement during training.

- Final Training Accuracy: approximately `97.27%`
- Test Accuracy: approximately `85.82%`
- The Loss value decreased during the training epochs

The difference between training and test accuracy is expected because the test images were not used during model training.

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- Matplotlib
- Google Colab
- Convolutional Neural Networks
- Computer Vision
- Deep Learning

## 📁 Dataset

The dataset contains thousands of waste images divided into Organic and Recyclable categories.

Dataset and project resources:

[Google Drive Folder](https://drive.google.com/drive/folders/1SQnvGOkZjPBfwKKtQA7i-V_RmbhHDm4O?usp=drive_link)

## 🎥 Video Presentation

Watch the project explanation and model demonstration:

[AI Waste Classification Using CNN – Video Presentation](https://youtu.be/KiVG0rJx_Xo)

## ▶️ How to Run

1. Open the `.ipynb` file using Google Colab.
2. Upload or connect the dataset through Google Drive.
3. Update the dataset path if needed.
4. Run the notebook cells in order.
5. Train the model and view the final results.

## 📂 Repository Contents

- Jupyter Notebook file
- Theoretical research about CNN and waste classification
- Training results
- Accuracy and Loss graphs
- Project README

## 👨‍💻 Author

**Khattab Jouda**  
Computer Engineering and Intelligent Systems Student

- [GitHub](https://github.com/Engkhtabjouda2003)
- [LinkedIn](https://www.linkedin.com/in/khtab-m-jouda-457702405)
- Gaza, Palestine 🇵🇸
