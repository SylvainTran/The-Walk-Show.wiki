### Living 3Cs

_This document evolves over time. Items marked [Core] are high priority in terms of brief relevance. Items marked [Stretch] are only envisioned if polish time is good enough and the idea has survived by then._

### Movement

- _Inside Menus_: Left/Right/Forward/Backward (Moves between tabs)
- Each page has a camera texture raw image showing a location
- [Stretch] Menus react differently in rooms 
- [Core] Pages change with buttons, [Stretch] Shortcut bindings later

### Dashboard OS [Core]

- Input Binding: "Tab"
- Exit Binding: "Esc"

### Camera (as main art subject)
 
- Three camera feeds in the "On Air" page, labelled 1,2,3
- Feeds cut when a character that was tracked in that lane dies, and placed is greyed out until a new is created
- Could switch camera perspectives in different rooms (e.g., screen surveillance/monitoring)
- [Stretch]: Shortcut bindings (e.g., 1,2,3) to switch camera lanes' perspectives/views?
- Camera lanes 1,2,3 follow their target

### Character Actions
  
- Interact Button. Input Binding: Left Mouse click 
- To interact with menu-related objects (raw images, images, camera feeds, vertical scrollviews, nav buttons)

### Creator's Bridge

- Youtube and Twitch UI mimicry: can fill out fields: personal bio, donation message
- Can receive donators with displayed amounts, scale with "user-initiated death events"
- Donation proceeds allow the player to give/buy better items to live participants. Somewhat not the focus though
- Donators can make specific requests regarding live participants (public executions, saving graces, items to drop, etc.)
- Should give the experience that one is a live streamer:
- Optional webcam feed lower left or right corner
- Receive notifications of random fan subscribers (as events)
- Random donation notifications too (screen overlay effects?)
- Rules? [Stretch]: Some rules can effect the stream's gameplay? Supernatural interventions?
- Livestream comments (related to what happened in event log, and creation menu -- plausible fakes) directly below the events log for contrast
- Stream chat comments appear fast like in Twitch, also depends on events (e.g., deaths generate more hype)
- "Gooooo" encouragements periodically on events

### Creation Menu [Core]

- To create new colonists:

_The simplified version only has you choose sex, color, head and body meshes/sprites (can be 2D pixelated too), name/nickname, and perhaps main talents/skills. The menu is integrated with the rest of the dashboard OS as a dedicated page. The rest is randomized and hidden in the back:_

- Sex, age, height, color, face, torso, [Stretch]: voice? [Core]
- Starting item/equipment (just the one)
- Random starting area?

_Hidden, randomized factors (for AI):_
- Temperament and OCEAN psychological traits, stress tolerance levels, baseline moral levels [Core]
- Skills (Physical, mental, social) 

## Camera interactions and events [Core]

- When a character expires, dies on spot - seen on camera
- Camera zooms on body
- Some time later, garbage collector comes to mop the body away
- Player can drag an item from the dashboard over to a camera feed, and it will drop near the participant in the feed
- Player can cue live participants about where to go? About between-participants pacts? Cue them about a dead body's loot lying around?

## Death Alliance [Core]

[Stretch]:
- When colonists die, a garbage collector comes to mop it up visually
- Viewers react strongly (Goooo effect): lots of reactions, or almost none extremes
- Nearby participants can have a chance to scavenge an item held by the dead (that's the connection between dead and alive: they just loot each other. Death as materialistic utility?)
- A graveyard marker appears where a death occurred
- The mesh appears as a life-sized sculpture in the arena, scaled depending on achievements?
- Stretch: Heat map visualization of where deaths occur (definitely won't have time this summer, but could be part of the software)

## Overview map of the games' show arena (see who's there) [Stretch]. If not time, provide 2D graphics in the MENU
_Cartesian:_

- Quadrant 1: Forest
- Quadrant 2: Meadow Plains
- Quadrant 3: Tundra
- Quadrant 4: Desert/Beaches

###  On Air [Core]

- View of colonist Name, HP, conditions: immune system strength, stress levels, moral level 
- View of colonist portrait icon [Stretch: Face reveals pain/hurt/psych state] 
- View of colonist dead or alive status 

_Gameplay for the bots:_

The game is divided into seasons, like a reality show (e.g., survivor, hunger games).
Each season has a target system (Pippin Barr) set of gameplay rules: 
- To end a season successfully (channel health is impacted, subscribers/patrons, donators), you MUST have 1 survivor and 3 deaths.
- Each season is broken down in four phases: ~quadrant selection~, scavenging phase, events/show hype phase, recoup/campfire down phase, intermission (subscribers vote for a survivor)

### States

- ~Quadrant selection: When the required number of participants in a season is reached through the creation phase, buttons appear on camera lanes to allow the player to pick a starting quadrant for each participant. For now, participants are not allowed to pick the same quadrants as other participants, and once the cardinal quadrant is picked, the actual sub-quadrant starting location is randomized.~~

- Scavenging phase: When the quadrant selection phase is done, the quadrant selection buttons disappear and the AI will start to roam around their starting location. They can't go beyond their quadrants for now. They Stretch: They "make a base" at a particular location, and refer to it afterwards for some behaviours.

- Survival stage: The focus is on the player's options and their choices, not on the participant's perspective on the terrain. The player is in control - they're not clueless. Player inventory interface/belt opens up, and items start dropping at random quadrants' locations (player should choose frequency? not sure). Semi-automatized process? Events start picking up in random quadrants, for a limited time window, and player can cue participants.

### On Air - Mortuary [Core]

- View of dead colonists Name, age, death cause, occupation, overall contributions 
- View of dead colonists' marked events
- View of procedurally generated obituary depending on above elements, and one line poetry on death on the creation tab, favourite things

### Event log [Core]

- View of active colonists' states / event ticks 
- Scale tick rate with the event object's parameters 

### Injuries, illnesses, possessions, corruptions, pvp battles (it's meant to be about PVP deaths too), suicide ideation/attempts can occur while working [Core]

- Health and life events are examples of random events 
- All events cannot remove more than 10% of health, unless big injury then scale with object's difficulty 
- Some events occur between players

# Extras:

## Genomic Tech Tree - On Hold

- View of possible upgrades to the arena, items (starting equips for characters?), random item drop chances variety/likelihood?
- Tree of choices: On livestream mechanics mainly
- Death tree: Style of gameplay around sacrificing participants 
- Life tree: Style of gameplay around healing participants
- Tech to "re-summon/resurrect" dead colonists as new players? Lineage? Dead bodies put together like abominations in Warcraft? Boosters to existing participants? Salvageable stuff/items from the dead?

## Livestream Chat Room

- All content is from generative neural networks (predictive content from GPT-3)
- View of notifications: colonists who want to speak to the player 
- Random interval, depends on personality, health/death progress, relationship? 
- Can get calls from alive colonists 
- Can talk about life and death 

## Distant future

- Version where an AI completely plays the stream's death and life making decisions