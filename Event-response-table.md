Pause Game:

	Event	System State	System Response
E1	User clicks on the pause button	Game is in play	1-Game will pause
2-Game will stop in the current time, level and save the amount of lives.
E2	User select the save button	Game is in play	1-Game will pause
2-Save menu will display
3-Game will pause on the current level, time and live
E3	User select the resume button	Game is in pause	1-Game will start
2-Game screen will display
3-Game will start on the current level, time and live
E4	User select the saved game file	Saved menu is opened	1-Game will pause
2-Game saved files will display
3-Game will pause on the current level, time and live
E5	User select the loaded game	Load menu is opened 	1-Game will pause
2-Load game will be on the screen.
3-Game will pause the loaded game level, time and live
E6	User select Exit button	Game is in play	1-Game will pause
2-User confirm to save 
3-Game will save on the current level, time and live


Resume Game:

	Event	System State	System Response
E7	User clicks on the resume button	Game is in pause	1-Game will start
2-Game will start in the current time ,level and lives
E8	User select the Load button	Game is in Load menu	1-Game will pause
2-Loaded menu files will display
3-Game will resume on the current level ,time and live


Save and Load the game:

	Event	System State	System Response 
E9	User clicks on Save button.	Game is on pause state.	Game saves the current level
E10	User closes the game.	Game is on pause state.	1- Game pops up a message to ask the user whether to E1save the game or not.
2- if the user clicks save, the Game saves at the current level.
3- If the user decided not to save, the Game closes without saving at the current level.
E11	User clicks on load game.	Game is on main menu.	The game will load at the last saved level.



Game Play Controls:
	Event	System State	System Response 
E12	User presses the right arrow button	Game is in play	Character moves to the right
E10	User presses the left arrow button	Game is in play	Character moves to the left
E11	User presses the down arrow button	Game is in play	Character moves down
E12	User presses the up arrow button	Game is in play	Character moves up
E13	User presses the right arrow button	Game is not in play	Nothing happens
E14	User presses the left arrow button	Game is not in play	Nothing happens
E15	User presses the down arrow button	Game is not in play	Nothing happens
E16	User presses the up arrow button	Game is not in play	Nothing happens
E17	User presses the space bar	•	Game is in play.
•	The selected weapon has ammo	•	Character shoots using the selected weapon
•	Ammo decreases by the amount shot. 
E18	User presses the space bar	•	Game is in play.
•	The selected weapon has no ammo.	Nothing happens
E19	User presses the space bar	Game is not in play	Nothing happens
E20	User presses any other button	Game is any state.	Nothing happens

Game Play Actions:
	Event	System State	System Response 
E21	Player shoots an enemy character	Game is in play	•	Enemy character loses health by the amount of damage.
•	Player’s score increases.
E22	Enemy character’s health reaches 0	Game is in play	Enemy character instance is destroyed.
E23	Player’s character collides with an enemy character	Game is in play	The Player’s character loses health by a certain amount.
E24	The player’s character’s health reaches 0	•	Game is in play.
•	Player has lives remaining.	•	The Player loses a life.
•	Health is restored 100%.
E25	The player’s character’s health reaches 0	•	Game is in play.
•	Player has no lives remaining.
 	•	Player loses the game.
•	System displays a message to restart.
