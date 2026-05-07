# Fashion MNIST CNN Classifier

This project contains a Convolutional Neural Network (CNN) solution for classifying Fashion MNIST clothing items using TensorFlow/Keras.

## Project Goal

The goal of this project is to train a CNN model capable of classifying Fashion MNIST clothing images into 10 different categories.

The dataset contains:

* 60,000 training images
* 10,000 test images
* 28×28 grayscale images

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Jupyter Notebook

## Model Architecture

The model includes:

* 2 convolutional layers (`Conv2D`)
* 2 max pooling layers (`MaxPooling2D`)
* `Flatten` layer
* Fully connected (`Dense`) layers
* `Dropout` layer to reduce overfitting
* Softmax output layer for 10 classes

## Data Processing

The notebook performs the following steps:

1. Loads the Fashion MNIST dataset
2. Adds the channel dimension (`28x28x1`)
3. Normalizes pixel values to the range `[0,1]`
4. Converts labels into one-hot encoded format using `to_categorical`

## Model Training

The model is trained using:

* Optimizer: `adam`
* Loss function: `categorical_crossentropy`
* Metric: `accuracy`
* Epochs: `5`
* Batch size: `128`

## Results

The model achieves approximately:

* `0.88 – 0.91` test accuracy

Accuracy is verified in two different ways:

* `model.evaluate()`
* `model.predict()`

## Project Files

* `ex_cnn_simple.ipynb` — main Jupyter Notebook containing the solution

## How to Run

1. Open the notebook in Jupyter Notebook or Google Colab
2. Install the required libraries:

```bash
pip install tensorflow numpy
```

3. Run all notebook cells

## Author

marily77

This project was created for educational purposes.
