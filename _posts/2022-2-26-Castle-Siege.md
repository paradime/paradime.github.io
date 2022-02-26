---
layout: post
title: Castle Siege
excerpt_separator: <!--more-->
tags: portfolio

---
![Main Menu]()
# Why I made this

Castle Siege is a vertical slice of an Action Adventure game using Unreal Engine. I wrote this game because I wanted to learn how to make action games in Unreal using c++ and blueprints. In January I started taking this [Udemy course]() on Unreal Engine. After completing the course, I came up with castle siege as a challenge for myself to prove that I had learned and internalized the concepts taught in the course. In doing this, I used just unreal documentation and my notes from the course to build off of the course project without looking up further tutorials. This project gave me a chance to explore using Anim montages, Anim blueprints, C++, blueprints, and UI widgets without using any tutorials. The course was completed over 4 weeks and the Castle Siege project was completed over 2 weeks.

# What I did

- The UI design, such as main menu, settings menu, pause menu and saving logic.
- Created an additional mechanic of the 'Heavy Swing' for risk/reward gameplay, as well as tuning the combat mechanics, controls and enemy ai.
- Implemented and scripted out a custom boss using inheritance, blueprints, and anim montages.
- I came up with the pressure plate puzzle, created player motivation from coin mechanic, and modified the sample [city of brass]() level to accomodate requirements.
- Wired up the main character using mixamo assets and modified gameplay controls.
- Leveraged inheritance to build on existing mechanics such as creating a teleport and multiple switch pressure plate puzzle.

# What I didn't do

- All assets such as animations, pictures, sounds, levels, and models were free assets that I found either through the unreal store or online.
- The core action combat system based around collision overlaps is an extension of the Udemy course.
  - The pickups such as health, weapons, and bombs initial implementation were from this course as well.

# Programming Interesting bits

## The boss
While I'm not great at action games, I really enjoy boss rush style games, so I decided I would challenge myself to come up with an interesting boss and script out some custom mechanics for the boss. Given the limited animations I had available, I decided to create a ground pound, bomb drop style mechanic. This mechanic was driven via c++, a blueprint implemented event, and the animation blueprint to trigger notifications from the montage. The mechanic itself is 2 part, when it is chosen as an attack, the enemy moves to center of the stage and triggers the ground pound animation, this was implemented in blueprints.

![bomb drop bp]()

During the animation, a few notifications are triggered, one for triggering damage to anything underneath the boss during the ground pound. The other notification is to actually create the falling bomb. Both are triggered in the animation blueprint and they call [these c++ blueprint callable functions]().

![Anim bp]()

To create this, I originally scripted out the boss using blueprint and a small test level to reduce iteration time. After I got the mechanics as I liked them, I ported simple blueprint code to c++ and ported the enemy into the world.

![Test level]()

## Other optimizations

One thing I noticed when setting up the main menu is the game would appear to freeze as it loaded up the first map. I decided to leverage Unreal's asset loading to load the level as soon as the 'start game' is pressed, this way while the player is reading the intro screen, the game is loading the level for them. I used this technique to load levels as a player would get close to a transition volume in an earlier iteration of the game before cutting down scope to a single level vertical slice.

I [leveraged "pointer to a pointer" abstraction]() to refactor some laborious UI code around instantiating the widgets. This cut the overall code by about 100 lines. Lastly, I [leveraged inheritance]() to make small changes to the 1 plate switch and make it into a 2 pressure plate.

# Game Design interesting bits

## Boss

Some problems that arose from the boss mechanic is there originally was no slam down, this would cause players to hug the boss and get free hits in. In order to disincetivize this strategy, I added the jump damage and added a particle effect to signify the damage to the ground. This leads to players laying dodged traps around the room.

Space in the arena is important here. I kept the arena tight to make it so the arena would slowly fill with bombs and the player would be crowded if they were trying to save the potions that are spread around the room. As the fight goes on more space becomes available as potions are used, but eventually the platform becomes crowded. Players may try to 'drag' the boss through the bombs and if they do they'll see the boss will actually blow them up and take damage. In theory this could be an alternative win condition to the fight (an achievement) where the player can defeat the boss without actually using a weapon at all!

![boss bombs](/gifs/CastleSiege/boss-bombs.gif)

## Pressure plate puzzle

When a player exits the first guantlet of enemies, they may notice a gate and a mysterious switch, behind the gate is a new stronger glowing axe. I used this as a way of creating a pressure plate puzzle as a way of teaching the player about the sprint mechanic. The distance of the inner plate is tuned so a player walking would not be able to get out.

![Pressure Plate Puzzle]()
## Level Design

The placement of the first coin is directly in the aggro radius of the first spider. This forces the player into a fight that's seemingly instigated by the spider. This lets the player know this game is about action combat and not stealth or chatting with the enemies.

![Coin location]()

## Feedback

While playtesting the game, coins were just accumulated with no purpose. Players didn't understand the point of them. I changed the indicator to be "Current coins/total coins" to incite exploration and completionism. This caused players to explore and find the hidden room with the pressure plate puzzle. This small change totally changed the way players viewed the coin mechanic from pointless to motivating.

Another issue while playtesting is that players weren't able to figure out how to pick up the weapons and would try to complete the level without one. I added a small UI indicator to let them know when an interactible object is close enough to pickup.

![Pickup UI]()

# Final thoughts
If you'd like to play castle siege you can download it here:

If you'd like to see the code from the game, this is [viewable here]().