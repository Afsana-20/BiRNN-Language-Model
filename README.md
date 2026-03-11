# News Headline Prediction using Stacked Bidirectional RNN

## Description
This project implements a Language Model using a Stacked Bidirectional 
Recurrent Neural Network (RNN) to predict the next words in news headlines. 
Given a seed phrase like "scientists discover", the model predicts the 
most likely following words based on patterns learned from training headlines.

## Experiment
- Topic   : Language Modelling with Stacked Bidirectional RNN
- Domain  : News Headlines
- Task    : Next-word prediction

## Model Architecture
- Embedding Layer
- Bidirectional LSTM (128 units) — returns sequences
- Dropout (0.3)
- Bidirectional LSTM (64 units)
- Dropout (0.3)
- Dense Layer with Softmax activation

## How It Works
1. News headlines are tokenized into word sequences
2. N-gram sequences are created from each headline
3. The stacked BiLSTM model learns word patterns
4. Given a seed text, the model predicts the next N words

## Sample Output
Input  : scientists discover
Output : scientists discover new species in amazon

Input  : stock market
Output : stock market reaches record high today

Input  : government announces
Output : government announces new economic policy

Input  : space agency
Output : space agency plans mission to mars

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

## How to Run
1. Open the .ipynb file in Google Colab
2. Run all cells in order
3. View predictions and accuracy/loss plots
