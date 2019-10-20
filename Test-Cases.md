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
* Player wins by getting score 21
* Player get busted busted (getting score higher than 21)
* Player wins over dealer by getting a score higher than the dealers but lower than 21.
* Dealer wins over player by getting a score higher than the dealers but lower than 21.
* Dealer wins dealer score == player score 
* Player wins by having more than four cards and a score lower than 21.

## Output
1. Player Wins by getting 21
![playerGet21](https://user-images.githubusercontent.com/42740175/67164473-1cba2900-f37b-11e9-9577-4c5c709305db.png)

2. Player get busted
![playerBusted](https://user-images.githubusercontent.com/42740175/67164488-5ee36a80-f37b-11e9-8c2d-de62db8102f2.png)

3. Player wins over dealer by getting a score higher than the dealers but lower than 21.
![PlayerWinsOverDealer](https://user-images.githubusercontent.com/42740175/67164507-acf86e00-f37b-11e9-8444-9484e96a2386.png)

4. Dealer wins over player by getting a score higher than the dealers but lower than 21.
![DealerWinsOverPlayer](https://user-images.githubusercontent.com/42740175/67164532-e6c97480-f37b-11e9-8c2b-a4bc6851c13b.png)

5. Dealer wins dealer score == player score 
![sameScore](https://user-images.githubusercontent.com/42740175/67164577-6f481500-f37c-11e9-9d9b-2054d557eca3.png)

6. Player wins by having more than four cards and a score lower than 21.
![PlayerWinCards](https://user-images.githubusercontent.com/42740175/67164571-5c354500-f37c-11e9-89a0-2b4742e5689d.png)


## Test Case 3.1 Quit Game
Make sure game is ended when quit game is chosen.

### Input
* Test Case 1.1
* Klick on "Quit" button

### Output
* "New Game" button is shown.
* Feedback "Thank you for playing!" is shown

![QuitGame](https://user-images.githubusercontent.com/42740175/67164601-8f77d400-f37c-11e9-8210-c35b864fb099.png)





