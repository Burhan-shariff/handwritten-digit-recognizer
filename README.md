# Handwritten Digit Recognizer

A neural network that reads handwritten digits (0 to 9) from 28x28 pixel images.

## Dataset
MNIST handwritten digits (20,000 training and 10,000 test images), included with Google Colab.

## Method
- Loaded each image as 784 pixel values, with the label in the first column
- Scaled pixel values from 0-255 to 0-1
- Trained an MLPClassifier neural network with 64 hidden units
- Tested on 10,000 digits the model had never seen

## Results
- Accuracy: 96.1% on 10,000 unseen test digits
- Most common mistake: predicting 9 for a real 4 (28 times)
- Other common mix-ups: 3 and 8 (14 times), 5 and 6 (13 times)

## What I learned
- Images are just numbers: each 28x28 digit is 784 pixel values
- Scaling pixels to 0-1 helps the model learn faster
- A confusion matrix shows exactly where a model fails, which accuracy alone hides

## Tools
Python, pandas, matplotlib, scikit-learn, Google Colab
