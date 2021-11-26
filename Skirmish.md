# Skirmish

| ![fire emblem 8 lil battle](https://gamefaqs.gamespot.com/a/screen/full/9/0/7/242907.jpg) |
|:--:| 
| *What we're shooting for* |

Skirmish is what I'm calling these battles or confrontations.  A skirmish will typically be offensive i.e. two opposing armies attacking each other, but there are also 'friendly' skirmishes that will entail units on the same army acting on one another, such as healing a damaged unit or adding some kind of stat buff.  

The key elements of a skirmish are the two units involved in the skirmish (**initiator** and **receiver**) and the type of the skirmish (health or status).
Skirmishes are managed by the SkirmishController, and they're represented by the Skirmish class.

## SkirmishController

The SkirmishController is what turns two units and their equipped items into the data required to carry out a skirmish.  It takes the two units involved in a skirmish and a string that describes the type of skirmish.  It turns the Unit stats into SkirmishStatSets for the involved units, which are used to calculate the outcome of a skirmish.  The outcome of a skirmish is broken down into another class, called a Round.  A skirmish has a round for every turn of the skirmish, and they contain bools that tell the game whether a Unit got a hit, crit, or whatever that portion of the skirmish.  
https://i.imgur.com/5BXR0jx.png

| ![Skirmish Flow Chart](https://i.imgur.com/5BXR0jx.png) |
|:--:| 
| *A diagram of a skirmish from start to finish* |
