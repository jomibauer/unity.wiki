# Skirmish Play View
Skirmish Play view is the UI that overlays the battlefield when units take some action on another unit.

![SkirmishPlayView (v1)](https://i.imgur.com/n4eNhIW.png)

It's made of three canvases.  One that's a parent window for all the elements, and two smaller ones that draw the healthbars.  These are separate canvases for performance reasons.  In the process of updating a canvas, Unity refreshes the entire canvas whenever one thing changes.  Because HP is going to change so often, it's better to keep those health bars as their own separate canvas, since the other information displayed in the view is static once the battle starts.

### Attack animations
- this is the big missing piece right now.  These are a big undertaking, and it's likely that they'll exist in some placeholder form/state before even implementing actual animations (think stationary sprites like, bumping into each other)  However, I'll want to introduce the animation manager (or some other pattern) sooner rather than later, as a lot of the timing fine-tuning I need to do will depend in part on the animations here.  More on that next...


### General UI improvement
- the view looks sad right now :(