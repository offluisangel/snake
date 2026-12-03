# Omarchy Snake

Snake for Omarchy, adapted to run natively on Windows 11 x64. Fill the 16 × 16 board without running into yourself. The game saves a local high score for each difficulty.

![Omarchy Snake ready to play, with the board, high score, and keyboard shortcuts visible](./assets/omarchy-snake.png)

## Install and play

**Windows 11 x64.** When a verified Windows build is available on the [Releases page](https://github.com/offluisangel/snake/releases), download `omarchy-snake.exe` and open it from File Explorer. You do not need Rust or WSL to run that build.

The game uses its default palette on Windows and saves high scores and mute settings to `%LOCALAPPDATA%\omarchy-snake\player-state`. For Linux and live Omarchy themes, use the [`main` branch](https://github.com/offluisangel/snake/tree/main).

| Key | Action |
| --- | --- |
| Arrow keys or WASD | Turn |
| 1 / 2 / 3 | Select Easy / Normal / Hard before a game or from the result screen |
| Space | Start, pause, resume, or play again |
| M | Toggle sound effects |
| Q | Quit |

You can also play with a controller. The hints show the controls relevant to the current screen. All keyboard shortcuts still work when a controller is connected.

| Controller | Action |
| --- | --- |
| D-pad or left stick | Turn during play |
| D-pad left / right | Change difficulty before a game or on the result screen |
| Right face button (Xbox B / PlayStation Circle) | Start, pause, resume, or play again |
| Left face button (Xbox X / PlayStation Square) | Toggle sound effects |
| Select (also labeled Back, View, or Share on some controllers) | Quit |
