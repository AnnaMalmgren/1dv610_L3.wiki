# Use Cases CardGame 21

## Use Case 1 Start Game
### Preconditions
A user is authenticated. Ex. UC1, UC3 from [LoginSystem use cases](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/UseCases.md)
### Main Scenario
1. Starts when user wants to play game.
2. System asks if user wants to start new game.
3. User enter that he/she wants to start new game.
4. System starts game (see Use Case 2 Play Game). 

## Use Case 2 Play Game
### Preconditions
UC 1 Start Game
### Main Scenario
1. Starts when user have started a game.
2. System asks user for hit, stand och quit.
3. User enters stand
4. System presents users cards and score, dealers cards and score and whos the winner.
5. Sytem asks if player wants to start new game.

### Alternative Scenarios
3a User enters hit
1. System presents players cards and score
2. Go to Main Scenario step 2.

3b User enters Quit (See Use Case 3 Quit Game)


## Use Case 3 Quit Game
### Preconditions 
User has started a game UC1 Start Game.
### Main Scenario
1. Starts when user wants to quit game.
2. System asks if user wants to quit game.
3. User enters quit game.
4. System ends the game and asks user if he/she wants to start new game