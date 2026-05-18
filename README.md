# LCR Game Simulation in C

This project is a simulation of the Left-Center-Right (LCR) dice game written in C. The program simulates gameplay between multiple players using modular game logic, randomized dice rolls, and chip tracking.

---

## Project Overview

### Overall Program Structure
![Overview](overview_text.png)

The project recreates the classic LCR dice game using structured C programming principles and modular source files. The simulation handles player turns, chip movement, random dice rolls, and win conditions while maintaining game state throughout multiple rounds.

The application demonstrates how larger C programs can be separated into organized source and header files for improved readability and maintainability.

---

## Game Rules and Logic

### LCR Rules and Gameplay Flow
![Rules](rules_strctuture.png)

The game follows standard Left-Center-Right gameplay mechanics:

- Each player begins with an equal number of chips
- Players roll dice during their turn
- Dice outcomes determine whether chips move left, right, center, or remain with the player
- Players with no chips skip turns
- The final remaining player with chips wins the game

The program uses randomized gameplay logic to simulate realistic game progression between multiple players.

---

## Core Game Implementation

### Main Gameplay Functions
![Gameplay](game.h.png)

The gameplay system is divided across multiple source files to separate responsibilities such as:
- game state management
- player turn handling
- randomized dice rolling
- chip tracking
- utility functions

This modular design improves scalability and organization while demonstrating core C programming concepts.

---

## Features

- Simulates full LCR gameplay
- Supports multiple players
- Uses randomized dice rolls
- Tracks chip counts and player turns
- Modular program structure using multiple source files

---

## Skills Used

- C Programming
- Program Simulation
- Random Number Generation
- Modular Design
- Command-Line Interaction
- Makefiles

---

## Files

- `lcr.c` — Main gameplay loop
- `game.c` — Game logic functions
- `game.h` — Game definitions
- `randi.c` — Random number generation
- `randi.h` — Random utilities
- `strings.h` — Player names and strings
- `Makefile` — Build configuration

---

## Compilation

```bash
make
```

---

## Run

```bash
./lcr
```
