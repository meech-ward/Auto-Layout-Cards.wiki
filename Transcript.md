https://docs.google.com/presentation/d/1QPAe-f0IW51PjnfZXOxxp-dsFx1YqAEYGYjZWp0cxUI/edit#slide=id.g1e39ade0ea_0_69

# Transcript

## Intro

So far, we've created our app's layout purely using auto layout constraints. we can change between the compact view and the expanded view by updating which constraints are active at a given moment. Up until now, any change we've made to the constraints have happend instantly with no transition, but this doens't look very nice and can feel quite unnatural. It would be much nicer if we animated this transition.

In this lesson we'll learn how to animate the changes we make to our auto layout constraints.

## Body

### Basic Aniamtion

As we already know, in iOS the easiest way to animate a view is by using the `UIView.animate(withDuation:)` method.

This method accepts two parameters, the duration of the animation in seconds, I'm going to set this to 1 second. and a block of code that contains our changes to the view that we want to animate. All we have to do is update a view in this block, and those changes will be animated. 

So to animate the updates to our constraints, we might be tempted to just put the constraint changes inside this block. And this makes intuative sense, changing our constraints updates the views, so putting the changes in an animation block should animate these changes. Let's try performing all our constraint updates inside animation blocks and see what happens.

### Auto layout cycle

We can see that there are still no animations happening, and the blocks move just like they did before. The updates to the constraints no different. This can seem confusing at first, but if we take a look at what auto layout is actually doing here, this will start to make more sense.

When we update a constraint, we are not actually making any changes to the views themselves. Constraints just represent mathmatical expression that the auto layout engine uses to position views on the screen. When we update a constraint, we are simply updating an expression, not an actual view.

There are two main steps that happen here. First we make changes to a constraint that updates the underlying mathematical expression and any views that the constraint effects get notified of the these changes. Auto Layout also schedules a layout pass to happen in the near future.

This defered layout pass is the second step, it takes the expression and calculates the new positions of all the views effected by the constraint updates and repositions those views on the screen.

This means that the views get repositioned at a later time, after we've modified the constraint.

Updating our constraints in an animation block will just try to animate our changes to the mathmatical expression and not to the views. So i'll remove the animation blocks we had before.

We need to animate the moment when the views get updated by auto layout.

Luckily for us, there is a way to force the views to be repositioned. All we have to do is call the `updateIfneeded` method on the superview of the views that we are trying to update. 
In our case, this is the view controller's view

This method does exactly what it says, it updates and repositions the views that need to be updated and leaves the rest alone. So instead of waiting for a defered layout pass to happen in the near future, it repositions the views now. 

### Animate auto layout

All we have to do to animate our constraint changes, is put this method inside our animation block.

So we'll add a new animate with duration method and put the layout if needed method in the animation block.

First we update our constraints, then force the views to animate to their new positions by calling `self.view.alyoutIfNeeded()` inside the animation block.

Now let's run this app
We can see that our constraint changes are animated.

Much nicer!

<!--### More animations

We are not limited to only simple animations here though, let's see what happens when we try using UIView's spring animation. This method allows us to create spring animations on UIViews.

The spring dampening is a value between 1 and 0
higher values reduce the amount of oscelation and lower values increase oscelation. I'll choose 0.3 to make it more springy

the initial spring velocity is also a value between 1 and 0. higher values create a slower spring animation, lower values create a faster spring animaiton.
I'll set this one half way to 0.5

Now if we put the `self.view.layoutIfNeeded()` method inside this block, we should see a nice spring animation.

-->

## Summary

When combining animations with Auto layout, there are two things you want to keep in mind.

1. Updating a constraint does not update a view so updating a constraint in an animaiton block will not animate anything.
2. Calling `layoutIfNeeded()` forces auto layout to re position any views effected by our constraint updates, so calling this inside an animation block will animate the changes caused by the updates to our constraints