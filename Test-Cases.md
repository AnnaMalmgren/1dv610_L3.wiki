### Test Report
[Test Report](https://github.com/AnnaMalmgren/1dv610_L3/wiki/Test-Report)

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
* Test Case 1.1 Navigate to site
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
* Test Case 1.2 Login
* Click on button "New Game"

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
* Use button "Hit" to get a card and use button "Stand" when you want to stop and dealer should take his cards. Play until you've tested the game results listed below. 

## Game Results: 
2.1a Player wins by getting score 21

2.1b Player get busted (getting score higher than 21)

2.1c Player wins over dealer by getting a score higher than the dealers but lower than 21.

2.1d Dealer wins over player by getting a score higher than the dealers but lower than 21.

2.1e Dealer wins when dealer score equals player score 

2.1f Player wins by having five cards and a score lower than 21.

## Output
2.1a Player Wins by getting 21
![playerGet21](https://user-images.githubusercontent.com/42740175/67164473-1cba2900-f37b-11e9-9577-4c5c709305db.png)

2.1b Player get busted
![playerBusted](https://user-images.githubusercontent.com/42740175/67164488-5ee36a80-f37b-11e9-8c2d-de62db8102f2.png)

2.1c Player wins over dealer by getting a score higher than the dealers but lower than 21.
![PlayerWinsOverDealer](https://user-images.githubusercontent.com/42740175/67164507-acf86e00-f37b-11e9-8444-9484e96a2386.png)

2.1d Dealer wins over player by getting a score higher than the dealers but lower than 21.
![DealerWinsOverPlayer](https://user-images.githubusercontent.com/42740175/67164532-e6c97480-f37b-11e9-8c2b-a4bc6851c13b.png)

2.1e Dealer wins, dealer score equals player score 
![sameScore](https://user-images.githubusercontent.com/42740175/67164577-6f481500-f37c-11e9-9d9b-2054d557eca3.png)

2.1f Player wins by having five cards and a score lower than 21.
![PlayerWinCards](https://user-images.githubusercontent.com/42740175/67164571-5c354500-f37c-11e9-89a0-2b4742e5689d.png)

## Test Case 2.2 Refresh Page New Game
Make sure players hand is showing and unchanged after refresh (f5).

### Input
* Test Case 1.3 Start Game
* Press F5

### Output
* Should be the same as before pressing F5.
* Text "Your Hand" is shown.
* Textrepresentation of two cards are shown.
* Text "Your score is: "and the sum of the the cards are shown.

![refreshStart)](https://user-images.githubusercontent.com/42740175/67166256-fd78c700-f38d-11e9-90e5-bb6334c3a222.png)

## Test Case 2.3 Refresh Page Hit
Make sure players hand is showing and unchanged after refresh (f5).

### Input
* Test Case 1.3 Start Game
* Press button "Hit" (if game is lost or won after pressing hit, start over).
* Press F5

### Output
* Should be the same as before pressing F5.
* Text "Your Hand" is shown.
* Textrepresentation of three cards are shown.
* Text "Your score is: "and the sum of the the cards are shown.


![refreshHit](https://user-images.githubusercontent.com/42740175/67166268-184b3b80-f38e-11e9-8037-526e4da30211.png)


## Test Case 3.1 Quit Game
Make sure game is ended when quit game is chosen.

### Input
* Test Case 1.1
* Klick on "Quit" button

### Output
* "New Game" button is shown.
* Feedback "Thank you for playing!" is shown

![QuitGame](https://user-images.githubusercontent.com/42740175/67164601-8f77d400-f37c-11e9-8210-c35b864fb099.png)





