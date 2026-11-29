# Deep Learning Models Using PyTorch

## 1. Objective

The objective of this project is to gain hands-on experience in designing, implementing, training, and evaluating different neural network architectures using PyTorch. The project also focuses on data exploration, visualization, and preprocessing techniques for different types of datasets and machine learning tasks.

Four neural network architectures are implemented:

- Deep Neural Network (DNN) for multiclass classification.
- Autoencoder (AE) for anomaly detection.
- Convolutional Neural Network (CNN) for image classification.
- Recurrent Neural Network (RNN) for time-series forecasting.

## 2. Datasets

Three different datasets are selected to investigate the performance of neural networks across different data types and learning tasks.

| Dataset | Model | Application |
|---|---|---|
| CIC-ToN-IoT | DNN and AE | Intrusion classification and anomaly detection |
| MNIST | CNN | Handwritten-digit classification |
| Apple (AAPL) Stock Prices | RNN | Multivariate time-series forecasting |

### 2.1. Tabular Dataset — CIC-ToN-IoT

- A labeled dataset with a high-dimensional feature space (more than 64 features).
- Used for both supervised classification and anomaly detection.
- Different preprocessing procedures are applied according to the requirements of each model.

**Dataset source:** [CIC-ToN-IoT — Kaggle](https://www.kaggle.com/datasets/dhoogla/cictoniot)

### 2.2. Image Dataset — MNIST

- Contains 70,000 grayscale images of handwritten digits.
- Each image has a spatial resolution of 28 × 28 pixels.
- Contains 10 classes representing digits from 0 to 9.
- Used for image classification with a CNN.

**Dataset source:** [MNIST — PyTorch Torchvision](https://docs.pytorch.org/vision/stable/generated/torchvision.datasets.MNIST.html)

### 2.3. Temporal Dataset — Apple Stock Prices

- Contains historical daily stock market observations.
- Includes six numerical features: Open, High, Low, Close, Adjusted Close, and Volume.
- A sliding-window approach is applied to generate input sequences and forecasting targets.
- Used for multivariate time-series forecasting with an LSTM-based RNN.

**Dataset source:** [Stock Market Dataset — Kaggle](https://www.kaggle.com/datasets/jacksoncrow/stock-market-dataset)

## 3. Model Architectures

### 3.1. Deep Neural Network (DNN)

The DNN is designed for supervised multiclass classification of network traffic.

**Architecture requirements:**

- Input layer based on the number of dataset features.
- Two fully connected hidden layers.
- A dropout layer following each hidden layer.
- Output layer with neurons corresponding to the number of classes.

### 3.2. Autoencoder (AE)

The autoencoder is designed for anomaly detection through reconstruction error. The architecture is implemented independently of the dataset dimensions, allowing it to be reused with different tabular datasets.

The model is trained exclusively on samples belonging to a selected normal class. During testing, samples with high reconstruction errors are identified as potential anomalies.

**Architecture requirements:**

| Component | Number of neurons |
|---|---:|
| Input layer | Number of input features |
| Encoder — Layer 1 | 64 |
| Encoder — Layer 2 | 32 |
| Latent layer | 2 |
| Decoder — Layer 1 | 32 |
| Decoder — Layer 2 | 64 |
| Output layer | Number of input features |

### 3.3. Convolutional Neural Network (CNN)

The CNN is designed to extract spatial features from images and classify handwritten digits.

**Architecture requirements:**

- 2D convolutional layer.
- Max-pooling layer.
- Flatten layer.
- Fully connected layer.
- Output classification layer.

### 3.4. Recurrent Neural Network (RNN)

The recurrent neural network is designed to capture temporal dependencies in sequential financial data.

A Long Short-Term Memory (LSTM) architecture is selected to forecast future stock prices using historical multivariate observations.

**Model configuration:**

- Six input features.
- Input window of 30 trading days.
- Forecasting horizon of five trading days.
- LSTM-based temporal feature extraction.
- Fully connected regression output layer.

## 4. Implementation Methodology

Each model follows a complete machine learning workflow:

1. Dataset loading and exploration.
2. Exploratory data analysis (EDA).
3. Data visualization.
4. Data cleaning and preprocessing.
5. Training, validation, and testing dataset preparation.
6. Neural network architecture implementation.
7. Model training and validation.
8. Performance evaluation on unseen testing data.
9. Results visualization and analysis.

Data preprocessing is adapted to the requirements of each model. Random stratified splitting is used where appropriate for classification tasks, while chronological splitting is used for time-series forecasting to prevent future data leakage.

## 5. Evaluation Metrics

Different evaluation metrics are selected according to the learning task.

| Model | Evaluation metrics |
|---|---|
| DNN | Accuracy, Precision, Recall, F1-score, Confusion Matrix |
| AE | Reconstruction Error, Precision, Recall, F1-score, ROC-AUC, PR-AUC, Confusion Matrix |
| CNN | Accuracy, Precision, Recall, F1-score, Confusion Matrix |
| RNN | MAE, RMSE, R², MAPE |

Training and validation curves, reconstruction error distributions, latent-space representations, and prediction visualizations are also provided to support performance analysis.

## 6. Libraries and Frameworks

- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

All neural network architectures are implemented using PyTorch, with reusable components and straightforward training and evaluation procedures.
