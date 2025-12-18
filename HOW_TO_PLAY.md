# How to Play - Hand Gesture Gaming Suite

Complete guide to playing all five games in the Hand Gesture Gaming Suite.

---

## 🐍 CV-Snake

**Run the game:**
```bash
python snake/main.py
```

**How to Play:**
- Move your hand in the direction you want the snake to go
- The snake follows the vector from your wrist to your fingertips
- Eat food to grow longer and increase your score
- Don't hit the walls or yourself

**Controls:**
- **Hand Direction:** Control snake movement (wrist-to-fingertip vector)
- **UP/DOWN Keys:** Adjust sensitivity
- **SPACE:** Restart game
- **Q/ESC:** Quit game

---

## ⚔️ Gesture Rock-Paper-Scissors

**Run the game:**
```bash
python rock/main.py
```

**How to Play:**
- Make hand gestures to choose your move
- Press S to start a round
- The computer will make its choice after a countdown
- First to win multiple rounds wins the game

**Hand Gestures:**
- ✊ **Fist** = Rock
- ✋ **Open Hand** = Paper
- ✌️ **Two Fingers** = Scissors

**Controls:**
- **S Key:** Start round
- **R Key:** Restart game
- **Q/ESC:** Quit game

---

## 🍉 Fruit Ninja

**Run the game:**
```bash
python fruit/main.py
```

**How to Play:**
- Swipe your index finger quickly across the screen to slice fruits
- Slice as many fruits as you can
- Avoid hitting bombs (they'll end your game or reduce score)
- Build combos by slicing multiple fruits quickly
- Watch for screen shake effects when you hit combos

**Controls:**
- **Fast Hand Swipes:** Slice fruits with index finger
- **R Key:** Restart game
- **Q/ESC:** Quit game

---

## 🏎️ Perfect Racer

**Run the game:**
```bash
python racer/main.py
```

**How to Play:**
- Steer your car by tilting your hand left and right
- Use thumb up to accelerate
- Use pinky up to brake
- Avoid obstacles on the track
- The longer you survive, the higher your score
- Watch your damage meter

**Hand Controls:**
- **Hand Tilt Left/Right:** Steering
- **Thumb Up:** Gas/Accelerate
- **Pinky Up:** Brake

**Keyboard Controls:**
- **R Key:** Restart game
- **Q/ESC:** Quit game

---

## 🌀 Maze Solver

**Run the game:**
```bash
python maze/main.py
```

**How to Play:**
- Navigate from the start (green) to the finish (red) through the maze
- Use one of two control modes (toggle with T key)
- Find your way through the procedurally generated maze

**Control Modes:**
- **Mode 1 (Palm Tilt):** Tilt your palm up/down/left/right to move
- **Mode 2 (Finger Pointing):** Point with index finger (right) or pinky (left)

**Controls:**
- **Hand Gestures:** Navigate through maze
- **T Key:** Toggle control mode
- **R Key:** Generate new maze
- **Q/ESC:** Quit game

---

## General Tips for All Games

### Setup Requirements:
- Ensure your webcam is connected and accessible
- Use good lighting conditions for optimal hand detection
- Position yourself 1-2 feet from the camera
- Keep your hand clearly visible within the webcam frame

### Best Practices:
- Make clear, deliberate gestures for better recognition
- Avoid rapid, jerky movements
- Keep background simple for better hand detection
- Adjust sensitivity settings when available

### Common Issues:
- **Hand not detected:** Check lighting and camera position
- **Jittery controls:** Move more slowly and deliberately
- **Game not responding:** Ensure webcam permissions are granted

---

## Universal Controls

| Key | Action |
|-----|--------|
| Q / ESC | Quit game |
| R | Restart game |
| SPACE | Restart (Snake only) |
| T | Toggle control mode (Maze only) |
| S | Start round (Rock-Paper-Scissors only) |
| UP/DOWN | Adjust sensitivity (Snake only) |

---

## Installation Reminder

If you haven't installed dependencies yet:

```bash
pip install -r requirements.txt
```

---

**Enjoy playing! 🎮**

For more information, see the main [README.md](README.md)
