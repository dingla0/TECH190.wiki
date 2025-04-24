Aside from working on the 2048 game itself, I've spent most of the week fleshing out the rest of the game. The 2048 game is a perfectly sized game where I am confident I can have the game finished by the due date but also have enough time to add more features that expand on the 2048 game. Currently here is some of the progress I've made with relation to the GDD we are expected to turn in.

# 🎮 Game Design Document: Unity 2048 Clone

---

## 🧠 1. Game Overview

- **Title**: *2048: Unity Edition*  
- **Genre**: Puzzle / Strategy  
- **Platform**: PC, WebGL, Android (optional)  
- **Target Audience**: Casual players, ages 10+, puzzle enthusiasts  
- **Elevator Pitch**:  
  Slide numbered tiles on a 4x4 grid to combine matching numbers. Reach the 2048 tile to win!

---

## 🎮 2. Gameplay Mechanics

- **Core Gameplay Loop**:  
  Swipe → Combine tiles → Spawn new tile → Check for win/loss → Repeat.

- **Controls & Input**:  
  - **PC**: Arrow keys or WASD  
  - **Mobile (optional)**: Touch gestures (swipe up/down/left/right)

- **Player Abilities**:  
  - Slide tiles in four directions  
  - Undo (optional future feature)  
  - Restart game  

- **Win Condition**: Combine to create a tile with 2048  
- **Lose Condition**: No valid moves left  

---

## 🧩 3. Systems & Features

- **Tile Spawning System**:  
  Random empty cell spawns a new tile (2 or 4)

- **Merge Logic**:  
  Tiles with same number merge into one with double the value

- **Grid System**:  
  4x4 array logic to track tiles and state

- **Score Tracking**:  
  Add merged values to total score

- **Undo Feature** *(optional)*:  
  Save previous game state for one-step undo

- **Restart Game Button**:  
  Resets the board and score

---

## 🧙 4. Story & Worldbuilding  
*(Not applicable)*

---

## 🎨 5. Art & Style Guide

- **Visual Style**: Clean, minimalist, inspired by the original 2048 aesthetic  
- **Color Palette**:  
  - 2 = `#eee4da`  
  - 4 = `#ede0c8`  
  - 8+ = progressively warmer tones (orange, red, yellow)  
- **Font**: Modern sans-serif (Open Sans, Roboto)  
- **Animations**:  
  - Smooth tile sliding  
  - Quick "pop" when merging

---

## 🔊 6. Audio

- **Sound Effects**:  
  - Slide sound  
  - Merge sound  
  - Victory/loss chime  
- **Music**: Optional soft background loop (toggleable)

---

## 🧪 7. Technical Details

- **Engine**: Unity 2022+  
- **Scripting Language**: C#  
- **Scene Structure**:
  - `MainMenuScene`  
  - `GameScene`

- **Performance Targets**:  
  - 60 FPS  
  - Responsive input with no frame delay

---

## 📆 8. Production Timeline

| Date       | Task                         |
|------------|------------------------------|
| Week 1     | Grid & tile movement logic   |
| Week 2     | Merging, score tracking      |
| Week 3     | UI polish, game over logic   |
| Week 4     | Audio, animations, testing   |

---

## 🧾 9. Appendices

- **Inspirations**:  
  - Original 2048 by Gabriele Cirulli  

- **Mockups**:  
  - Grid layout  
  - Score panel & buttons

---
