# Hand Gesture Recognition

A real-time hand gesture recognition system that detects and classifies hand gestures (including alphabets) using a webcam. Built with MediaPipe for hand landmark detection and TensorFlow/Keras for gesture classification.

## Demo

Run the app and show your hand to the webcam — it will recognize gestures and display the predicted label in real time.

## Features

- Real-time hand landmark detection via MediaPipe
- Alphabet/gesture classification using a trained keypoint classifier
- Point history-based gesture tracking
- FPS counter overlay
- Configurable via command-line arguments

## Project Structure

```
├── app.py                              # Main application entry point
├── keypoint_classification.ipynb       # Notebook for training keypoint classifier
├── keypoint_classification_EN.ipynb    # English-annotated training notebook
├── point_history_classification.ipynb  # Notebook for training point history classifier
├── model/
│   ├── keypoint_classifier/
│   │   ├── keypoint_classifier.py      # Classifier class
│   │   ├── keypoint_classifier.tflite  # Trained TFLite model
│   │   ├── keypoint_classifier.keras   # Keras model
│   │   ├── keypoint.csv                # Training data
│   │   └── keypoint_classifier_label.csv  # Class labels
│   └── point_history_classifier/
│       ├── point_history_classifier.py    # Classifier class
│       ├── point_history_classifier.tflite # Trained TFLite model
│       ├── point_history.csv              # Training data
│       └── point_history_classifier_label.csv  # Class labels
└── utils/
    └── cvfpscalc.py                    # FPS calculation utility
```

## Requirements

- Python 3.8+
- mediapipe >= 0.8.1
- opencv-python >= 3.4.2
- tensorflow >= 2.3.0
- scikit-learn >= 0.23.2
- matplotlib >= 3.3.2

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   cd YOUR_REPO_NAME
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the main application:

```bash
python app.py
```

Optional arguments:

| Argument | Default | Description |
|---|---|---|
| `--device` | `0` | Camera device index |
| `--width` | `960` | Capture width |
| `--height` | `540` | Capture height |
| `--use_static_image_mode` | — | Use static image mode (no tracking) |
| `--min_detection_confidence` | `0.7` | Minimum detection confidence |
| `--min_tracking_confidence` | `0.5` | Minimum tracking confidence |

Example:
```bash
python app.py --device 0 --width 1280 --height 720
```

## Training Your Own Model

To retrain the keypoint classifier on your own gesture data, open and run `keypoint_classification.ipynb`. For the point history classifier, use `point_history_classification.ipynb`.

## References

- [MediaPipe](https://mediapipe.dev)
- [OpenCV](https://docs.opencv.org/)
- [TensorFlow](https://www.tensorflow.org)
- [scikit-learn](https://scikit-learn.org/)
- [matplotlib](https://matplotlib.org/)
