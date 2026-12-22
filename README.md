# 🌿 Plant Disease Classification Using Deep Learning [DTSC870-Capstone]

## Project Overview 
With so many plant diseases affecting crop and plant health, we wanted to explore how machine learning could help tackle some of the challenges in agriculture. We became interested in how deep learning models can recognize and classify plants from images. The potential applications this technology can have in real world agriculture was a huge motivation as well. 

Through this project, we experimented with different CNN architectures and transfer learning techniques to compare their performance and better understand how these models approach plant disease classification. 

## Stored in this repository:
1) EDA - exploratory data analysis of our datasets, the train/val/test split, and the class mapping
2) evaluation tools - self explanatory
3) build_model_ipynb - the code behind our models
4) models_keras - the finished model files

## Datasets 🗂️

This project uses plant images from:

- [Ultralytics](https://platform.ultralytics.com/hanxu/datasets/plants-diseases) : https://platform.ultralytics.com/hanxu/datasets/plants-diseases
- [PlantWild](https://tqwei05.github.io/PlantWild/) : https://tqwei05.github.io/PlantWild/

## Goals 
- Develop and compare different deep learning architectures for plant classification 
- Investigate the effectiveness of custom CNN models versus transfer learning approaches
- Evaluate pretrained models like MobileNetV2 and EfficientNetB0
- Compare model performance across different visual backgrounds 
- Explore the use of combined datasets to train additional classification models 

## Models & Architectures 
For each dataset (Ultralytics and PlantWild), a total of 8 models were developed and trained 

6 models using the architectures described below (3 using Ultralytics, 3 using PlantWild): 
| Architecture | Approach |
| --- | --- |
| Custom CNN | CNN built from scratch |
| MobileNetV2 | Transfer learning with pretrained layers |
| EfficientNetB0 | Transfer learning with pretrained layers |

We then trained 2 additional models using a combination of both datasets, one based on YOLO11n and the other on EfficientNetB0. 

| Architecture | Approach |
| --- | --- |
| YOLO11n | Deep learning based object detection/classification |
| EfficientNetB0 | Transfer learning with pretrained layers |

## Technologies 
- Python
- Google Colab: Cloud based development + model training environment
- TensorFlow: Deep learning framework
- Keras: Neural network development and training API
- CNN (Convolutional Neural Networks): Image classification architecture

## Model Evaluation 📊
We evaluated classification performance using metrics such as: 
- Accuracy
- Precision
- Recall
- Macro F1 Score
- Confusion Matrix
- Training and Validation Loss

