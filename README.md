# Neural Network + Autoencoder + RBM (From Scratch)

## Project Overview
This project implements fundamental deep learning models from scratch using Python and NumPy.

The following models were implemented:
- 2-Layer Multi-Layer Perceptron (MLP) for classification
- Undercomplete and Sparse Autoencoder
- Restricted Boltzmann Machine (RBM) using CD-1

Dataset used: MNIST Handwritten Digits Dataset

---

## Requirements
- Python 3.x
- NumPy
- Matplotlib
- scikit-learn

---

## How to Run
1. Open `NN_Project.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells sequentially.
3. The notebook will generate:
   - MLP loss and accuracy plots
   - Autoencoder reconstruction images
   - Reconstruction error histogram
   - RBM filters
   - RBM error plot

---

## Hyperparameters Used
- Learning Rate: 0.01
- Batch Size: 64
- Epochs: 10
- Hidden Layer Size (MLP): 128
- Latent Dimension (Autoencoder): 32
- Hidden Units (RBM): 128

---

## Author
Name: M Varun
Course: Deep Learning (IS3332-1)
