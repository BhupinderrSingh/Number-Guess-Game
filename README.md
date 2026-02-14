# 🎮 Java Swing Number Guessing Game

> **A full-featured desktop application that combines logic, time constraints, and graphical interface design.**

This project demonstrates proficiency in **Java Swing**, **Event-Driven Programming**, and **Object-Oriented Design Principles**. Unlike a simple console app, this is a robust GUI application featuring custom rendering and secure logic.

---

## 🛠 Technical Highlights

| Feature | Description |
| :--- | :--- |
| **Custom Component Rendering** | Utilizes a custom `BackgroundPanel` class overriding `paintComponent(Graphics g)` to render dynamic background imagery. |
| **Secure Authentication** | Implements `JPasswordField` to mask user credentials during the login phase. |
| **Multi-Threading (Timer)** | Uses `javax.swing.Timer` to handle the countdown asynchronously without freezing the UI. |
| **Layout Management** | Complex UI structuring using `GridBagLayout` and `BorderLayout` for responsive element positioning. |
| **Exception Handling** | Robust `try-catch` blocks to manage non-integer inputs gracefully. |

---

## 🕹 Game Mechanics & Rules

### 🔐 Authentication
The user must authenticate to access the system.
* **User:** `oasis`
* **PIN:** `1302`

### 🎯 The Challenge
1.  The system generates a cryptographically random number between **1-100**.
2.  The player has **10 attempts** maximum.

### ⏳ Time Constraint
* A **30-second hard limit** forces quick decision-making.

### 🧮 Dynamic Scoring Algorithm
Score is calculated based on remaining attempts and speed.
$$Score = (100 - (attempts\_used \times 10)) + time\_bonus$$

---

## 📂 Project Structure

```text
├── LoginFrame.java           # Entry point. Handles auth & GridBagLayout.
├── NumberGuessingGame.java   # Core game logic, Timer, and Event Listeners.
├── BackgroundPanel.java      # Inner class for custom image rendering.
└── resources
    └── download.jpg          # Background asset (Required)
```
    🚀 How to Run
1. Clone the repository
git clone [https://github.com/BhupinderrSingh/Number-Guess-Game.git](https://github.com/BhupinderrSingh/Number-Guess-Game.git)
2. Asset Configuration
Ensure a valid image named download.jpg exists in your classpath or src folder for the background to load correctly.

3. Compile & Run
Navigate to the source folder and run:

Bash
javac LoginFrame.java
java LoginFrame
🔮 Future Improvements
[ ] Replace hardcoded credentials with a Database (MySQL/SQLite) connection.

[ ] Add difficulty levels (Easy/Medium/Hard) affecting timer and attempts.

[ ] Implement a "High Score" leaderboard using file I/O.

<div align="center">

Developed by Bhupinderr Singh Specializing in Blockchain & Java Development

</div>
