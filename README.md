# Hand Gesture Recognition System

A real-time hand gesture recognition system using CNN and webcam input,
built with TensorFlow and OpenCV.

## Demo
![Gesture Recognition Demo](sample_images/demo.gif)

## Gestures Supported
| Gesture | Action |
|---------|--------|
| Palm | Pause media |
| Fist | Select item |
| Thumbs up | Volume up |
| Index | Click/navigate |
| OK | Confirm |
| L shape | Go back |
| C shape | Open menu |
| Down | Minimize |
| Palm moved | Scroll |
| Fist moved | Drag |

## Tech Stack
- Python 3.12
- TensorFlow / Keras
- OpenCV
- MediaPipe
- Google Colab (GPU)
- Scikit-learn

## Dataset
- LeapGestRecog — 20,000 infrared images, 10 gesture classes
- Custom webcam dataset — 300 images collected via browser

## Model Architecture
