# Um Inimigo com Asas

## The Team      

![Team Photo](https://github.com/rgee258/CS389-Photos/blob/master/CS389TeamPhoto.jpg)

Name | Email | Role
--- | --- | --- | ---
Nida Butt | nida.b94@gmail.com | Developer
Marcus Ferreira | mf08578n@pace.edu | Content Manager 
Russell Gee | rgee258@gmail.com | Scrum Master
Pedro Borges Pio | pb44320n@pace.edu | Product Owner

## Project Description

There are many ways to raise awareness about current situations, and what better way is there than by playing a game? To spread awareness about the current Zika Virus in Brazil, we are developing our app, Un Inimigo com Asas. Based on a mix of popular tower defense and arcade games, help slow the spread of the Zika Virus by eliminating the mosquitoes before they reach the humans. Enjoy playing in different settings of Brazil, improving your skill as you work to stop the spread of the Zika Virus, and learning more about this disease while you play.
## Idea Proposal

The Idea Proposal can be found [here](https://github.com/paceuniversity/CS3892016team1/wiki/Idea-Proposal)

## Calendar

Our project [Calendar](http://bit.ly/20EFEc6)

## Product Backlog

Our product [Backlog](https://docs.google.com/spreadsheets/d/1fLOx0lw-NdtiehLHyflOL-zBtBdAHptCcYWy67qrzQA/edit?usp=sharing)

[Preliminary Product Backlog Work](https://github.com/paceuniversity/CS3892016team1/wiki/Preliminary-Backlog-Work)

[Requirements / Product Backlog Validation Sketch](https://github.com/paceuniversity/CS3892016team1/wiki/Requirements-Validation-Sketch)

## Architecture and Design

Design

* [UI/UX Demo](https://pedrobpio.proto.io/share/?id=01bd1e6a-e1f3-4639-9bb6-cc4f80fbebca&v=2)

Architecture
* Unity Engine: The engine used for developing our game. All of the components we use in game creation will be derivative of the Unity engine.
 * Game Objects: The buildings blocks of the Unity engine that consist of components to create our game.
 * Prefabs: A collection of game objects bundled together into a single object. Used for creating entities containing multiple game objects.
  * Components: Different parts of game objects that come in varying types. Multiple components can be used in a game object to produce specific effects associated with said object.
    * Sprites: Components used for handling 2D images used in our project.
    * Scripts: Programmed components of game objects that can be created to produce effects with game objects beyond the scope of what is already provided by Unity. C# is the language used for our scripts.
    * Scenes: Transitional entities containing game objects and their components. Multiple are used in Unity projects, and can be used for various purposes, such as developing gameplay or menus.

* Gameplay Scene
 * Mosquito
   * Sprite: Mosquito image
   * Tag: Enemy
   * Scripts
     * EnemyMovement
     * EnemyHealth
 * House
   * Sprite: House Image
   * Tag: Defense
   * Scripts
     * HouseHealth
 

## Sprints
[Sprint 1](https://github.com/paceuniversity/CS3892016team1/wiki/Sprint-1)

[Sprint 2](https://github.com/paceuniversity/CS3892016team1/wiki/Sprint-2)

[Sprint 3](https://github.com/paceuniversity/CS3892016team1/wiki/Sprint-3)

## Process Description
* Reflection on the process used during the project (to be done at the end of the semester)

## Communications
The Communications can be found [here] (https://github.com/paceuniversity/CS3892016team1/wiki/Communications)

## Tools
The Tools can be found [here](https://github.com/paceuniversity/CS3892016team1/wiki/Tools)