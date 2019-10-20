
## Test Case 1.1 Navigate to site
Make sure one can't play game when not logged in.

### Input
* Clear existing cookies.
* Navigate to site [CardGameApp](https://aqueous-coast-55580.herokuapp.com)

### Output
* Text "Not logged in" is shown.
* Login form is shown
* Time and date is shown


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

## 1.3 Start game
Make sure game starts correct

## Input
* Test Case 1.1

## Output
* Buttons "Hit", "Stand" and "Quit" are shown.
* Text "Your Hand" is shown.
* Textrepresentation of two cards are shown.
* Text "Your score is: "and the sum of the the cards are shown.

## 1.4 Login With Cookies


#2.1 Play Game 
Make sure game can be played with different outcomes.


* Player wins direct
* Player busted
* player wins over dealer
* dealer wins over player
* dealer score == player score
* dealer busted

## Test Case 3.1 Quit Game
Make sure game is ended when quit game is chosen.

### Input
* Test Case 1.1
* Klick on "Quit" button

### Output
* "New Game" button is shown.
* Feedback "Thank you for playing!" is shown.





