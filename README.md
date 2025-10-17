**Tic Tac Toe – Smart AI (Python Tkinter)**

A graphical Tic Tac Toe game built with Python’s Tkinter GUI library and powered by the Minimax algorithm for unbeatable AI gameplay.
Players can choose to play as X or O, and the computer will play optimally using perfect logic.

 **Features**

**Smart AI:** Uses the Minimax algorithm — the AI never loses!
**Player Choice:** Choose to play as X or O on the title screen.
**Adaptive Turns:** If the computer plays as X, it automatically makes the first move.
**Scoreboard:** Tracks Player Wins, Computer Wins, and Ties across multiple rounds.
**Play Again Button:** After every match (win, loss, or tie), a popup lets you play another round immediately.
**Interactive Dialogs:** Displays different messages for wins, losses, and ties (with random tie messages).
**Simple GUI:** Clean and intuitive interface made using Tkinter buttons and labels.
**Reset Round / Main Menu:** Options to reset the current round or go back to the main menu anytime.

**How It Works**

**Startup Screen:**
Choose whether to play as “X” or “O”.
The chosen symbol decides who starts first.

**Gameplay:**
The player and computer take turns placing symbols on a 3x3 grid.
Each button click marks a move and disables that cell.

**AI Logic:**
The Minimax algorithm evaluates all possible game states recursively.
It ensures the AI picks the move that maximizes its chances of winning or forcing a tie.

**Game Over:**
When a player wins or the game ties, a message box appears:
Displays the result message.
Asks if you want to Play Again.

**Author**

**Niyati Bhatkal**

This project demonstrates:
GUI development using Tkinter
Implementation of AI game logic using the Minimax algorithm
State management for interactive applications
If “Yes” → The board resets but the scores stay.
If “No” → The round ends; you can return to the main menu.
