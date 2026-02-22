Welcome to the cardgame-CT wiki!
Overview of class structure
The project follows an object-oriented design, with each major concept in the Blackjack game represented by its own class. This structure improves readability, maintainability, and extensibility.

Card – Represents a single playing card with a suit and value.
Deck – Manages a collection of cards, including shuffling and dealing.
Player – Represents a game participant and stores the player’s hand.
Dealer – Extends or specializes player behavior with dealer-specific rules.
Hand – Tracks cards held by a player and calculates hand values.
BlackjackGame (or Game) – Controls the game flow, including turns, win/loss logic, and user interaction.
Main – Entry point that starts the application.

How Blackjack works
The Blackjack game logic follows standard Blackjack (21) rules:
The deck is created and shuffled.
The player and dealer are each dealt two cards.
The player chooses to hit or stand until they either stand or bust.
The dealer reveals their hand and draws cards until reaching the required minimum value (typically 17).
Final hand values are compared to determine the winner.
Hand values are calculated dynamically, with Ace values ranging from 1 to 11 to prevent busting where possible.

Separation of concerns
The project is structured to separate responsibilities between classes:
Game logic is handled by the main game controller class.
Data models (Card, Deck, Hand) represent the game state without user interaction.
User interaction (console input/output) is isolated from core logic where possible.
Rules and calculations are handled independently from input and display logic.
This separation makes the code easier to test, debug, and extend. New card games or rule variations can be added without rewriting existing components.