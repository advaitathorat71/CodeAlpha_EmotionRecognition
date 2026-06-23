# Emotion Recognition from Speech

## CodeAlpha Machine Learning Internship - Task 2

### Project Overview

This project aims to recognize human emotions from speech audio using Machine Learning and Speech Signal Processing techniques. The model analyzes audio recordings and predicts emotions such as Happy, Sad, Angry, Fearful, Neutral, Calm, Disgust, and Surprised.

### Objective

To build an emotion recognition system that can classify emotions from speech signals using extracted audio features and machine learning techniques.

### Dataset

RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)

The dataset contains speech recordings from multiple actors expressing different emotions.

### Emotions Classified

* Neutral
* Calm
* Happy
* Sad
* Angry
* Fearful
* Disgust
* Surprised

### Technologies Used

* Python
* Jupyter Notebook
* NumPy
* Pandas
* Librosa
* Matplotlib
* Scikit-Learn

### Feature Extraction

Mel Frequency Cepstral Coefficients (MFCCs) were extracted from audio files using the Librosa library. These features capture important characteristics of speech signals and are widely used in speech recognition tasks.

### Project Workflow

1. Load audio files from the RAVDESS dataset.
2. Extract MFCC features from each audio file.
3. Assign emotion labels based on file names.
4. Preprocess and prepare the dataset.
5. Split the data into training and testing sets.
6. Train the emotion recognition model.
7. Evaluate model performance.
8. Visualize results and accuracy.

### Results

The model was successfully trained to classify emotions from speech recordings using MFCC features. Performance was evaluated using accuracy metrics on the test dataset.

### Project Structure

CodeAlpha_EmotionRecognition

├── dataset/

├── screenshots/

├── EmotionRecognition.ipynb

├── README.md

└── requirements.txt

### Screenshots

The repository includes:

* Dataset Loading Output
* Feature Extraction Results
* Model Training Output
* Accuracy Graph
* Final Evaluation Results

### Author

Advaita Thorat

B.Tech Information Technology Student

Sanjivani College of Engineering, Kopargaon

### Internship

Machine Learning Internship - CodeAlpha

