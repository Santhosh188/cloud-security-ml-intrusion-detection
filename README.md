# Enhancing the Data Transmission Security in Cloud Using Machine Learning

A machine-learning based intrusion detection system for cloud network traffic. It trains classifiers on a KDD-style network intrusion dataset and serves predictions through a small Flask web app.

## Overview

The whole pipeline lives in `CloudSecurity.ipynb`: loading and preprocessing the data, loading the trained models, and running the Flask web app that classifies network records from `Dataset/testData.csv`.

Trained models are stored in `model/`:
- `abc_ann_weights.h5` and `ann_weights.hdf5` - ANN weights
- `knn.pckl` - KNN classifier
- `data.npy` - saved preprocessing data

## Project Structure

```
.
|-- CloudSecurity.ipynb   # main notebook (pipeline + Flask app)
|-- CloudSecurity.html    # exported copy of the notebook
|-- Dataset/
|   |-- kdd_data.csv      # training data
|   `-- testData.csv      # sample data for predictions
|-- model/                # trained models
|-- static/               # CSS and images for the web app
|-- templates/            # Flask HTML templates
|-- SCREENS.docx          # application screenshots
|-- requirements.txt
`-- runJupyter.bat
```

## Requirements

Python 3.7 (64-bit). The pinned versions (TensorFlow 1.14.0, Keras 2.3.1) do not install on newer Python versions.

## Setup (Windows PowerShell)

```
py -3.7 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope Process Bypass` first.

## Run

From the project root (paths in the notebook are relative), with the virtual environment active:

```
jupyter notebook
```

Open `CloudSecurity.ipynb` and run all cells from top to bottom. The last cell starts the Flask server; open http://127.0.0.1:5000 in your browser. The cell keeps running until you interrupt the kernel.

## Screenshots

See `SCREENS.docx` for screenshots of the application.
