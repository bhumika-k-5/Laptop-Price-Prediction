# Laptop Price Prediction Using Machine Learning

## Project Overview

This project aims to predict laptop prices based on their technical specifications using Machine Learning. A Linear Regression model is developed and trained using laptop features such as brand, processor, RAM, storage, screen size, graphics and operating system.

The project was completed as part of my Data Science Internship at **Glowlogics Solutions**.

## Objectives

- Explore and preprocess laptop specification data.
- Identify relevant numerical and categorical features.
- Build a Machine Learning model to predict laptop prices.
- Evaluate model performance using standard regression metrics.
- Provide an interactive interface for laptop price prediction.

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Machine Learning Algorithm

**Linear Regression**

## Project Workflow

1. **Data Loading:** Imported the laptop dataset using Pandas.
2. **Data Preprocessing:** Removed unnecessary columns and converted features into appropriate data types.
3. **Feature Engineering:** Processed RAM, storage, weight and screen resolution.
4. **Feature Transformation:**
   - StandardScaler for numerical features.
   - OneHotEncoder for categorical features.
5. **Model Training:** Split the dataset into training and testing sets and trained a Linear Regression model using a Scikit-learn Pipeline.
6. **Model Evaluation:** Evaluated predictions using:
   - R² Score
   - Root Mean Squared Error (RMSE)
7. **Price Prediction:** Developed an interactive command-line interface that accepts laptop specifications and returns a predicted price in Euros.

## Dataset Features

The dataset includes laptop specifications such as:

- Company and Product
- Laptop Type
- Screen Size and Resolution
- CPU and GPU
- RAM and Memory
- Operating System
- Weight
- Price (Euros)

## Repository Contents

- `laptop.ipynb` – Jupyter Notebook containing data preprocessing, model training, evaluation and prediction interface.
- `data/laptop_price.csv` – Dataset used for training and testing the model.

## How to Run

1. Open the `laptop.ipynb` notebook using [Google Colab](https://colab.research.google.com/).
2. Upload the notebook to Google Colab.
3. Run the notebook cells in sequence.
4. When prompted, upload the `laptop_price.csv` dataset.
5. Train the model and use the interactive interface to predict laptop prices.

## Internship

**Organization:** Glowlogics Solutions  
**Domain:** Data Science  
**Duration:** March 2025 – May 2025

## Author

Bhumika K