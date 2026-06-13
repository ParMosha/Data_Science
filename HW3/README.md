# Assignment 3 — Deep Learning

Student: Parham Moshashaei  
Student ID: 402111389

This folder contains the notebook and supporting materials for Assignment 3, which focuses on deep learning models for inflation forecasting and image classification.

## Project Goal

The main objective of this assignment is to explore and compare different neural network families:

1. **MLP** — binary classification and regression on the World Bank inflation dataset
2. **CNN** — image classification on Fashion-MNIST
3. **RNN / LSTM / GRU** — sequence modeling for inflation-state prediction
4. **Transformer** — attention-based sequence modeling

The notebook uses the World Bank inflation data file `API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_287.csv`, and the CNN section uses the Fashion-MNIST dataset stored under `data/FashionMNIST/raw/`.

## Files in This Folder

- `HW3_402111389.ipynb` — main assignment notebook
- `API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_287.csv` — inflation dataset
- `data/FashionMNIST/raw/` — Fashion-MNIST image data used by the CNN section

## What Is Covered

- Data preprocessing and feature engineering for inflation data
- Sequence construction from 10 years of historical inflation values
- MLP-based regression and binary classification
- CNN image classification experiments
- RNN, LSTM, GRU, and Transformer-based sequence models
- Training, validation, and evaluation of deep learning models

## Main Libraries Used

- Python
- PyTorch
- torchvision
- scikit-learn
- pandas
- NumPy
- matplotlib
- seaborn

## How to Run

1. Open `HW3_402111389.ipynb` in Jupyter Notebook or VS Code.
2. Make sure the CSV file is available in this folder.
3. If the Fashion-MNIST files are not present, the notebook can download them automatically with `torchvision`.
4. Run the notebook cells from top to bottom.

## Notes

- The inflation task uses a 10-year history window to predict the next-year inflation state or value.
- The CNN portion uses Fashion-MNIST because it is a standard benchmark for image-based deep learning experiments.
- The notebook is designed for educational comparison of different neural network architectures and training behaviors.

## Author

Prepared for Assignment 3: Deep Learning.
