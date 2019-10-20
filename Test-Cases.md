
## Test Case 1.1 Navigate to site
Make sure one can't play game when not logged in.

### Input
* Clear existing cookies.
* Navigate to site [CardGameApp](https://aqueous-coast-55580.herokuapp.com)

### Output
* Text "Not logged in" is shown.
* Login form is shown
* Time and date is shown

![loginPage](https://user-images.githubusercontent.com/42740175/67164369-065f9d80-f37a-11e9-8585-51656eadf43b.png)

## Test Case 1.2 Login
Make sure start new game button is displayed when logged in.

### Input
* Test Case 1.1
* Enter username Admin
* Enter password Password

### Output
* Text "Logged in" and "Welcome" is shown.
* logout button is displayed.
* Text "Welcome to Card Game 21!" and "To start a new game press new game!" is shown.
* Button New Game is shown.

![loggedinStartPage](https://user-images.githubusercontent.com/42740175/67164353-e9c36580-f379-11e9-8397-68437d06fdcd.png)

## 1.3 Start game
Make sure game starts correct

### Input
* Test Case 1.1

### Output
* Buttons "Hit", "Stand" and "Quit" are shown.
* Text "Your Hand" is shown.
* Textrepresentation of two cards are shown.
* Text "Your score is: "and the sum of the the cards are shown.

![startGame](https://user-images.githubusercontent.com/42740175/67164402-66564400-f37a-11e9-878c-6354d2201e3b.png)


## 2.1 Play Game 
Make sure game can be played with different outcomes.

## input
* Test Case 1.3 Start Game
* Use button "Hit" to get a card and use button "stand" when you want to stop and dealer should take his cards. Play until you've tested the game results listed below. 

## Game Results: 
* Player wins direct by getting score 21
* Player get busted busted (getting score higher than 21)
* Player wins over dealer by getting a score higher than the deales but lower than 21.
* Dealer wins over player by getting a score higher than the deales but lower than 21.
* Delear wins dealer score == player score 
* Player wins by having more than four cards and a score lower than 21.

## Output


## Test Case 3.1 Quit Game
Make sure game is ended when quit game is chosen.

### Input
* Test Case 1.1
* Klick on "Quit" button

### Output
* "New Game" button is shown.
* Feedback "Thank you for playing!" is shown.





