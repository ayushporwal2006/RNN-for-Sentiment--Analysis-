# RNN-for-Sentiment--Analysis-

# Sentiment Analysis using RNN

## Overview
This project focuses on building a Sentiment Analysis model using a Recurrent Neural Network (RNN). The goal is to classify textual data into positive or negative sentiment by capturing sequential dependencies in the text.

Sentiment analysis is widely used in areas such as product reviews, customer feedback, and social media monitoring. Since text is sequential in nature, RNNs are well-suited for learning contextual relationships between words.

---

## Objective
The main objective of this project is to:
- Understand how RNN works for sequence data
- Build a deep learning model for sentiment classification
- Train the model on labeled text data
- Evaluate its performance on unseen data

---

## Methodology

### 1. Data Preprocessing
- Cleaned raw text data
- Converted text into numerical format using tokenization
- Created vocabulary of words
- Applied padding to ensure equal sequence length

### 2. Model Building
- Implemented a simple RNN using PyTorch
- Defined input size, hidden size, and number of layers
- Added a fully connected layer for classification

### 3. Training
- Used Binary Cross Entropy as the loss function
- Applied Adam optimizer
- Performed forward pass, backpropagation, and weight updates

### 4. Evaluation
- Observed loss reduction over epochs
- Checked model predictions on sample inputs

---

## Model Architecture
The model consists of:
- Input layer (sequence data)
- RNN layer to capture temporal dependencies
- Fully connected layer
- Sigmoid activation for binary output

---

## Results
- The model successfully learns sentiment patterns
- Training loss decreases over time
- Provides reasonable predictions on unseen text

---

## Key Learnings
- Understanding sequence modeling using RNN
- Importance of preprocessing in NLP tasks
- Handling tensor dimensions in PyTorch
- Training deep learning models effectively

---

## Limitations
- Basic RNN struggles with long-term dependencies
- Performance may not be optimal for complex datasets

---

## Future Scope
- Replace RNN with LSTM or GRU
- Use pretrained embeddings like GloVe or Word2Vec
- Improve accuracy with hyperparameter tuning
- Deploy the model as a web application

---

## Conclusion
This project demonstrates how RNN can be applied to sentiment analysis tasks. It provides a strong foundation for understanding sequence models and can be further extended using advanced architectures for better performance.