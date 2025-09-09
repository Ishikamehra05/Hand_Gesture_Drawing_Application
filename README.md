# Virtual Paint

Virtual Paint is a Python-based application that lets you draw on your webcam feed using hand gestures. It uses OpenCV for video processing and MediaPipe for real-time hand tracking. You can select different colors or an eraser by moving your hand to specific areas of the screen, and draw or erase by changing your finger positions.

## Features
- Draw on webcam feed using your index finger
- Select colors or eraser with hand gestures
- Real-time hand tracking with MediaPipe
- Customizable brush and eraser thickness
- Overlay header images for color/eraser selection

## Requirements
- Python 3.10
- OpenCV
- MediaPipe
- NumPy

Install dependencies with:
```sh
pip install -r requirements.txt
```

## Setup
1. Create a virtual environment (recommended):
   ```sh
   py -3.10 -m venv env
   env\Scripts\activate
   ```
2. Install dependencies:
   ```sh
   pip install -r requirements.txt
   pip install "numpy>=2.0.0,<2.3.0"
   ```
3. Make sure the `header` folder contains the color/eraser selection images (e.g., 1.jpg, 2.jpg, 3.jpg, 4.jpg).

## Usage
Run the main script:
```sh
python main.py
```
- Use your index and middle fingers up to select a color/eraser from the top bar.
- Use only your index finger up to draw on the screen.
- Move your hand to the eraser area to erase.
- Press `Esc` to exit.

## Files
- `main.py`: Main application logic
- `handtraking.py`: Hand tracking module using MediaPipe
- `header/`: Images for color/eraser selection
- `requirements.txt`: Python dependencies
- `guide.txt`: Setup instructions

## Credits
- [MediaPipe](https://google.github.io/mediapipe/)
- [OpenCV](https://opencv.org/)
