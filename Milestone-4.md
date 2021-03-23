## Issues from Previous Milestone
* Extend Sonar Pulse Test to check if we can hit ship where sonar pulse indicates 
* Make Game and Player classes

## User Stories/Cases
1. As a player, I can now place a submarine that is on the surface or submerged below, which allows me to place a ship below another ship.
2. As a player, when I reach all requirements to receive the space laser code, my attacks will now be using the space laser, which will hit both surface and submerged ships at a coordinate.
3. As a player, I would like to move my entire fleet in a certain cardinal direction, which increases the difficulty for my opponent sink all my ships. 

## Plan
* As per the different stages in Design thought process, after successful completion of 1st three stages - Empathize, Design, Ideate, we are now at the initial stage of prototype implementation with a lot of discussions, debates, disagreements, agreements and time management.
* Complete TDD code development of basic requirements of battleship.
  * Started by refactoring the existing code to accommodate Upper and Lower grids as separate sub classes under main Grid.  
  * Since we do not need to deal with User I/O this milestone, and only need to implement the business logic of the game with two additional features, we  mainly focused on respective classes. 

  
## Time estimates:
|          | Submarine | Space Laser | Moving Fleet| 
| -------- | ------------------ | ----------- | ----------- |
| Estimated|       3hrs         |      3 hrs  |  3 hrs|
| Actual   |        3hrs        |      3hrs     |   4hrs  |
## Project Risks:
* The additional overhead of refactoring our grid class after starting on the requirements for milestone 4.
* Lack of experience of all team members with all parts of the code.
* Lack of experience with new design patterns we are using, like the command pattern
### Mitigation Strategies
* Follow TDD strategies to make sure our new refactored grid class is up and running before attempting to modify the other parts of the code in adding new features. 
* Discuss code with the team member experienced in that area. Read through tests to see the intention of the code. 
* Discuss design patterns in detail with a partner, look up extra resources

## Meeting minutes for Project Milestone 4:
* Can be accessed on sidebar to the right (-->)