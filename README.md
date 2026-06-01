# C++ Console Hangman Game

A fully functional, terminal-based Hangman game written in C++. This project demonstrates core Object-Oriented Programming (OOP) concepts, standard file I/O operations, and dynamic string manipulation to create an interactive console experience.

## Features

* **Classic Hangman Gameplay:** Guess the hidden word letter by letter before the hangman is fully drawn.
* **Dynamic Word Loading:** Reads vocabulary dynamically from an external `words.txt` file, making it easy to add or change the game's dictionary.
* **Custom ASCII Art:** Progressive drawing of the hangman figure based on the number of incorrect guesses.
* **Real-Time UI Updates:** Clears and refreshes the console screen dynamically to provide a seamless gaming experience.
* **State Tracking:** Keeps track of available letters, guessed letters, and remaining attempts.

## Technologies & Concepts Used

* **Language:** C++
* **Standard Template Library (STL):** Extensive use of `std::string` and `std::vector` for memory and character management.
* **File I/O:** Utilizes `<fstream>` to parse external data files.
* **Randomization:** Uses time-seeded randomization (`<time.h>`) to ensure a different word is chosen every game.

## Prerequisites

To compile and run this game, you will need:
* A C++ compiler (like GCC, Clang, or MSVC).
* **Note:** This project utilizes `<conio.h>` and `system("cls")`, which are specific to Windows environments.

## How to play
* Clone the project and run the main.exp file