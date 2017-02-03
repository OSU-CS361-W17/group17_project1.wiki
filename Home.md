USER STORIES:

# **(Samuel Bonner)**
1) As a user of battleship, I would like to be able to fire at enemy ships so that I can properly play the game, and attack the enemy ships.
* I want to be able to select a row and col to fire at enemy ships.
* The user will not be allowed to fire at the same spot twice.
* If the user fires at the same spot twice they will be sent an error message.

Tests for user firing:
* When the user clicks the fire button after choosing a row and column, the corresponding point on the AI board ("Their board") should change color from blue to red (for a hit) or green (for a miss)
* If the user attempts to fire at a row and column location they have already fired at, they should receive an error message alerting them that they have already fired at that location


# **(Thomas Noelcke)**
2) As a user of battleship, I would like to be able to set my ships up in a grid so that I can be fired upon by the opponent.
* I want to be able to select a starts point and orientation from drop down menus to set up my ships easily.
* The user will not be allowed to place the ships in a manner that they overlap
* If the user tries to place a ship so that it overlaps the will be sent an error message.

TEST FOR USER PLACEMENT:
*all ships show up as yellow cells

# **(Garrett Haley)**
3) As a user, I would like an AI that will fire at my ships, so that there is competition while playing.
* the AI will fire at ships randomly.
* The AI will not fire in the same place twice.

Tests for AI firing:
* When the AI attempts to fire, the corresponding coordinate location selected by the AI on the player's board should change color from blue to red (to indicate a hit) or green (to indicate a miss)
* The AI should never attempt to fire at a coordinate location they have already fired at


# **(Daniel Schroeder)**
4) As a user, I would like the AI to be able to place their ships randomly, so that I have something to fire at.
* The AI will place their ships randomly.
* The AI will not place the ships in a manner that they overlap.

TESTS FOR AI PLACEMENT:
* 5 AI ships are on the AI board 
* All five ships do not share any points (DO NOT OVERLAP)
* Ships are visually displayed by red colored cells once fired on