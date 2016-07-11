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
 * Limit the players' playing times, the max times a player can play is 30 times, every 5 minutes get 1 more time to play.
 * Accelerometer event give one more surprising object.

#### Objective
As a puzzle game, it aims for being a fantasy puzzle game. Not only children like to play it, but also adults, even everyone enjoys this game!

#### Gameplay Mechanics
* core loop: play game -> pass the level -> beat more challenges -> play the game
* turn based 
* single player
* not social, could be
* all kinds of physical objects 
 * stick - simple immutable stick that changes the falling path of the ball
 * mutable stick - the length can be changed by player
 * spring - simple spring with immutable force
 * mutable spring - the force can be changed by player
 * touchable spring - normal case it is a stick but while touching(long touch to save power, touchEnded() to release the power.
 * air duct - output the air in a particular direction
 * curved stick - immutable curved stick
 * trigger stick - player can tap the trigger to make it swing up
 * gravity controller - control to gravity value
 * ball cutting machine - make the ball become many small balls so if one ball reaches the goal will be achieved
 * wall - after equip it the ball won't fall out by leftside or rightside, but there will be upside wall which player can't see it to invoid ball fall out from upside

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


English Game name: Don't Drop Me! 

Chinese Game Name: 玩个球！

Catogary: Puzzle Game


#### Week 1
_planing your game_

* Finish source files design
* Think out at least 10 different objects
* Finished part of source files design
* Finished main frame of the game

#### Week 2
_finishing a playable build_

* Think out a score system, based on time system
* Finish objects physics layout and user interactions
* Polish the above functions
* Make all the objects above and better to finish them all
* Keep it simple

#### Week 3
* Polish all the objects made in last week
* Game center design and implementation 
* Facebook connection and share functions
* Home scene and level scene final UI implementation
* Think out more levels and challenges 
* Keep it simple

#### Week 4
* Finish all core gameplay
* Player can play this game based on game center 
* Keep it simple

#### Week 5
_starting the polish_
* Polish the game play
* Make a Chinese version

#### Week 6
_submitting to the App Store_
* Finish the polish

[Back to top ^](#)