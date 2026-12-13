# Speech Emotion Recognition using LSTM

A deep learning project that classifies human speech into different emotional categories using **MFCC feature extraction** and an **LSTM (Long Short-Term Memory) neural network**.

The project uses the Toronto Emotional Speech Set (TESS) dataset to identify emotions from audio recordings.

## Project Overview

Speech Emotion Recognition (SER) is the process of identifying emotional states from speech signals. This project uses audio features and a deep learning model to classify speech recordings into seven emotion categories.

### Emotions Classified

The model recognizes the following emotions:

- Angry
- Disgust
- Fear
- Happy
- Neutral
- Pleasant Surprise (`ps`)
- Sad

## Dataset

**Toronto Emotional Speech Set (TESS)**

- Number of audio recordings: 2,800
- Number of emotion classes: 7
- Audio format: WAV

Dataset: [TESS – Toronto Emotional Speech Set](https://www.kaggle.com/datasets/ejlok1/toronto-emotional-speech-set-tess)

The dataset is not included in this repository. Download it separately from Kaggle.

## Technologies Used

- Python
- TensorFlow / Keras
- Librosa
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Project Workflow

1. **Data Collection:** Load speech recordings and extract emotion labels from filenames.
2. **Exploratory Data Analysis:** Examine emotion distribution and visualize audio waveforms and spectrograms.
3. **Feature Extraction:** Extract 40 Mel-Frequency Cepstral Coefficients (MFCCs) from each audio recording.
4. **Data Preparation:** Convert emotion labels into one-hot encoded vectors and prepare the feature arrays.
5. **Model Development:** Build and train an LSTM-based neural network.
6. **Model Evaluation:** Evaluate predictions using accuracy, loss, a confusion matrix, classification report, and ROC curves.
7. **Prediction:** Load the trained model and predict the emotion of an audio sample.

## Model Architecture

The project uses an LSTM neural network with the following layers:

| Layer | Configuration |
|---|---|
| LSTM | 256 units |
| Dropout | 0.2 |
| Dense | 128 units, ReLU |
| Dropout | 0.2 |
| Dense | 64 units, ReLU |
| Dropout | 0.2 |
| Output | 7 units, Softmax |

**Model configuration:**
- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Evaluation metric: Accuracy
- Training epochs: 50
- Batch size: 64

## Feature Extraction

The project uses MFCCs to represent important characteristics of speech audio.

- Audio duration: 3 seconds
- Offset: 0.5 seconds
- Sampling rate: 22,050 Hz
- Number of MFCC coefficients: 40
- Feature representation: Mean MFCC values across time

The extracted features are reshaped to match the LSTM model's expected input shape of `(40, 1)`.

## Evaluation

The notebook evaluates the trained model using:

- Training and validation accuracy
- Training and validation loss
- Confusion matrix
- Classification report (precision, recall, and F1-score)
- Multi-class ROC curves

It also visualizes prediction probabilities for individual audio samples.

## Running the Project

The original implementation is provided as a Jupyter Notebook.

### Option 1: Google Colab

1. Download or clone this repository.
2. Open `speech emotion recognition.ipynb` in Google Colab.
3. Download the TESS dataset from Kaggle.
4. Upload or connect the dataset to your Colab environment.
5. Update the dataset path in the notebook if necessary.
6. Run the notebook cells in order.

### Option 2: Kaggle Notebook

1. Open the notebook in Kaggle.
2. Add the TESS dataset to the notebook.
3. Run the cells sequentially.
4. The notebook trains and saves the model as `speech_emotion_recognition_model.h5`.

## Future Improvements

- Convert the notebook into a standalone Python application.
- Add a command-line interface for audio predictions.
- Build a simple web interface for uploading audio files.
- Experiment with additional audio features and deep learning architectures.
- Improve model evaluation using separate training, validation, and test datasets.

## Project Structure

```text
Speech-Emotion-Recognition/
│
├── speech emotion recognition.ipynb
└── README.md
```

## Academic Project

This project was developed as part of an undergraduate academic project to explore audio processing, feature extraction, and deep learning applications in speech emotion recognition.

---

**Topics:** Speech Emotion Recognition · Deep Learning · LSTM · MFCC · Audio Processing · Python · TensorFlow
