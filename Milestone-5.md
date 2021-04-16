## Issues from Previous Milestone
* Refactor ship dimensions in to another class

## User Stories/Cases
1. As a player, I can utilize a new weapon called Bomb, which allows me to attack in a "+" shape across the board of 3 tall and 3 wide. 
2. As a player, I would like to introduced to the menu of the game through an android phone app, which allows for easy visualization and simple gui's. 

## Plan
* As per the different stages in Design thought process, after successful completion of 1st three stages - Empathize, Design, Ideate, we are now at the initial stage of prototype implementation with a lot of discussions, debates, disagreements, agreements and time management.
* Complete TDD code development of new feautures of battleship.
  * Adding a new weapon - the Bomb
  * Adding a app layer to our project

  
## Time estimates:
|          | Bomb | Phone App Menu |
| -------- | ------------------ | ----------- |
| Estimated|       3hrs         |      3 hrs  |  
| Actual   |       3hrs    |     5 hrs     |  
## Project Risks:
* New technology: we now have to rely on individual experience and research to be able to add a app layer to our business layer.
### Mitigation Strategies
* Do thorough research on migration strategies.
## Meeting minutes for Final Project Milestone: 4 hours
* Can be accessed on sidebar to the right (-->)

## Refactoring Examples:
1. Moving Ship Dimensions/Shape responsibilities to its own class
![](https://i.gyazo.com/490b0aff112ba4f370c3aedf159b115f.png)
![](https://i.gyazo.com/79269d8546ad9c97aa82eb7ed5135cd8.png)
![](https://i.gyazo.com/e8aee08f84e7edb1db0cfc8ab01a2738.png)

2. Constants for hard coded values
![](https://i.gyazo.com/542add0b1e5411fb7cb8e1258b8db162.png)
![](https://i.gyazo.com/eb4f85ac0c27bcd9a68f030f0b01fa30.png)

3. Decoupling Lower Grid and ShipShape
![](https://i.gyazo.com/1cf6385cf942a8733f8facbd2cbbd403.png)
## Meeting minutes for Project Milestone 5:
* Can be accessed on sidebar to the right (-->)