# C++ Number Guessing Game

An interactive terminal game with difficulty selection and persistent successful-round results.

## Requirements

A C++ compiler, such as g++ with C++11 or later.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/number-guessing-game-cpp.git
cd number-guessing-game-cpp
g++ -std=c++11 src/main.cpp -o guessing-game
./guessing-game
```

## Features and usage

Select Easy (1–50, 7 attempts), Medium (1–100, 10 attempts), or Hard (1–200, 15 attempts). Enter guesses and follow higher/lower hints. Enter 0 to leave a round; choose y to replay.

## Project structure

src/main.cpp — game loop, difficulty, input handling and result storage; game_results.txt — generated successful-round log.

## Limitations and operational notes

Randomness uses rand seeded with time; it is appropriate for a game, not security. Results are appended in the working directory.

## Contributing

Open an issue with reproduction steps or submit a focused pull request describing the change and how it was validated. Follow the repository's existing licensing terms.
