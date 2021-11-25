# Skirmish Play View
Skirmish Play view is the UI that overlays the battlefield when units take some action on another unit.

![SkirmishPlayView (v1)](https://i.imgur.com/n4eNhIW.png)

It's made of three canvases.  One that's a parent window for all the elements, and two smaller ones that draw the healthbars.  These are separate canvases for performance reasons.  In the process of updating a canvas, Unity refreshes the entire canvas whenever one thing changes.  Because HP is going to change so often, it's better to keep those health bars as their own separate canvas, since the other information displayed in the view is static once the battle starts.

## **FUTURE CHANGES**
### Exp bar
- the AwardExpState happens between the SkirmishPlayState and the FinishSkirmishState, and I'll want to award it and change the bar inside of this view.  Since I want it to appear and disappear separately from the rest of the view, I'll probably want to make it its own UI Canvas, not a child of the SkirmishPlayViewCanvas. However, I'll still keep it under the umbrella of this view as it'll only appear while this view is active.

### LevelUp View
- same as above really.  Should be a separate canvas, but it'll appear on this view, so I'm putting this here for now.

### Attack animations
- this is the big missing piece right now.  These are a big undertaking, and it's likely that they'll exist in some placeholder form/state before even implementing actual animations (think stationary sprites like, bumping into each other)  However, I'll want to introduce the animation manager (or some other pattern) sooner rather than later, as a lot of the timing fine-tuning I need to do will depend in part on the animations here.  More on that next...

### Timing issues
- There are a number of issues with the animation timings right now.  
  - The Skirmish Play view appears when starting a scene, then plays the hide animation.  Ideally we want it starting off in the hide position so the player doesn't see it awkwardly sort of load then disappear.
  - The whole attacking/ Skirmish play state is not quite right.  The first attack happens before the View has fully loaded, and there's no clear feedback when an attack has happened (this will be improved greatly when attack animations are added, but there are changes to the Healthbar that can help this too.
  - The skirmish play view clears its data out before finishing the Hide animation at the end of a skirmish.  I'll want to probably use a Coroutine to await the Hide animation finishing so this doesn't happen.

### Healthbar changes
- Re: the attack feedback, I think I'll want to add some kind of scale adjustment and maybe flashing white or something so the health bar has some kind of hit feedback.

### General UI improvement
- the view looks sad right now :(