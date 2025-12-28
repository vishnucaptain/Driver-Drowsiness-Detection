# Driver Drowsiness Detection System

## Problem Statement
Driver drowsiness is a major cause of road accidents. This project detects
drowsiness in real-time using facial features and alerts the driver.

## Approach
- Face and eye detection using OpenCV
- Feature extraction from eye aspect ratio
- ML/DL model to classify drowsy vs alert state
- Alarm triggered on continuous drowsiness detection

## Technologies Used
- Python
- OpenCV
- NumPy
- Scikit-learn / TensorFlow
- Haar Cascades / CNN

## How to Run
1. Clone the repository
2. Install dependencies using `pip install -r requirements.txt`
3. Run `python src/main.py`

## Results
- Real-time detection with high accuracy
- Successfully alerts driver during drowsy states

## Future Improvements
- Improve accuracy in low-light conditions
- Add head pose estimation
