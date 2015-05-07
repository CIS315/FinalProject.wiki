
                                        Software Requirements Specification

                                                      for

                                               Alfahad Adventure 

                                                  Prepared by:

                                                Faisal Alqahtani

                                                Abdulaziz Basaqr  

                                                Nasser ALhulaylah

                                                    CIS 315 

                                                   Feb 26,2015

 

***


###Table of Contents


Table of Contents	ii

Revision History	ii

1.	Introduction	1

1.1	Purpose	1

1.2	Document Conventions	1

1.3	Intended Audience and Reading Suggestions	1

1.4	Project Scope	1

1.5	References	1

2.	Overall Description	2

2.1	Product Perspective	2

2.2	Product Features	2

2.3	User Classes and Characteristics	2

2.4	Operating Environment	2

2.5	Design and Implementation Constraints	2

2.6	User Documentation	2

2.7	Assumptions and Dependencies	3


3.	System Features	3

3.1	System Feature 1	3

3.2	System Feature 2 (and so on)	4

4.	External Interface Requirements	4

4.1	User Interfaces	4

4.2	Hardware Interfaces	4

4.3	Software Interfaces	4

4.4	Communications Interfaces	4

5.	Other Nonfunctional Requirements	5

5.1	Performance Requirements	5

5.2	Safety Requirements	5

5.3	Security Requirements	5

5.4	Software Quality Attributes	5

6.	Other Requirements	Error! Bookmark not defined.

Appendix A: Glossary	6

Appendix B: Analysis Models	6

Appendix C: Issues List	6



Revision History

Name	Date	Reason For Changes	Version
			
			
 

####1.	Introduction

####1.1	Purpose 

The purpose of this document is to specify the functional and non-functional requirements for The Desert Adventure Game. This document will help the developers and stakeholders to understand the requirements and features of the game.

####1.2	Document Conventions
We will use the references in each section by using the number of the section. For example (2.2) is the section that refers to its information. A glossary that explains uncommon terms will be included in appendix A.

####1.3	Intended Audience and Reading Suggestions
The document is intended for the team members to help design and implement the game. Also, it could be helpful for the stakeholders to give enough information about the game and its functionality.

####1.4	Project Scope
Desert adventure is a game for players who like adventure games with interesting story. The game is going to be about main character named Alfahad who tries to crosses the desert while Alfahad is overcoming obstacles such as scorpions, snakes, quicksand, etc. The game will include five levels; each level will be harder than the previous one. The benefit of this game is to provide entertainment for players in their free time. 


####2.	Overall Description

####2.1	Product Perspective
The desert adventure is a self-contained game. The project’s goal is to improve our skills as software engineers.

####2.2	Product Features
The game will be single player offline game. It will be developed for  Microsoft windows PCs .The main product  
features are :

•	Save and load the game progress.

•	Pause and resume the game.

•	Display: health, lives.




####2.3	User Classes and Characteristics

The game will have one primary user class, the player.  Members of this user class may be from ages seven to adult and will have basic computer literacy skills (including use of a keyboard and mouse).  There are no strict educational requirements for this user class outside of a basic understanding of 2-D coordinate systems.

####2.4	Operating Environment

•	Any system running Microsoft Widows XP or higher.

•	Keyboard and mouse.

####2.5	Design and Implementation Constraints

The game will be created using GameMaker: Studio, so we will be limited to the capabilities of the software. We also have the time constraint to learn all about what GameMaker: Studio can do .


####2.6	User Documentation
There will be a user guide for the game to explain how to play the game in detailed manner.The game will have an icon for quick help for the users.

####2.7	Assumptions and Dependencies
There are no assumption or dependencies for the game.

####3.	System Features

####3.1	Multiple levels

####3.1.1	Description and Priority
 The game will feature multiple levels to provide challenge to the player. Each level will be more challenging than the previous one. 
 This feature has high priority.
 
 
 
 

####3.1.2	Response Sequences
UC 01	Multiple levels 
Description:	The game will have 3 levels that must be cleared to complete the game
Precondition:	The user starts the game
Post-conditions:	The game display the current level
Normal Sequence:	The user starts the game.
The user selects to resume the previous level or start new game.
The user clears the level.
The user moves to the next level.


####2.1.3	Functional Requirements
Once the user clears a level the system must save the progress and move the player to the next level.

####3.2	User will be able to save and load the progress

####3.2.1	Description and Priority
After each level the user will be able to save the game to reload it and continue later.
This feature has a high priority. 

####3.2.2	Response Sequences
UC 02	Save Game
Description:	The game will be saved for later use.
Precondition:	A game is in progress.
Post-conditions:	The current progress of the game is saved
Normal Sequence:	Game is in progress and user is playing. 
The user clears the level.
The game displays a message whether to save the game or not. 
The player gives a save name.
The game displays a message whether to continue playing or not.
UC 03	Load a saved game.
Description:	The game will be loaded.
Precondition:	A saved game file exists.
Post-conditions:	The game has loaded the saved game file.
Normal Sequence:	The player chooses load from the main menu.
The player chooses which game to load.
After a save file is selected, the game loads the file.


####3.2.3	Functional Requirements
Once the user clears a level the system must save the progress and move the player to the next level.

####3.3	Pause and resume the game.

####3.3.1 Description and Priority
The user should be able to pause and resume the game during the current level.
Priority of this feature is high. 

####3.3.2 Response Sequences

UC 04	Pause Game
Description:	The player should be able to pause the game during the current level.
Precondition:	A game is in progress.
Post-conditions:	The game is paused.
Normal Sequence:	Game is in progress and user is playing. 
The player clicks the pause button.
The game is paused.
UC 05	Resume Game
Description:	The game will be resumed.
Precondition:	The game is paused.
Post-conditions:	The game is resumed.
Normal Sequence:	The player selects the resume button.


####3.3.3 Functional Requirements
The system shall provide the ability to pause and resume the game.


####4.External Interface Requirements

####4.1 User Interfaces
The user interface will consist of the main game window that will show the main character, the enemies, obstacles, and HUD that will display: current level, the health, lives, pause button and menu button. 

####4.2 Hardware Interfaces
The player will control the character using the keyboard. The arrows will be used to control the direction of the movement and the space for jumping and “X” for shooting.
The mouse will be used to click the menu and pause buttons.

####4.3 Software Interfaces
The only software interface required is Microsoft Windows OS.

####5.Other Nonfunctional Requirements

####5.1	Performance Requirements

####5.1.1	Game Performance 

•	The game should load and be entirely playable within 5 seconds.

•	The game should respond to events such as shooting within half a second. 

•	The game should respond to clicking “pause” within half a second.

####5.2	Security Requirements
Security is not a major concern because the game is entirely offline.

####5.3	Software Quality Attributes

####5.3.1	Portability
The executable file of the game can be run on any Windows platform. The save files could also be transferred.

####5.3.2	Usability
Usability is very important since the game is made to be enjoyable as much as possible. The controls should be learned within five minutes .

 




####Appendix A: Glossary
HUD	“Heads-Up Display” will show important information such as:

•	Current level.

•	Health.

•	Lives.