# Blackjack – Python Card Game 🃏

A simple command-line Blackjack game built in Python using object-oriented programming (OOP). Play against the dealer, try to get as close to 21 as possible without going over, and see how many games you can win!  

## Purpose
Created as a Python project to practise object-oriented programming, classes, loops, conditional statements, exception handling, and working with lists and objects.

# Features
- Multiple Games: Choose how many rounds you want to play.
- Shuffled Deck: A standard 52-card deck is created and shuffled before each game.
- Hit or Stand: Choose to draw additional cards or keep your current hand.
- Dealer AI: The dealer automatically draws cards until reaching a value of at least 17.
- Blackjack Detection: Automatically detects Blackjack (21) and determines the winner.
- Ace Handling: Aces are worth 11 by default but count as 1 if the hand exceeds 21.
- Bust Detection: Automatically detects when a player or dealer exceeds 21.
- Hidden Dealer Card: The dealer's first card remains hidden until the end of the round.

# Game Rules
- Both the player and dealer are initially dealt two cards.
- The goal is to get a hand value as close to 21 as possible without exceeding it.
- Number cards are worth their face value.
- Face cards (Jack, Queen, King) are worth 10 points.
- Aces are worth 11 points but are reduced to 1 if the hand exceeds 21.
- The player can choose to:
- Hit (H): Draw another card.
- Stand (S): Keep the current hand and end their turn.
- If the player exceeds 21, they bust and lose.
- Once the player stands, the dealer draws cards until reaching at least 17.
- The hand with the highest value without exceeding 21 wins.
- Getting exactly 21 with the initial two cards results in Blackjack!

# Technologies Used
- Python 3
- Random module for shuffling the deck.
- Object-Oriented Programming (OOP).

# Getting Started
Prerequisites:
Make sure you have Python 3 installed on your machine.
You can check your Python version using:

```bash
python --version
```

Installation
Clone this repository:
```bash
git clone https://github.com/your-username/blackjack.git
```

Navigate to the project directory:
```bash
cd blackjack
```

Run the game:
```bash
python blackjack.py
```

Note: Replace blackjack.py with the actual name of your Python file if it is different.

# How to Play
- Start the program.
- Enter the number of games you would like to play.
- Review your initial hand and the dealer's visible card.
- Enter H or Hit to draw another card.
- Enter S or Stand to keep your current hand.
- The dealer will play automatically.
- View the final scores and find out who won!

# Code Structure

The project uses four main classes to organise the game logic:

Class	Descriptions:
1. Card:	Represents an individual playing card, storing its suit and rank.
2. Deck:	Creates a standard 52-card deck, shuffles it, and deals cards.
3. Hand:	Stores a player's or dealer's cards, calculates hand values, and displays cards.
4. Game:	Controls the game flow, handles player input, and determines the winner.

Thanks for playing! Good luck and try to beat the dealer! 🃏
