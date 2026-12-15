# Real-Time Pen Detection

## Project Overview
A real-time object detection system that detects pens using a custom-trained YOLO26 model, OpenCV and Python.

## Technologies Used
- Python 3.12
- YOLO26
- OpenCV
- Ultralytics
- Roboflow
- Visual Studio Code

## Features
- Real-time webcam detection
- Automatic pen identification
- Bounding box visualization
- Confidence score display
- Custom-trained object detection model

## Project Workflow
1. Image collection
2. Image annotation using Roboflow
3. Dataset preprocessing
4. YOLO26 model training
5. Model evaluation
6. Model weights export
7. OpenCV integration
8. Real-time webcam detection

## Project Files
- Best.pt — Trained model weights
- pen_detection.py — Real-time detection program

## Installation

`pip install ultralytics opencv-python`

## Execution

`python pen_detection.py`

## Project Output

### Detection Result 1
![Output 1](Output%201.png)

### Detection Result 2
![Output 2](Output%202.png)

### Detection Result 3
![Output 3](Output%203.png)

## Project Demonstration

[Watch the real-time pen detection demo](demo.mp4)

## Results
The system demonstrated real-time pen detection using a webcam with bounding boxes and confidence scores.

## Future Improvements
- Increase dataset size and diversity
- Improve detection accuracy
- Support multiple types of pens
- Reduce false detections

## Author
Prasanth H  
Department of Artificial Intelligence and Machine Learning  
REC

## References
- [Ultralytics](https://docs.ultralytics.com/)
- [OpenCV](https://docs.opencv.org/)
- [Roboflow](https://docs.roboflow.com/)
