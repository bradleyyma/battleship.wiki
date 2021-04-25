## Issues from Previous Milestone
* Migrating existing code into an android version
* Add android unit tests

## User Stories/Cases
1. As a player, I would like to be able to place down a new ship called the Dummy, which tricks the opponent to waste time looking for an actual ship.
2. As a player, I would like to introduce to the ship placement screen of the game through an android phone app, which allows for easy visualization and simple gui's. 
3. As a player, I would like to attack my opponent through the app and be presented with straightforward screens that allow me to do this, which allows for a more friendly and visually pleasing experience. 

## Plan
* As per the different stages in Design thought process, after successful completion of 1st three stages - Empathize, Design, Ideate, we are now at the initial stage of prototype implementation with a lot of discussions, debates, disagreements, agreements and time management.
* Complete TDD code development of new feautures of battleship.
  * Refactoring Game class - Singleton Pattern
  * Adding a app layer to our project

  
## Time estimates:
|          | Dummy | Phone App Place Screen | Phone Attack Screen |
| -------- | ------------------ | ----------- | ------- |
| Estimated|       3hrs         |      3 hrs  |  5hrs |
| Actual   |       3hrs    |     5 hrs     |  5 hrs|
## Project Risks:
* New technology: we now have to rely on individual experience and research to be able to add an app layer to our business layer.
  * Unfamiliar on how to test android apps
### Mitigation Strategies
* Do thorough research on migration strategies.
## Meeting minutes for Final Project Milestone: 7.5 hours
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

4. Using Java's array copy instead of manual copy  
![](https://i.gyazo.com/65b28a9febdfaa55c933186aca3722dc.png)
![](https://i.gyazo.com/8f2f34795aae9bc3c316852b9d8774c0.png)

5. 
![](https://i.ibb.co/Z2wkbnR/ooad-1.jpg)
![](https://i.ibb.co/0tczw2L/ooad-2.jpg)
![](https://i.ibb.co/4J5W0jB/ooad-3.jpg)
![](https://i.ibb.co/v3tXJP7/ooad-4.jpg)
![](https://i.ibb.co/bNFfXTs/ooad-5.jpg)

6. Duplicate code smell in bomb logic  
![](https://i.gyazo.com/3da80af045758b0e791ddb80f2030286.png)
![](https://i.gyazo.com/c45316963ffded19d55d4854017e283b.png)
![](https://i.gyazo.com/75cb3b2216ae8e0cef43df678564fec7.png)
![](https://i.gyazo.com/c1078432de3d5adc18fd7d043b855334.png)