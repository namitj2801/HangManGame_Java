# Java Hangman Game

A classic command-line Hangman game implemented in Java. Guess the letters to find the hidden word before you run out of attempts!

## Features

- Classic Hangman gameplay.
- Words are randomly selected from an external `word.txt` file.
- Progressive ASCII art for the hangman with each incorrect guess.
- Tracks incorrect guesses and displays the hangman's state.
- Clear win/loss conditions.

## Prerequisites

Make sure you have the Java Development Kit (JDK) installed on your system to compile and run the game.

## How to Run

1.  Ensure `main.java` and `word.txt` are in the same directory.
2.  Open a terminal or command prompt in that directory.
3.  Compile the Java code using the following command:
    ```bash
    javac main.java
    ```
4.  Run the compiled program:
    ```bash
    java main
    ```
5.  Follow the on-screen prompts to play the game.

## Customizing Words

You can easily customize the word list used in the game. Simply open the `word.txt` file and add, remove, or modify the words. Make sure each word is on a new line.
