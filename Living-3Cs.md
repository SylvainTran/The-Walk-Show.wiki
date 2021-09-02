### Living 3Cs

_This document evolves over time. Items marked [Core] are high priority in terms of brief relevance. Items marked [Stretch] are only envisioned if polish time is good enough and the idea has survived by then._

### Movement

- _Inside Menus_: Left/Right/Forward/Backward (Moves between tabs)
- Each page has a camera texture raw image showing a location
- [Core] Pages change with buttons, [Stretch] Shortcut bindings later

### Camera (as main art subject)
 
- Three camera feeds in the "On Air" page, labelled 1,2,3,4 : NEED TO MAKE CLEARER WHICH ACTOR IS TRACKED
- Could switch camera perspectives in different rooms (e.g., screen surveillance/monitoring)
- [Stretch]: Shortcut bindings (e.g., 1,2,3) to switch camera lanes' perspectives/views?
- Camera lanes 1,2,3,4 follow their target
- Action Highlight camera? Clearer view of things in 4x4? Additional fpv? Cycling through views instad of 4x4?

### Character Actions
  
- Interact Button. Input Binding: Left Mouse click 
- To interact with menu-related objects (raw images, images, camera feeds, vertical scrollviews, nav buttons)

### Creator's Bridge

- Youtube and Twitch UI mimicry: can fill out fields: personal bio, donation message
- Can receive donators with displayed amounts, scale with "user-initiated death events"
- Donation proceeds allow the player to give/buy better items to live participants. Somewhat not the focus though
- Donators can make specific requests regarding live participants (public executions, saving graces, items to drop, etc.)
- Should give the experience that one is a live streamer:
- Receive notifications of random fan subscribers (as events)
- Random donation notifications too (screen overlay effects?)
- Rules? [Stretch]: Some rules can effect the stream's gameplay? Supernatural interventions?
- Livestream comments (related to what happened in event log, and creation menu -- plausible fakes) directly below the events log for contrast
- Stream chat comments appear fast like in Twitch, also depends on events (e.g., deaths generate more hype)
- "Gooooo" encouragements periodically on events

### Creation Menu [Core]

- To create new colonists:

_The simplified version only has you choose to cast actors, and reject them. Can choose name and costume/hat for play role? The menu is integrated with the rest of the dashboard OS as a dedicated page. The rest is randomized and hidden in the back:_
_Hidden, randomized factors (for AI):_
- Temperament and OCEAN psychological traits, stress tolerance levels, baseline moral levels [Core]
- Skills (Physical, mental, social)

## Camera interactions and events [Core]

- When a character expires, dies on spot - seen on camera
- Camera zooms on body
- Some time later, garbage collector comes to mop the body away
- Player can drag an item from the dashboard over to a camera feed, and it will drop near the participant in the feed
- Player can cue live participants about where to go? About between-participants pacts? Cue them about a dead body's loot lying around?
- [Stretch]: Roots servers DNS idea? Quadrants are root servers. They communicate between each other somehow?

## Death Alliance [Core]

[Stretch]:
- When actors die, a garbage collector comes to mop it up visually
- Viewers react strongly (Goooo effect): lots of reactions, or almost none extremes
- Nearby participants can have a chance to scavenge an item held by the dead (that's the connection between dead and alive: they just loot each other. Death as materialistic utility?)
- A graveyard marker appears where a death occurred
- The mesh appears as a life-sized sculpture in the arena, scaled depending on achievements?
- Stretch: Heat map visualization of where deaths occur (definitely won't have time this summer, but could be part of the software)

## Overview map of the games' show arena (see who's there) [Stretch]. If not time, provide 2D graphics in the MENU
_Cartesian:_

- NEED TO KNOW WHERE ACTORS ARE, WHERE THEY'RE HEADED, AND OTHER ACTORS LIKE PREDATORS/ZOMBIES/ITEMS
- Quadrant 1: Forest
- Quadrant 2: Meadow Plains
- Quadrant 3: Tundra
- Quadrant 4: Desert/Beaches

###  On Air [Core]

- Quadrants showing camera feed lanes (4 raw images, and 4 more 4x4 raw images)
- Action toolbelt to drag and drop actions
- "!" points that appear periodically to allow navigation/cueing

### Virtual Bar

- All content is from generative neural networks (predictive content from GPT-3)
- View of notifications: colonists who want to speak to the player 
- Can talk about life and death 
- Can gift alcohol to actors
- Random interval, depends on personality, health/death progress, relationship? 
- View of actor dead or alive status / progression/ stats
- View of procedurally generated obituary depending on above elements, and one line poetry on death on the creation tab, favourite things

_Gameplay for the bots:_

The game is divided into seasons, like a reality show (e.g., survivor, hunger games).
Each season has a target system (Pippin Barr) set of gameplay rules: 
- There is a main script to follow written by GPT-J. This is an actual screenwriting script with dialogue, action and location
- Each season is broken down in four phases: scavenging phase, events/show hype phase, recoup/campfire down phase
- [NOT SURE] To end a season successfully (channel health is impacted, subscribers/patrons, donators), you MUST have 1 survivor and 3 deaths.

### States

- Once the cardinal quadrant is picked, the actual sub-quadrant starting location is randomized.

- Scavenging phase: When the quadrant selection phase is done, the quadrant selection buttons disappear and the AI will start to roam around their starting location. They can't go beyond their quadrants for now. Stretch: They "make a base" at a particular location, and refer to it afterwards for some behaviours.

- Survival stage: The focus is on the player's options and their choices, not on the participant's perspective on the terrain. The player is in control - they're not clueless. Player inventory interface/belt opens up, and items start dropping at random quadrants' locations (player should choose frequency? not sure). Semi-automatized process? Events start picking up in random quadrants, for a limited time window, and player can cue participants.

### Event log

- View of active colonists' states / event ticks 
- Scale tick rate with the event object's parameters 

### Game waypoint events

- The player (Host) can drop things on the actors (depending on the scenario): predators, zombies, items, hats (role change)
- Some events occur between players

# Extras:

## Genomic Tech Tree - On Hold

- View of possible upgrades to the arena, items (starting equips for characters?), random item drop chances variety/likelihood?
- Tree of choices: On livestream mechanics mainly
- Death tree: Style of gameplay around sacrificing participants 
- Life tree: Style of gameplay around healing participants
- Tech to "re-summon/resurrect" dead colonists as new players? Lineage? Dead bodies put together like abominations in Warcraft? Boosters to existing participants? Salvageable stuff/items from the dead?

## Distant future

- Version where an AI completely plays the stream's death and life making decisions