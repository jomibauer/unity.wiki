## AwardExpState - Awarding experience after a skirmish and potentially leveling up

It all starts in the AwardExpState.  The AwardExpState gets the skirmish that just took place, decides which unit to award EXP to, then preloads the unit's stats into the ExpBarPane and LevelUpPane. This is what happens in the ExperienceViewController when it gets the `AWARD_EXP_INIT` notification.

Next, the experience manager makes the calculations on the skirmish to see how much EXP should be awarded, then modifies the appropriate unit's Stats/LevelComponent directly.  If there's a level up, the LevelComponent posts a notification to the corresponding UnitStats component.  The UnitStats then does a level up, saving the stats that were modified into the LevelUpRes field on the UnitStats.  

Once the actual stats on the unit have been updated, the rest happens in the ExperienceViewController.  Once it gets the `AWARD_EXP_START` notification, it loads the xp that should be awarded into its remainingXP field.  Then, it checks if there was a levelup by looking at whether the levelUpRes on the UnitStats component has any values.  If there was one, it shares the values with the levelUpPane.  Once all that is set up, it plays out awarding EXP and leveling up.

This is all straightforward at this point.  It loops through remainingXP, incrememnting the bar.  If there was a levelUp, when the bar gets to 100, it resets to 0, then shows the levelUpPane and plays out the level up.  Throughout the course of this, theres loads of lines like `yield return new WaitForSeconds(x)`, which are how we're pacing the rate at which this process plays out.  We wait for the panes to show up, we linger a little bit on the levelPane/expBar once it's finished playing out, etc.

Finally, we clear out the stats we loaded earlier into the expBarPane, the levelUpPane, and the unitStats field on the controller.

## Calculating EXP

This is carried out in the Experience manager.  For a typical hostile vs player skirmish, the exp formula is as follows:
```
  int exp = 1;

  int rankDelta = opponent.levelComponent.RNK - player.levelComponent.RNK;
  int deltaLevel = (opponent.levelComponent.RNK * 20 + opponent.levelComponent.LVL) - (player.levelComponent.RNK * 20 + player.levelComponent.LVL);

  if(rankDelta > 0) { exp += rankDelta * 2; }

  int killPot = 15 + (5 * rankDelta);

  int atkExp = 10 + deltaLevel/2;
  int killExp = atkExp + deltaLevel + killPot;

  if(skirmish.didHit)
  {
    exp += atkExp;
  }
  if(skirmish.didKill)
  {
    exp += killExp;
  }
```  