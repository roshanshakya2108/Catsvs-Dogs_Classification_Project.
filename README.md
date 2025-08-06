# 🐶 Dogs vs 🐱 Cats Image Classification

This project implements a **Convolutional Neural Network (CNN)** using **TensorFlow** and **Keras** to classify images of dogs and cats. The dataset is sourced from Kaggle.

---

## 📁 Project Structure

The notebook performs the following steps:

1. **Setup Kaggle API** – Configures the Kaggle API to download the dataset.
2. **Download and Extract Data** – Downloads the "Dogs vs. Cats" dataset from Kaggle and extracts the images.
3. **Import Libraries** – Loads required libraries such as TensorFlow, Keras, OpenCV, etc.
4. **Create Data Generators** – Uses `image_dataset_from_directory` to generate training and validation datasets.
5. **Normalize Images** – Preprocesses image pixel values for better model performance.
6. **Build CNN Model** – Constructs a CNN using Conv, MaxPooling, BatchNorm, and Dropout layers.
7. **Compile Model** – Compiles with the **Adam** optimizer and **Binary Crossentropy** loss.
8. **Train Model** – Trains the model with validation.
9. **Visualize Training History** – Plots training/validation accuracy and loss.
10. **Test with Sample Images** – Uses the model to predict new dog/cat images.
11. **Save Model** – Saves the trained model.
12. **Create Classification Function** – Function to classify uploaded images using the trained model.

---

## 🧠 Model Architecture

- **Convolutional Layers** – With ReLU activation + Batch Normalization
- **MaxPooling Layers** – Downsampling
- **Flatten Layer**
- **Dense Layers** – With Dropout for regularization
- **Output Layer** – Sigmoid activation for binary classification

---

## 🔗 Dataset

- [Dogs vs Cats – Kaggle Dataset](https://www.kaggle.com/datasets/salader/dogs-vs-cats)

> Make sure to have a Kaggle account and download the `kaggle.json` file to authenticate.

---

## 🛠️ Requirements

Install the following Python libraries:

## **bash**
pip install tensorflow keras opencv-python numpy matplotlib kaggle

▶️ How to Run
1. Upload your kaggle.json file to Colab.
2. Run the notebook cells sequentially.
3. You can upload your own image and call the classify_image() function like:

'''classify_image('/content/your_image.jpg')

# Results
- Plotted Training Accuracy vs Validation Accuracy and Training Loss vs Validation Loss.
- Demonstrated model performance on sample dog and cat images.
- Achieved good classification accuracy using basic CNN architecture.
