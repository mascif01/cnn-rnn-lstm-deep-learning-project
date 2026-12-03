# cnn-rnn-lstm-deep-learning-project
Group report for the Deep Learning course at ENSAI (2025), written with Sara Pieruz,
Marta Mandato and Federica Pino. Notebook in PyTorch with three tasks: CNNs and ResNet18 for flower images, recurrent models for noun-verb classification, and an LSTM for temperature forecasting. PyTorch.

## Contents
1. **Flower image classification**: a baseline CNN, a deeper CNN and a pre-trained
   ResNet18 fine-tuned on its last block, compared on the same train/validation/test split.
2. **Noun-verb classification**: recurrent models with embeddings trained from scratch
   versus pre-trained GloVe embeddings.
3. **Daily temperature forecasting in Warsaw**: an LSTM compared with a persistence
   baseline, using a temporal train/validation/test split.

## Requirements
Python with PyTorch, torchvision, scikit-learn, pandas, NumPy, matplotlib and `pyconll`.

## Data
Datasets are downloaded from public sources (TensorFlow flowers dataset, Noun-Verb
challenge set); the Warsaw weather data are not included.

## Notes
This is a learning group project. I wrote the code with AI support and then studied each part
to understand it.
