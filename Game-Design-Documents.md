## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design
* ***Aesthetics***
 * Sensation. The game displays a sense-pleasure scene for players.
 * Challenge. Since this is a puzzle game, the challenge would be very fancy and fantastic.
* ***Mechanics***
 * All objects and actions are based on physical princles. Basically there are initial/start area, goal/ending area, one ball, several physical objects. Different levels have different physical objects.
 *  *The ball* is the mail role of the game which performs actions based on the physical world. 
 * *Start area* is for player to start playing game in a specific level. While player holds the ball and release it at the start area it will drop down. The actions of the ball are influenced by the physical objects and gravity.
 * *Ending area* is the goal of the game, player wins it only if the ball reaches this area. 
 * *Physical objects* are the core of the game. There are all kinds of objects for player to pick, and for each level there are several objects which can not be changed by player. The player can use these to pass the level and win the game. 
* ***Dynamics***
 * Player holds the ball and release, the ball will fall down by gravity. Also it will perform different actions when it touches different objects. The only goal the the game is to make the ball reach the ending area. So how to use these objects to pass it. Players need to hold a object and put it to anywhere they want before they position the ball. They can get scores and star judges after one level is finished(the ball falls down it loses, the ball reaches goal area it wins). 

#### Objective
As a puzzle game, it aims for being a fantasy puzzle game. Not only children like to play it, but also adults, even everyone enjoys this game!

#### Gameplay Mechanics
* core loop: play game -> pass the level -> beat more challenges -> play the game
* turn based 
* single player
* not social, could be
* all kinds of physical objects 

#### Level Design
A typical level is like, it gives the player several objects to put into the scene. Player can drag these into the physical world to place them. After the placement player can drop the ball at the start area to make it reach ending/goal area. But if the ball drops down he will lose the game.

[Back to top ^](#)

---

### Technical

#### Scenes
* Menu Scene
* LevelMenu Scene
* Setting Scene
* Game Scene
* Help Scene
* AboutMe Scene

#### Controls/Input
hold, drag and release

#### Classes/SKS
* Classes
  * TheBall
  * PhysicalObjects
  * MSButton
  * ...
* SKS
  * Physical Objects
  * Game Scene
  * Menu Scene
  * Setting Scene
  * LevelMenu Scene
  * Help Scene
  * AboutMe Scene
  * The Ball
  * Level Scene

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_

* Finish source files design
* Think out at least 10 different objects

#### Week 2
_finishing a playable build_
* 

#### Week 3
* 

#### Week 4
* Finish all core gameplay

#### Week 5
_starting the polish_
* 

#### Week 6
_submitting to the App Store_
* Finish the polish

[Back to top ^](#)