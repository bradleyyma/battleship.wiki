### Meeting Information
**Meeting Date/Time:** 2/24, 2:45am - 3:00pm   
**Meeting Purpose:** Review Milestone 2 with Grader
**Meeting Location:** Zoom  
**Author:** Jaskrit

### Attendees
People who will attend:
- Team Members: Bradley, Anusha, Jaskrit, Maksim
- Grader: Vasu

# Agenda

## Explain Accomplished Items

### Discuss Code and Tests 
* Passes Test Suite
* Coding Standards Followed
* Quick Overview of code

Item | Description
---- | ----
Ship | Stores name, size, number of hits, and whether it is sunk
Fleet| Stores an array of ships, allows access to ships, and counts number of surviving ships
Grid | Stores the 4 grids corresponding with the 4 grids in the physical version of the game. Ship id's show the squares occupied by the corresponding ship, negative ship id's show hit ship square, -1 shows attacks that missed. Grid also has an attack function that deduces the outcome of attacking a given square and updates the grids accordingly.

### Milestone 2 Wiki Page
* Previous Issues Resolved
* User Stories Accomplished
* Planning Game
* Time Estimate
* Revised Risks


## Discussion Items
Item | Who | Notes |
---- | ---- | ---- |
Refactoring of Grid class | Jaskrit, Bradley| Right now the Grid class is responsible for all 4 grids. It would seem more efficient if the Grid class was responsible for only one grid (would use subclasses).  |
Exception Handling | Jaskrit, Bradley | What is the best way to handle and test exceptions? Example: Accessing nonexistent ship in Fleet Class |
Exhaustiveness of Tests | Jaskrit, Bradley, Anusha, Maksim| How exhaustive do tests need to be? When do we know that we are done?  |


## Action Items (TODO after meeting)
| Done? | Item | Responsible | Due Date |
| ---- | ---- | ---- | ---- |

## Other Notes & Information
N/A