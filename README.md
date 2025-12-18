# Hand Gesture Gaming Suite

A collection of interactive games controlled entirely through hand gestures using computer vision. Built with Python, OpenCV, MediaPipe, and Pygame.

## Overview

This project demonstrates the power of computer vision in gaming by offering five unique games that respond to real-time hand gestures captured through your webcam. No keyboard, no mouse—just your hands.

## Games Included

### 🐍 CV-Snake
Control the classic snake game using hand gestures. The snake's direction is determined by the vector from your wrist to your fingertips.
- **Controls**: Hand direction (wrist-to-fingertip vector)
- **Features**: Adjustable sensitivity, real-time speed scaling
- **Keys**: UP/DOWN to adjust sensitivity, SPACE to restart

### ⚔️ Gesture Rock-Paper-Scissors
Play rock-paper-scissors against the computer using hand poses.
- **Controls**: ✊ Fist = Rock, ✋ Open hand = Paper, ✌️ Two fingers = Scissors
- **Features**: Adaptive AI opponent, score tracking, countdown animation
- **Keys**: S to start, R to restart

### 🍉 Fruit Ninja
Slice fruits by swiping your hand across the screen. Avoid the bombs!
- **Controls**: Fast hand swipes with index finger
- **Features**: Combo system, physics-based trajectories, screen shake effects
- **Keys**: R to restart

### 🏎️ Perfect Racer
Race through obstacles using hand tilt for steering and finger gestures for acceleration.
- **Controls**: Hand tilt (steering), Thumb up (gas), Pinky up (brake)
- **Features**: Dual-input system, boost effects, damage physics
- **Keys**: R to restart

### 🌀 Maze Solver
Navigate through procedurally generated mazes using palm tilt or finger pointing.
- **Controls**: Palm tilt or index/pinky finger pointing (switchable)
- **Features**: DFS-based maze generation, multiple control modes
- **Keys**: T to toggle control mode, R to generate new maze

## Installation

### Prerequisites
- Python 3.7 or higher
- Webcam

### Setup

1. Clone the repository:
```bash
git clone https://github.com/Ankit2006Rajand/Hand-Gesture-Gaming-Suite.git
cd Hand-Gesture-Gaming-Suite
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run any game by executing its main file:

```bash
# Snake Game
python snake/main.py

# Rock-Paper-Scissors
python rock/main.py

# Fruit Ninja
python fruit/main.py

# Racer
python racer/main.py

# Maze Solver
python maze/main.py
```

**Note**: Ensure your webcam is connected and accessible before running any game.

## Common Controls

| Key | Action |
|-----|--------|
| Q / ESC | Quit game |
| R | Restart game |
| SPACE | Restart (Snake only) |
| T | Toggle control mode (Maze only) |

## Technologies Used

- **Python** - Core programming language
- **OpenCV** - Computer vision and image processing
- **MediaPipe** - Hand tracking and gesture recognition
- **Pygame** - Game rendering and graphics
- **NumPy** - Numerical computations

## Project Structure

```
Hand-Gesture-Gaming-Suite/
├── fruit/
│   └── main.py
├── maze/
│   └── main.py
├── racer/
│   └── main.py
├── rock/
│   └── main.py
├── snake/
│   └── main.py
├── requirements.txt
└── README.md
```

## Features

- **Real-time Hand Tracking**: Accurate hand detection and landmark tracking using MediaPipe
- **Gesture Recognition**: Multiple gesture types including poses, motion, and orientation
- **Visual Feedback**: On-screen indicators showing detected gestures and hand positions
- **Smooth Controls**: Stabilization mechanisms to prevent jittery inputs
- **No External Hardware**: Works with any standard webcam

## Tips for Best Experience

- Ensure good lighting conditions for optimal hand detection
- Position your hand clearly within the webcam frame
- Maintain a steady distance from the camera (approximately 1-2 feet)
- Use deliberate gestures for better recognition accuracy

## Author

**Ankit Raj**

- GitHub: [@Ankit2006Rajand](https://github.com/Ankit2006Rajand)
- LinkedIn: [Ankit Raj](https://www.linkedin.com/in/ankit-raj-226a36309)
- Email: ankit9905163014@gmail.com

## License

This project is open source and available for educational purposes.

---

⭐ If you found this project interesting, please consider giving it a star!
"# Hand_Gesture_Games" 
