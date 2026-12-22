# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a Hangman game in Python that lets a player guess a randomly selected word one letter at a time. Practice using strings, loops, conditionals, random selection, and user input.

## 📝 Tasks

### 🛠️	Build the Guessing Game

#### Description
Create the main game loop. Select a word from a predefined list and let the player guess letters to reveal the hidden word.

#### Requirements
Completed program should:

- Randomly select one word from a predefined list at the start of each game.
- Display the word as underscores, with correctly guessed letters revealed in their matching positions.
- Accept letter guesses from the player and update the displayed progress after each guess.


### 🛠️	Track Attempts and Finish the Game

#### Description
Track incorrect guesses and end the game when the player either guesses the full word or runs out of attempts.

#### Requirements
Completed program should:

- Set and display a number of incorrect guesses the player can make.
- Reduce the remaining attempts when a guessed letter is not in the word.
- End when the word is fully revealed or no attempts remain, and display a clear win or lose message.
