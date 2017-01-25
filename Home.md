USER STORIES:

1) As a user of battleship, I would like to be able to fire at enemy ships so that I can properly play the game, and sink my opponents ship.
* I want to be able to select a row and col to fire at enemy ships.
* The user will not be allowed to fire at the same spot twice.
* If the user fires at the same spot twice they will be sent an error message.

2) As a user of battleship, I would like to be able to set my ships up in a grid so that I can be fired upon by the opponent.
* I want to be able to select a row and column from a drop down menu to set up my ships easily.
* The user will not be allowed to place the ships in a manner that they overlap
* If the user tries to place a ship so that it overlaps the will be sent an error message.

3) As a user, I would like an AI that will fire at my ships.
* the AI will fire at ships randomly.
* The AI will not fire in the same pace twice.

4) As a user, I would like the AI to be able to place their ships randomly.
* The AI will place their ships randomly.
* The AI will not place the ships in a manner that they overlap.

TESTS FOR AI PLACEMENT:
* 5 AI ships are on the AI board 
* All five ships do not share any points (DO NOT OVERLAP)
* Ships are visually displayed by red colored cells
* Maybe count total red cells, see if that equals all ships lengths?
