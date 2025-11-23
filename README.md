# DeepSentiment-LSTM-Analyzer
A deep learning project that predicts positive or negative sentiment from text using an LSTM (Long Short-Term Memory) model.
This project uses the IMDB Movie Reviews dataset and implements word embeddings, LSTM layers, and custom predictions.

🚀 Features

IMDB dataset (50,000 movie reviews)

Preprocessing: tokenization + padding

Embedding Layer

LSTM-based classification

Predict your own custom text

Beginner-friendly code

High accuracy (85–90%)

📂 Tech Stack

Python

TensorFlow / Keras

NumPy

📊 Model Architecture

Embedding Layer

LSTM Layer (128 units)

Dense Output Layer (Sigmoid)

🧠 Training

Loss: binary_crossentropy

Optimizer: Adam

Epochs: 3

Vocabulary: Top 10,000 words

📈 Evaluation

The model achieves 85–90% accuracy on IMDB test data.

📝 Custom Prediction Example
predict_sentiment("I absolutely loved this movie!")


Output:

Positive 😊

predict_sentiment("This was the worst movie ever made")


Output:

Negative 😠

📦 How to Run

Install TensorFlow

Run the notebook in Google Colab

Train the model

Test sentiment on custom sentences

👨‍💻 Author

Sudhanshu Ranjan Singh

⭐ Contributions

Pull requests are welcome!
