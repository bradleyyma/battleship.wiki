## Issues from Previous Milestone
* Refactor Grid Class into two subclasses
* Have separate subclasses for different type of ships.

## User Stories/Cases
1. As a player, if I attack a ship at its captain's quarters, I will receive a "MISS" message if it is armored, or a "SUNK <shipname>" if it is not.
2. As a player, when I reach all requirements to use the sonar pulse, I am able to use this new weapon in order to receive info about my enemies fleet location.

## Plan
* As per the different stages in Design thought process, after successful completion of 1st three stages - Empathize, Design, Ideate, we are now at the initial stage of prototype implementation with a lot of discussions, debates, disagreements, agreements and time management.
* Complete TDD code development of basic requirements of battleship.
  * Started by refactoring the existing code to accommodate Upper and Lower grids as separate sub classes under main Grid.  
  * Since we do not need to deal with User I/O this milestone, and only need to implement the business logic of the game with two additional features, we  mainly focused on respective classes. 

  
## Time estimates:
|          | Captain's Quarters | Sonar Pulse | 
| -------- | ------------------ | ----------- |
| Estimated|       3hrs         |      3 hrs       |
| Actual   |       5hrs         |      4 hrs       |

## Project Risks:
* The additional overhead of refactoring our grid class before starting on the requirements for milestone 3
* Lack of experience of all team members with all parts of the code
### Mitigation Strategies
* Follow TDD strategies to make sure our new refactored grid class is up and running before attempting to start the new requirements. 
* Discuss code with the team member experienced in that area. Read through tests to see the intention of the code.

## Meeting minutes for Project Milestone 3: 4 hours
* Can be accessed on sidebar to the right (-->)