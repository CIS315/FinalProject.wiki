Pause Game and Resume:

	Event	System State	System Response
E1	User presses the escape button	Game is in play	1-Game will pause
2-Game will stop in the current time, level and save the amount of lives.
E2	User presses the escape button	Game is in pause	Game will resume



Save and Load the game:

	Event	System State	System Response 
E3	Player finishes the level	Game is in play and in the next level	Game saves the current level
E4	Player selects “Continue” option	Game is on main menu screen	Game will load the saved file and continue last game.

Game Play Controls:
	Event	System State	System Response 
E5	User presses the right arrow button	Game is in play	Character moves to the right
E6	User presses the left arrow button	Game is in play	Character moves to the left
E7	User presses the space bar button	Game is in play and character is on the ground	Character jumps up
E8	User presses the right arrow button	Game is not in play	Nothing happens
E9	User presses the left arrow button	Game is not in play	Nothing happens
E10	User presses the space bar button	Game is in main menu	Select options
E11	User presses the X bar	•	Game is in play.
	Character shoots 

E12	User presses the X bar	Game is not in play	Nothing happens
E13	User presses any other button	Game is any state.	Nothing happens

Game Play Actions:
	Event	System State	System Response 
E14	Player shoots an enemy character	Game is in play	•	Enemy character loses health by the amount of damage.
•	Player’s score increases.
E15	Enemy character’s health reaches 0	Game is in play	Enemy character instance is destroyed.
E16	Player’s character collides with an enemy character	Game is in play	The Player’s character loses health by a certain amount.
E17	The player’s character’s health reaches 0	•	Game is in play.
•	Player has lives remaining.	•	The Player loses a life.
•	Health is restored 100%.
E18	The player’s character’s health reaches 0	•	Game is in play.
•	Player has no lives remaining.
 	•	Player loses the game.
•	System displays a message to restart.
