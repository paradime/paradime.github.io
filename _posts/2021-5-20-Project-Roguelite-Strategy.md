---
layout: post
title: Project Roguelite Strategy
excerpt_separator: <!--more-->
tags: portfolio

---
// Gameplay gif

# Why did I make this?

There were two goals that I wanted to achieve in making this game. The first is understanding everything that goes into creating a video game. The second is to actually create a video game that I could share with my friends. 

This game was an idea I had around mashing the deckbuilder, roguelite, and jrpg genres together. Thematically, the game is about experimentation, pushing your limits, and learning that failure can innevitably lead to success.

I used RPG Maker MZ (MZ) because it was simple to learn, used javascript for the engine, and would provide a good base to build off of. Since MZ is written in javascript, it was incredibly easy to share the game with friends through itch.io since they could just play the updated build in the browser.

Project Roguelite Strategy (PRS) was completed over the course of 1 month, April-May 2021.

# What I did

- I designed and created 3 worlds, for the player to explore. 1 Hub for the party setup. 1 Tutorial dungeon with 1 miniboss and 1 major boss. 1 complete Volcano dungeon with 3 minibosses and 1 major boss.
- I created and balanced 8 classes, 7 base classes and 1 alternative class. Each class has 5-6 spells that work in a 'combat rotation.'
- I created a vertical progression system based around pushing the party to exhaustion and rewarding effort. Death is a required mechanic in this game's gameplay loop.
- I created a horizontal progression system for items to allow the player to customize their party based on the situation. This would be similar to a player changing their deck based on the metagame of a format.

# What I built on top of

- All assets such as sounds, UI, character sprites, partciel effects, or environment tiles were provided out of the box by RPG Maker.
- The combat engine is built on top of the existing RPG maker engine.
- Some community plugins were used to implement spell effects that required hooks at the beginning or end of an actor's turn.
- Years of RPG, TCG, Roguelite knowledge and experience. Elements of Final Fantasy, World of Warcraft, Bravely Default, Slay the Spire, Magic: The Gathering, and Dragon Quest are baked in here.

# Game Design

## Core Gameplay Loop

### Gameplay Loop

To understand the core game loop of this game, I need to explain the core gameplay loop of JRPGs, Deckbuilders, and Roguelites.

// use pictures here
The core JRPG loop is 
1. town
2. dungeon
3. boss
4. repeat 

The core Roguelite loop is (roughly) 
1. dungeon
2. temporary RNG progression
3. death or victory
   1. Close loop by losing temporary progress (Impermanence)
4. permanent progression
5. Repeat

The core deckbuilder loop is:
1. Deckbuild iteration
2. Play
3. Repeat
   
PRS tries to smush all of these loops into one core gameplay loop
1. (RNG) Choose 1 party member, get 2 random members
2. (Deckbuild) Configure your party, change any classes, equip gear to complement team.
3. (Town) Spend gold on consumables
   1. (Impermanence) Gold is lost on entering a dungeon
4. (Dungeon) Enter a dungeon
   1. (Permanence) Vertical Progression occurs via xp from defeating enemies
   2. (Permanence) Horizontal progression occurs via finding new equipment
5. (Death or Victory) Fight until death or boss victory
   1. (Permanence) Horizontal progression occurs via unlocking new classes when bosses are defeated
   2. (Impermanence) Consumables are lost upon leaving a dungeon through victory or death
6. Repeat

### Horizontal progression

Items are balanced on a kiss/curse system, so items all items have benefits and drawbacks associated with them. As you get more items, it increases the diversity of strategies that the items can provide. For example, the electric sword deals 1.5x damage to water enemies, but does .5x damage to ground enemies. In a meta with nothing but ground enemies, a regular sword would be a better pick if it's the difference between that and the electric sword.

### Closing a loop

In the above loop, in order to keep the gameplay loop closed between runs, gold is lost upon entering a dungeon and consumable items are lost upon leaving a dungeon for any reason. This causes two interesting side effects. The first is that the players are incentivized to use consumables as opposed to hoarding them (this is a big problem in jrpg play patterns) which will typically extend a run farther than the player expects because of the power level of items. The second is that it creates a link between runs, similar to towns, spend their gold and see how far they can get with this new gold accumulation.

### Multi class design

The biggest variety in the game comes from the multi class design. Each class has its own combat rotation, similar to how a WoW or FFXIV class might play. Learning how each classes rotation plays out and then applying that knowledge to configure your party to operate as a unit is one of my favorite loops in multi class games. In addition, since a player is controlling the entire party, it becomes apparent that classes can interact and play off each other. 

For example, the Hunter class builds up a shot that causes the target to take extra damage (1.5x) for 2 turns. If the swordsman is also in the party, they can hold their resource spender ability, double swing (deals double damage), for this burst window to deal triple damage (2 x 1.5) per hit.

At some stage the party class composition becomes a class of it's own. This means that the class variety can be described in a binomial coeffecient n choose k, where n is the total number of classes and k is the party size (initially 2 but then progressed to 3).

For 8 classes, there are 56 unique combinations. Adding another class creates 84 unique combinations. At the intended goal of 24 classes, you create 2024 total party compositions without equipment.

### Going against the grain

My biggest concern was conveying to the player that 'death is good' as a mechanic. This concept runs counter to all gaming knowledge a player has built up in their game playing career. It's like telling someone to read a book backwards. In order to do this, the first dungeon is designed to kill the party in the first 2 or 3 enemy encounters. Upon death a player will be at their frustrated point and then they're greeted with 'you have earned N xp.' This triggers the realization that progression in this game carries over through death. After playtesting the game with friends. The concept of dying being bad never came up as a point of negative feedback.

### Feedback

Since this was my first game, there was a lot of player feedback. The biggest blind spot I had was around when classes learn skills. Originally all classes learned skills at the same levels (2,4,7,10,15,21) to ensure all classes were roughly balanced at every level. But this reduced excitement as a player would know if they just learned an ability, they probably weren't going to get one soon. At the cost of game balance, I shifted the learning levels around. At the cost of game balance, this caused delight as now, new abilities were a surprise and seemed to occur every level.

One other piece of feedback, is that all characters have some sort of elemental weakness to them. This is similar to the pokemon system of type weaknesses. The Black mage class is actually entirely based around this combat mechanic. However without watching the numbers, there is no indication that attacks dealt more damage because they inherently hit harder or because it was hitting a weakness. I decided to use a spell called 'analyze' which would tell the player what weakness an enemy type had. This feeds into the idea that the player is 'mastering a dungeon' as they won't have to wait a turn to analyze next dungeon run. Currently, this requires the player to remember these weaknesses, but in a future version of the game, I'd like to keep track of that information in a similar manner to Octopath Traveler's weakness UI.

# Level Design

Because the variety of the game comes from diverse party combinations and deckbuilding setup. Level design is responsible for setting up an environment that sets a bar that the player cannot match in a single run. To keep the game in this space, I went with the decision to use a fixed number of enemies so players can learn the different troop patterns and after dying to one, can change their strategy going in the next time.

In addition, to prevent repeating the same encounters over and over again, shortcuts are applied to the dungeons to skip over completed sections. For example, the volcano level is setup in a counter clockwise swirl and a bridge connects the west side of each swirl to create a shortcut after every boss is defeated.

Lastly, I used the camera framing to let players know that certain items existed on the edge of the screen, but they would need to figure out how to get there.

// visual gag

# Gameplay/Tools/QA Programming

## Gameplay programming

RPG maker documentation is pretty sparse and requires reading through the engine code to understand how certain functions work. For example, in order to override the way that speed affects turn order, I had to create a plugin that would override the prototype function [](). 

Other gameplay tools that I had to create involved creating the function to provide partial credit of xp on party death. The function takes the current state of the encounter and tallies how much xp to give the player depending on how close the player was to defeating the enemies. A slain enemy gives full credit, but a damaged enemy can only give up to half credit[](). The half credit is to dissuade a player from just trying to grind bosses and then intentionally die right before they kill the boss. 

### Tools/QA/Balance Scaling

The most interesting challenge I came accross was scaling the game. As a one person team, if I wanted to make a fundamental change I didn't want to have to replay the game and ensure that certain encounters were too hard. In addition if I wanted to add a new encounter, I wanted to quickly determine the difficulty of the encounter allowing rapid iteration on tuning.

I started out by creating a mathematical simulation of a theoretical party configuration attempting to fight a single enemy. The main information I wanted to glean was: Who would win first, the player or the enemy? If the player, how many turns would this take? This was done through a spreadsheet for simplicity initially. 

![spreadsheet view]()

After doing this, I realized that a troop of enemies could be modeled as just a single enemy but taking a ratio of enemy health and defense and boiling that down to a theoretical single enemy. Since RPG maker keeps all of it's data in JSON blobs, it would be farely challenging to be able to scale this spreadsheet to multiple different enemies and run regression simulations against all enemies at once. At this point, I realized it was time to abstract this spreadsheet into a script and innevitably a spec file.

To do so, I pulled out different spell abilities for each class and put them into an [exportable javascript file](). This had a plethora of benefits. First, it made adding new spells easy because almost all spells rely on the [fundamental base physical or base magic damage formula]() so spells could reference other spells without having to copy-paste all over the database. Second, editing spell formulas became much easier since it was in text form, text manipulation is a programmer's bread and butter (if I was working in a team with other folks that needed to create spell formulas, this might not be the best approach). Lastly, I could reference these abilities in other utility scripts, such as [creating test functions]() to validate edge and base cases for different spell formulas. 

Once I had this information pulled out, I created a script that would [simulate different combat encounters]() using values directly from the MZ database. Given this function, I created a new test file that would allow me to [quickly simulate new combat encounters given real game data](). If I changed an enemy's power, health or defense, I would know in seconds if that change would push the enemy power level outside of an acceptable balance range.

All this effort allowed me to create combat encounters in minutes instead of hours. Ultimately, it helped me scale 10x moving into the volcano dungeon.

# Production

I expected scope creep to really hit while working on this game. To combat this, I gave myself a checkpoint every 2 weeks to have a sharable version of the game with a new dungeon and classes. This time crunch helped me focus on what I needed to do to hit that deadline. I leveraged [Notion's]() notebook system to keep track of ideas and game thoughts so that I could look into them later. This ultimately become my game design document. I kept track of tasks in [Todoist]() in order to keep things in priority order. 

# Final Thoughts
## Moving forward

After working in the MZ engine, it became clear that this was an idea that would work. But in the investigation period for the 3rd release of the game, I started to notice that working with the RMMZ engine kept becoming more difficult as overriding functions could only go so far. For the next release of the game, I'd like to learn Unity and port what I have over to unity.

_Future Edit_: While I did take some courses on Unity, real life obligations go in the way and I had to put this project on the backburner. 

## Play It!

If you'd like to play Project Roguelite Strategy, it is playable in the browser here:
<iframe frameborder="0" src="https://itch.io/embed/1038978" width="552" height="167"><a href="https://bryonwilkins.itch.io/roguelite-rpg-demo">Roguelite RPG demo by bryonwilkins</a></iframe>

