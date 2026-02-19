# SnakeGameSource

Snake game is built using **C language** during my second semester as part of the *Programming 2* course. It is a **console-based game**.

## Interface
The game interface uses characters:

- `'F'` represents **food**
- `'#'` represents **border**
- `'*'` represents the **snake**

## Menu & Navigation
- Navigate the menu by pressing the number corresponding to an option (e.g., `1`, `2`, `3`).
- To play, you first **create a player**, then sign in using a **nickname** and **password**.
- The **leaderboard** is displayed on the right side of the main menu.

## Controls
- Control the snake using **2, 4, 6, 8** to change its movement direction.

## Gameplay
- The goal is to eat as much food as possible.
- The snake grows as it eats, making it harder to control.
- The game ends if the snake touches the **borders** or itself.

## Implementation
- Snake movement is handled by **deleting the last element and adding a new one in front** based on the snake’s direction.
- This approach prevents **flickering** caused by constant console refreshes.
- Game data is stored in memory in a **binary file**.

## Notes
- The repository includes a `.exe` file, which allows you to play the game on **Windows only**.

![alt text](image.png)

![alt text](image-1.png)