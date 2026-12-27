# Blood Group Detection Using Fingerprints

## Project Overview

This project explores the use of machine learning to predict 
blood groups from fingerprint images using image processing 
and feature extraction techniques. A Logistic Regression 
model is used for classification, and a Streamlit interface 
allows users to upload fingerprint images and view predictions.

## Features

- Fingerprint image upload
- Image preprocessing and enhancement
- Fingerprint feature extraction
- Logistic Regression classification
- Interactive Streamlit interface
- Classification across eight blood groups

## Technologies Used

- Python
- OpenCV
- NumPy
- Scikit-learn
- Scikit-image
- SciPy
- PyWavelets
- Matplotlib
- Joblib
- Streamlit
- Jupyter Notebook

## Project Workflow

1. Upload a fingerprint image.
2. Preprocess and enhance the image.
3. Extract fingerprint features using texture, ridge, 
   orientation and wavelet-based techniques.
4. Pass the extracted features to the trained model.
5. Display the predicted blood group.

## Project Files

- `App.py` - Streamlit application
- `Project.ipynb` - Model training and experimentation
- `logistic_regression_model.pkl` - Trained model
- `requirements.txt` - Required Python libraries

## Installation and Execution

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run App.py
```

Upload a fingerprint image through the application 
to view the model's prediction.

## Dataset

The project uses the Finger Print Based Blood Group 
Dataset available on Kaggle.

## Limitations

This project is an experimental academic implementation.
Its predictions are not clinically validated and should
not replace conventional blood group testing.
## Application Screenshots

### Home Page

![Home Page](home.png)

### Fingerprint Feature Extraction

![Feature Extraction](feature_extraction.png)

### Blood Group Prediction

![Prediction Result](prediction.png)
