Objective
The goal of this assignment is to give you hands on experience creating custom Neural Networks utilizing Tensorflow or PyTorch. Additionally, you will be required to find a new dataset (one that you have not used before) so that you can continue to practice preprocessing.

Datasets
Pick a "regular" different dataset that you have not used before. This is for the DNN and AE
Needs to be labeled 
Preferably a dataset with many features (> 64)
Important because you are building an autoencoder
Pick an image-based dataset for the CNN
You can use MNIST if you want
A temporal or sequential dataset for the RNN
Some recommendations would be a financial dataset (plenty of these on Kaggle) or IDS datasets (NSL-KDD or CIC-IDS-2017)
You can also use an image based dataset, but you may need to some special stuff with your model
For quick testing purposes, I recommend using a smaller dataset that you will not be using to turn in your work. Just to check to see if things are working (and are meaningfully abstract)
In your code, comment where you got the dataset and why you chose it. You may have to do different forms of preprocessing to make the data usable for each algorithm. You should use Scikit-learn's train_test_split() module to create a training and testing dataset.

Models
You will implement (10 points each) and evaluate (10 points each) each model using the datasets above (20 points free so long as you show effort).

A deep neural network (class prediction)
2 layers that both have dropout
Either binary (1 output neuron) or multi-class (n output neurons)
An auto encoder (anomaly detection)
Built abstractly for any dataset
Pick one label from your dataset to train it (you will need to preprocess your dataset differently)
Encoding layers of 64 and 32 neurons
Latent layer of 2
Decoding layers of 32 and 64
A CNN
2D Convolution layer
MaxPooling Layer
Flatten Layer
Neural Network Layer
Output Layer
A RNN
No requirements for this one. It can be quite intensive and slow to train. TensorFlow has all the different memory cells (LSTM, GRU). It also comes equipped with a SimpleRNN. 
