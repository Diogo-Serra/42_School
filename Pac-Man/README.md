# Pac-Man

This project is present here: https://github.com/pedropinhao/Pac-Man

---

A playable Pac-Man game written in Python, developed as part of the 42 curriculum in collaboration with another student. The game is built around a modular, object-oriented architecture and uses a simple graphical library to render the maze, the player, and four ghosts with distinct behaviors.

Levels are generated through an external A-Maze-ing package, with the first level using a fixed seed and subsequent levels generated randomly. The game supports at least ten levels, each with a time limit, and keeps the player's score and remaining lives between levels. Pacgums and super-pacgums award points, and eating a super-pacgum temporarily makes the ghosts edible. Ghosts chase the player during normal play and flee while edible, respawning in their corners after being eaten.

Game parameters are loaded from a JSON configuration file that supports comments and falls back to safe defaults when values are missing or invalid. A persistent highscore system stores the top ten scores with player names, and the interface includes a main menu, an in-game HUD, a pause menu, and game over and victory screens. A cheat mode is available for peer review, and the project is packaged for distribution on a public gaming platform.
