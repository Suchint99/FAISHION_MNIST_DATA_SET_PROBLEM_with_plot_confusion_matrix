What This Notebook Does:-

Loads the Fashion MNIST dataset (28×28 grayscale images of clothes).
Classes: T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot.
Builds and trains a Neural Network (using TensorFlow/Keras) to classify images.
Evaluates model performance using accuracy and confusion matrix.

Plots:-
Sample images with predicted labels.
Training vs. validation accuracy/loss.
Confusion Matrix (to see which classes are misclassified).

Typical Output (Expected)

Example training accuracy:-

Epoch 10/10
60000/60000 [==============================] - 3s 50us/step
Training Accuracy: ~0.92
Test Accuracy: ~0.88


Example confusion matrix (simulated for Fashion MNIST):
(Shows how often items like "Shirts" are confused with "T-shirts" etc.)
Example classification samples:
Image: 👕 → Predicted: "Shirt" (Correct)
Image: 👠 → Predicted: "Ankle boot" (Wrong)
