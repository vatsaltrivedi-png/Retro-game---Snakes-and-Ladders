# Retro-game---Snakes-and-Ladders
# 🐍 Snake and Ladder Game in C

A simple terminal-based **Snake and Ladder Game** built using the C programming language.  
This project allows **two players** to play the classic board game in the terminal by rolling dice and moving across the board.

---

## 📌 Features

- 2-player gameplay
- Random dice rolling using `rand()`
- Snake and ladder logic implemented
- Dynamic board display after each move
- Win condition at square 100

---

## 🛠 Technologies Used

- C Programming
- Standard Libraries:
  - `stdio.h`
  - `stdlib.h`
  - `time.h`

---

## 🎮 Game Rules

1. The game starts with both players at position **0**.
2. Players take turns rolling a dice.
3. The dice gives a random number between **1 and 6**.
4. The player moves forward according to the dice roll.
5. Landing on a:
   - **Ladder** → Move up
   - **Snake** → Move down
6. First player to reach **100** wins.

---

## 🐍 Snakes and 🪜 Ladders Mapping

| Position | Effect |
|----------|--------|
| 6 | +40 |
| 23 | -10 |
| 45 | -7 |
| 61 | -18 |
| 65 | -8 |
| 77 | +5 |
| 98 | -10 |

---

## 📂 Project Structure

```bash
snake-ladder-game/
│
├── main.c
└── README.md
```

---

## ▶️ How to Run

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/snake-ladder-game.git
cd snake-ladder-game
```

### Step 2: Compile Code

Using GCC:

```bash
gcc main.c -o game
```

### Step 3: Run

```bash
./game
```

For Windows:

```bash
game.exe
```

---

## 📸 Sample Output

```bash
Snake and Ladder Game

Player 1, press Enter to roll the die...
You rolled a 4.
Player 1 is now at square 4.
```

---

## ⚙️ Code Overview

### Main Functions

### `rollDie()`
Generates random dice values between 1 and 6.

### `printBoard()`
Displays the current state of the board and player positions.

### `movePlayer()`
Handles:
- Player movement
- Snake detection
- Ladder detection
- Boundary checking

### `main()`
Controls:
- Game loop
- Player turns
- Win conditions

---

## 🚀 Future Improvements

- Add colorful terminal UI
- Multiplayer mode (3+ players)
- Better board visualization
- GUI version using C++ / Python
- Custom snake and ladder positions

---

## 👨‍💻 Author

Made by **VATSAL TRIVEDI**

---

## 📜 License

This project is open-source and free to use.
