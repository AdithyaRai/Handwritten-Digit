# Image Classification with a Convolutional Neural Network (CNN)

## Project Description
This project implements an image classification task using a Convolutional Neural Network (CNN) built with TensorFlow and Keras. The goal is to classify images based on a loaded dataset, performing data preparation, model training, and evaluation.

The notebook covers the following steps:
1.  **Data Loading**: Loading image and label data from `.npy` files.
2.  **Data Splitting**: Dividing the data into training, validation, and test sets.
3.  **Model Definition**: Defining a sequential CNN model architecture.
4.  **Model Compilation**: Configuring the model with an optimizer, loss function, and metrics.
5.  **Model Training**: Training the CNN on the prepared training and validation data.
6.  **Model Evaluation**: Evaluating the trained model's performance on unseen test data.
7.  **Results Visualization**: Plotting training and validation accuracy and loss over epochs.

## Dataset
The project uses image and label data stored in NumPy `.npy` files. These files are assumed to contain numerical representations of images and their corresponding class labels.

*   `train_val_images.npy`: Images for training and validation.
*   `train_val_labels.npy`: Labels for training and validation images.
*   `test_images.npy`: Images for final model evaluation.
*   `test_labels.npy`: Labels for test images.

### Data Preparation Steps:
*   The `train_val` data is further split into 90% for training and 10% for validation.
*   Images are reshaped to include a channel dimension (e.g., from `(height, width)` to `(height, width, 1)` for grayscale images) to fit the CNN input requirements.
*   Image pixel values are rescaled to a range of 0-1 within the model's first layer.

## Model Architecture
The CNN model is a `Sequential` Keras model consisting of:
*   `Rescaling`: Normalizes pixel values to [0, 1].
*   `Conv2D` layers: Three convolutional layers with ReLU activation for feature extraction.
*   `MaxPooling2D` layers: Two max-pooling layers for downsampling.
*   `Flatten`: Flattens the output of convolutional layers for input to dense layers.
*   `Dense` layers: Two fully connected layers, with the final layer using `softmax` activation for multi-class classification.

## Training and Evaluation
*   **Optimizer**: Adam
*   **Loss Function**: `sparse_categorical_crossentropy` (suitable for integer labels when classes are mutually exclusive).
*   **Metrics**: Accuracy
*   **Epochs**: The model is trained for 10 epochs.

### Current Results:
*   **Final Test Accuracy**: 99.05%
*   **Final Test Loss**: 0.0415

## Usage
To run this project:
1.  Ensure you have the necessary `.npy` data files (`train_images.npy`, `train_labels.npy`, `test_images.npy`, `test_labels.npy`) in the `/content/` directory or update the paths in the first code cell.
2.  Install the required libraries (TensorFlow, NumPy, Matplotlib) if you don't have them already.
3.  Execute each cell sequentially in the notebook.

## Dependencies
*   `numpy`
*   `tensorflow`
*   `matplotlib`
