<p align="center">
  <strong>English</strong> | <a href="./README.pt-br.md">Português (Brasil)</a>
</p>

---

# About the Game:
A real-time terminal Dungeon Crawler written in pure Python. The main objective of this project is to explore and learn procedural matrix generation, Pathfinding logic (Flood Fill) to guarantee always-solvable maps, and real-time state updates for entities (Player and Enemy AIs) directly in the raw terminal.

<img width="689" height="490" alt="Image" src="https://github.com/user-attachments/assets/8df520b2-3e17-476b-852f-14ead3bc4c95" />

## Highlights & Mechanics
### 🗺️ Procedural Map Generation: 
Dimensions, obstacles / hashes "#", and empty spaces "." with vegetation design "," are dynamically generated at each level.

### 🧠 Pathfinding & Solvability Check (BFS): 
Guarantees via Flood Fill algorithm (`is_map_solvable()` function) that no generated map is impossible for the player to complete.

### 🕹️ Real-Time Terminal Execution: 
Non-blocking input system, meaning the user does not need to press ENTER after every movement command. Features cross-platform support via `select` on Linux and `msvcrt` on Windows, allowing entities to act independently (configured by default to update every 1 second).

### 🤖 Dynamic Enemy AIs: 
`DrunkEnemy`: Erratic / random movement.

<img width="689" height="490" alt="Image" src="https://github.com/user-attachments/assets/a3b79532-6a16-4394-a5d9-bf9cb2338a67" />

`SmartEnemy`: Calculated pathfinding pursuit based on the player's position.

<img width="689" height="490" alt="Image" src="https://github.com/user-attachments/assets/cf711372-737d-4115-8411-74c1f0e89386" />

### 🔑 Objective System: 
Find the correct chest "C" containing the key to unlock the exit door "D".

### 🎨 Zero-Flicker Rendering: 
Uses ANSI escape codes to overwrite the terminal screen buffer instantly without flickering.

### 💀 Custom Game Over Screen: 
Terminal collapsing animation and score calculation based on multipliers, completed levels, and opened chests.

<br>

# 🕹️ How to Play
## 🎮 Controls
|KEY|ACTION|
---|---
WASD| Move Player (P)
E| Exit Game
ENTER| Confirm / Next Level

<br>

## 🧭 Map Symbols

|SYMBOL|MEANING|
---|---
"<span style="color:blue">P</span>" Player:| The player character.
"<span style="color:red">E</span>" Drunk Enemy:| Randomly moving enemy.
"<span style="color:purple">E</span>" Smart Enemy:| Pursuit AI enemy.
"C" Chest:| Chest (may contain the key).
"D" Door:| Exit door to the next level.
"#" Obstacle:| Impassable wall/barrier.
"." Empty space:| Walkable ground.
"," Grass:| Aesthetic vegetation detail on empty spaces.

<br>
<br>

# 🛠️ Architecture & Technical Structure
Built from scratch using Object-Oriented Programming (OOP) principles and Inheritance / Polymorphism:

<br>

```text
├── entity.py ───────── # Abstract Base Class for all entities (ABC)
├── player.py ───────── # Player logic, movement, and state
├── enemy.py ────────── # DrunkEnemy and SmartEnemy implementations
├── terminal_utils.py ─ # Terminal handling and asynchronous input handling
└── map.py ──────────── # Main class: matrix generation, procedural logic, and rendering
```

<br>
<br>

## 🚀 How to run
### Prerequisites

- Python 3.10+ installed.

- Rich library installed (for colors and formatting in CLI)

### Steps
- First, clone the repository (replace "NAME_HERE" with your repository name)::

```git clone https://github.com/wduarte-dev/NAME_HERE```

- Navigate to the project directory:

```cd NAME_HERE/game```

- Install the required dependency:

```pip install rich```

- Run the game:

```python main.py```
<br>

### 📊 Score Calculation


```( LEVEL x 10 ) + ( CHESTS OPENED * 5 )```

| Variable | Description | Multiplier |
| :--- | :--- | :--- |
| `level` | Dungeon level | x10 |
| `chests opened` | Total of opened chests | x5 |

## 📝 License
This project was created for academic and personal learning purposes. Feel free to use and modify it.

For more details, check the MIT License tab.