# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
*The student should replace this description with a full description of the completed game* 
   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/LukeLimkee0504/BlueJ-Apps/blob/master/images/Layout.jpg)
## Example of Game Requirements
My game consists of 13 different rooms each with their own descriptions and items within that can be picked up to increase the player's score.
### Item List
1. Book
2. Key
3. Pocket Watch
4. Locket
5. Golden Plate
6. Fancy Clothes
7. Candle Holder
8. Cash

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/LukeLimkee0504/BlueJ-Apps/blob/master/images/UML%20use%20case%20diagram%20App06.png)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/LukeLimkee0504/BlueJ-Apps/blob/master/images/Class%20Diagram%20App06.png)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must produce at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from outside| "go north" from outside| Enter Main hall| Enter Main hall | |    
| 02 | Inspect Main hall | "inspect" from Main hall| Print inspection description | Print inspection description | |    
| 03 | Pickup in Main hall | "pickup" from Main hall| pickup book items | pickup book | |    
| 04 | West from Main hall | "go west" from Main hall | Enter Library | Enter Library | |    
| 05 | Pickup in Library | "pickup" from Library | pickup nothing | pickup nothing| |    
| 06 | North from Library| "go north" from Library| Enter Study| Enter Study| |    
| 07 | Inspect Study | "inspect" from Study| Print inspection description | Print inspection description | |   
| 08 | Pickup in Study| "pickup" from Study| pickup stack of cash| pickup stack of cash| |    
| 09 | Update Score | "pickup" from Study| Print "Your score is now 500"| Print "Your score is now 500"| |   
| 10 | Invalid Direction | "go north" from Study | Print no exit message | Print no exit message| |    
| 11 | South from Study  | "go south" from Study| Enter Library| Enter Library | |    
| 12 | East from Study| "go east" from Library| Enter Main hall | Enter Main hall | |    
| 13 | East from Main hall | "go east" from Main hall| Enter Kitchen | Enter Kitchen | |    
| 14 | Inspect Kitchen| "inspect" from Kitchen| Print inspection description | Print inspection description | |   
| 15 | Pickup in Kitchen| "pickup" from Kitchen| pickup golden plate and 2 food| pickup golden plate and 2 food| |    
| 16 | Eat | "eat"| gain 100 energy with 1 food remaining | gain 100 energy with 1 food remaining | |    
| 17 | Use all food | "eat" | gain 100 energy with 0 food remaining | gain 100 energy with 0 food remaining | |   
| 18 | Quit | "quit" from Kitchen| print goodbye message and end game| print goodbye message and end game | |    
| 19 | Lose game| use all energy | print goodbye message and end game| print goodbye message and end game | |    
| 20 | Win game | get 2000 score | print victory messege | print victory messege | |    
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
1. A lot of the functionality of the game is handled in the game class, it would be better to offset some of the functionality into the other classes.
2. currently all of the description for the rooms in stored within the room items, it would be better to but these in their own class
3. the Parser is not case sensitive and which can lead to some confusion from the user.

*Each member of the team must have posted at least 3 issues and a total of 10 issues*
## Application Evaluation (10 Marks for 5 improvements)

1. Add a condition so that you can only enter the secret room if you have the key in your inventory.
2. Introduce guards around the manor that will decrease your health when you run into them.
3. Different food that gives different amounts of energy.
4. Increasing difficulty levels.
5. A map overview item in the main hall.
*An evaluation with list of at least 5 ways the game can be improved or extended.*
