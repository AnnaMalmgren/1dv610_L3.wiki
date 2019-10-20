## Uses Cases LoginSystem Component

* see course page [Use Cases Login system](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/UseCases.md)

***

## Use Cases CardGame component

## Use Case 1 Start Game
### Preconditions
A user is authenticated. Ex. UC1, UC3 from [LoginSystem use cases](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/UseCases.md)
### Main Scenario
1. Starts when a user wants to start game.
2. System asks if user wants to start new game.
3. User enter that user wants to start new game.
4. System starts game (see Use Case 2 Play Game). 

## Use Case 2 Play Game
### Preconditions
UC 1 Start Game
### Main Scenario
1. Starts when user wants to play game.
2. System presents two cards and the score of those cards to the player.
3. System asks if user wants to hit, stand or quit.
4. User enters stand
5. System presents users cards and score, dealers cards and score and the winner.
6. System asks if user wants to start new game.

### Alternative Scenarios
3a User wins
1. System presents user as winner and asks if user wants to start new game.

3b User gets busted
1. System presents that user has lost and asks if user wants to start new game.

4a User enters hit
1. System presents players cards and score
2. Go to Main Scenario step 3.

4b User enters Quit (See Use Case 3 Quit Game)


## Use Case 3 Quit Game
### Preconditions 
User has started a game UC1 Start Game or UC2 Play Game
### Main Scenario
1. Starts when user wants to quit game.
2. System asks if user wants to quit game.
3. User enters quit game.
4. System ends the game and asks user if user wants to start new game