📘 Deep Learning Capstone Project
Course: Deep Learning Architectures and Techniques (ETMMDL274)
👨‍💻 Author Details
Name: Ashish Raj
Roll No: 2501940024
Program: MCA (AI/ML)
Department: SOET
Session: 2025–26
Submitted To: Dr. Shahid Ahmad Wani
🚀 Project Overview

This capstone project focuses on the implementation and analysis of three fundamental deep learning architectures:

Feedforward Neural Network (FNN)
Convolutional Neural Network (CNN)
Long Short-Term Memory (LSTM)

Each model is applied to a different type of dataset to understand its performance and real-world applicability.

🎯 Objective
Design, train, and evaluate deep learning models
Compare performance across different domains:
Tabular Data
Image Data
Sequential Data
Analyze strengths and limitations of each architecture
🧠 Experiments
🔹 1. Feedforward Neural Network (FNN)

📊 Dataset: Breast Cancer / Income Dataset (Tabular Data)

⚙️ Preprocessing:

Handling missing values
Feature scaling using StandardScaler
Train-test split

🏗️ Architecture:

Input Layer
2 Hidden Layers (ReLU activation)
Output Layer (Sigmoid)

📈 Results:

Accuracy: ~90–95%
Smooth decrease in loss
Minimal overfitting observed
👕 2. Convolutional Neural Network (CNN)

📊 Dataset: Fashion-MNIST

⚙️ Preprocessing:

Pixel normalization
Image reshaping
One-hot encoding

🏗️ Architecture:

Convolutional Layers
MaxPooling Layers
Fully Connected Layers

📈 Results:

Accuracy: ~88–92%
Better feature extraction than FNN
Slight overfitting observed
🔁 3. LSTM (Sequence Modeling)

📊 Dataset: Sine Wave (Time Series)

⚙️ Preprocessing:

Sequence creation
Windowing technique

🏗️ Architecture:

LSTM Layers
Dense Output Layer

📈 Results:
Loss decreased steadily
Model successfully learned sequence patterns

🛠️ Implementation Details
Language: Python
Framework: TensorFlow / Keras
Optimizer: Adam
Batch Size: 32
Epochs: 10–15

📊 Results Summary
Model	Task Type	Performance
FNN	Tabular Data	90–95% Accuracy
CNN	Image Classification	88–92% Accuracy
LSTM	Time Series	Low Loss, Good Prediction

📉 Key Observations
FNN works well for structured/tabular data
CNN performs best for image-related tasks
LSTM is ideal for sequential/time-series data
Slight overfitting observed in CNN and FNN
Proper preprocessing significantly improves performance

⚠️ Challenges Faced
Overfitting in deep models
Hyperparameter tuning
Data preprocessing complexity
Model training time
🌍 Real-World Applications
🏥 Healthcare (Disease Prediction)
📈 Finance (Stock Forecasting)
🖼️ Image Recognition
🤖 AI-based Systems

📌 Conclusion

This project successfully demonstrates how different deep learning models perform across various domains:

FNN → Best for tabular data
CNN → Best for image data
LSTM → Best for sequential data

Each model has unique strengths and plays an important role in solving real-world problems.

📚 References
TensorFlow Documentation
Keras API Documentation
UCI Machine Learning Repository
Fashion-MNIST Dataset
⭐ If you like this project

Give it a ⭐ on GitHub and feel free to fork & improve!
