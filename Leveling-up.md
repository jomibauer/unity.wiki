This is really complicated, so I'm gonna write it all here before I forget.

It all starts in the AwardExpState.  The AwardExpState gets the skirmish that just took place, decides which unit to award EXP to, then calls the ExperienceManager with a reference to the skirmish to determine the amount of exp to award.

The experience manager makes the calculations on the skirmish to see how much EXP should be awarded, then modifies the appropriate unit's Stats/LevelComponent directly.  If there's a level up, the LevelComponent posts a notification to the corresponding UnitStats component.  The UnitStats then does a level up, saving the stats that were modified into a LevelUpResult structure.  

The rest happens in the ExperienceViewController -TBC