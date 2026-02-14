🎲 Java Swing Number Guessing Game
A full-featured desktop application that combines logic, time constraints, and graphical interface design. This project demonstrates proficiency in Java Swing, Event-Driven Programming, and Object-Oriented Design Principles.

🛠️ Technical Highlights
This isn't just a console app; it's a robust GUI application featuring:

Custom Component Rendering: Utilizes a custom BackgroundPanel class overriding paintComponent(Graphics g) to render dynamic background imagery.

Secure Authentication: Implements JPasswordField to mask user credentials during the login phase.

Multi-Threading (Timer): Uses javax.swing.Timer to handle the countdown asynchronously without freezing the UI.

Layout Management: Complex UI structuring using GridBagLayout and BorderLayout for responsive element positioning.

Exception Handling: Robust try-catch blocks to manage non-integer inputs gracefully.

🎮 Game Mechanics & Rules
Authentication:

The user must authenticate to access the system.

Default Credentials: User: oasis | PIN: 1302

The Challenge:

The system generates a cryptographically random number between 1-100.

The player has 10 attempts maximum.

Time Constraint:

A 30-second hard limit forces quick decision-making.

Dynamic Scoring Algorithm:

Score is calculated based on remaining attempts and speed.

Formula: (100 - (attempts_used * 10)) + time_bonus

📂 Project Structure
├── LoginFrame.java          # Entry point. Handles auth & GridBagLayout.
├── NumberGuessingGame.java  # Core game logic, Timer, and Event Listeners.
├── BackgroundPanel.java     # Inner class for custom image rendering.
└── resources
    └── download.jpg         # Background asset (Required)
🚀 How to Run
Clone the repository:

Bash
git clone https://github.com/BhupinderrSingh/Number-Guess-Game.git
Asset Configuration:

Ensure a valid image named download.jpg exists in your classpath or src folder for the background to load correctly.

Compile & Run:

Bash
javac LoginFrame.java
java LoginFrame
🔮 Future Improvements
[ ] Replace hardcoded credentials with a Database (MySQL/SQLite) connection.

[ ] Add difficulty levels (Easy/Medium/Hard) affecting timer and attempts.

[ ] Implement a "High Score" leaderboard using file I/O.

Developed by Bhupinderr SinghSpecializing in Blockchain & Java Development
