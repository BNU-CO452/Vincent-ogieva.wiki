Description (10 Marks)
This game we will be doing will be an adventure game where there will be eight different locations. The players will be able to attack monsters and pick up health and powerups from the ground to support themselves. The two attributes the players will have to help them in the game will be when they pick up powerups from the ground it will increase their health and energy level bar and each time they kill a monster their score will increase. An increased set of recognised commands would include dropping the item and crawling in the cave. In order to win the game all the monsters must be destroyed in each location from 1 to 8 stages and in order to lose all the players health bar must drop from 100 to 0.

This game is based on the classic console based game Colossal Cave Adventure by Will Crowther (1975) see

Colossal Cave Adventure Short Play
Colossal Cave Adventure Play Through
Colossal Cave Adventure Clone GitHub Repo
GitHub Repository
Play the Game
User Requirements (10 Marks)
The student should replace the general user requirements below with a full set of specific user requirements of their chosen game

You have been tasked with creating a new small version of Zuul to use as proof of concept.
For this purpose you game should contain a minimum of 8 locations.
The game prototype must include the following new features:-

Add a Player object with status including 2 attributes such as energy level and a score.
A set of Items that the player can pick up and use (minimum of 4)
A Map object that contains a set of at least 8 interconnected locations
An increased set of recognised commands (minimum of 2 additional commands)
A clear single objective with a way of winning the game, and losing the game.
Students can work in teams of 2 for this application.

Zuul Locations (10 Marks)
The student should replace this simple diagram to show how all the locations in the new game connect Zuul Starting Locations

Software Design (20 Marks)
UML Use Case Diagram (20 Marks for 10 use cases)
The student should add a use case diagram summarising the functionality of the game

Use Case Diagram

UML Class Diagram (20 marks for 10 classes)
The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods

The design must be an extension of this basic design which is based on the Command Design Pattern. Using this pattern each Command is a kind of ZuulCommand (inheritance) and is responsible for executing that command.

Basic Design

*The student should include a more detailed Class Diagram *

Black Box Testing (20 marks for 20 Black Box Tests)
Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total

Test No	Proposed Test	Data Entered	Expected Result	Actual Result	Comments
01	South from Valley	"Go South" from valley	Enter Slit		
02	West from Valley	"Go West" from valley	No exit message		
03	Wrong Direction	"Go Home" from valley	Go where? message		
Game Walkthroughs (Testing 40% of total)
To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live. These walkthroughs should include

Going into each of the rooms
Winning the game
Loosing the game
Picking up each item
Using each item
Using each command word
Updating the player status and score
Example Game

Programming Issues (20 marks for 10 issues)
Each member of the team must have posted at least 5 issues and a total of 10 issues

Application Evaluation (10 Marks for 5 improvements)
An evaluation with list of at least 5 ways the game can be improved or extended.