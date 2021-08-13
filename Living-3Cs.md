### Living 3Cs

_This document evolves over time. Items marked [Core] are high priority in terms of brief relevance. Items marked [Stretch] are only envisioned if polish time is good enough and the idea has survived by then._

### Movement

- _Inside Menus_: Left/Right/Forward/Backward (Moves between tabs)
- Each page has a camera texture raw image showing a location
- [Stretch] Menus react differently in rooms 
- [Core] Pages change with buttons, [Stretch] Shortcut bindings later

### Camera
 
- Could switch camera perspectives in different rooms (e.g., screen surveillance/monitoring)
- [Stretch]: Arcball on camera screens: Can rotate view by uing the mouse
- Camera centred at the origin, of view, mouse cursor is locked at the centre of the screen 

### Character Actions
  
- Interact Button. Input Binding: Left Mouse click 
- To interact with menu-related objects (raw images, images, camera feeds, vertical scrollviews, nav buttons)

### Creation Menu (Need to make fast, intuitive, rewarding, simple and playful since many creations will be done) [Core]

- To create new colonists:
_The simplified version only has you choose sex, color, head and body meshes/sprites (can be 2D pixelated too), name/nickname, and perhaps main talents/skills. The menu is integrated with the rest of the dashboard OS as a dedicated page. The rest is randomized and hidden in the back:
- Sex, age, height, color, face, torso, [Stretch]: voice? [Core]
- Starting item/equipment (just the one)
- Random starting area?

_Hidden, randomized factors (for AI):_
- Temperament and OCEAN psychological traits, stress tolerance levels, baseline moral levels [Core]
- Skills (Physical, mental, social) 

### Dashboard OS [Core]

- Input Binding: "Tab"
- Exit Binding: "Esc"

###  On Air [Core]

- View of colonist Name, HP, conditions: immune system strength, stress levels, moral level 
- View of colonist portrait icon [Stretch: Face reveals pain/hurt/psych state] 
- View of colonist dead or alive status 

### On Air - Mortuary [Core]

- View of dead colonists Name, age, death cause, occupation, overall contributions 
- View of dead colonists' marked events
- View of procedurally generated obituary depending on above elements, and one line poetry, favourite thing 

### Event log [Core]

- View of active colonists' states / event ticks 
- Scale tick rate with the event object's difficulty 

### Injuries, illnesses, possessions, corruptions, battles, suicide ideation/attempts can occur while working [Core]

- Health and life events are examples of random events 
- All events cannot remove more than 10% of health, unless big injury then scale with object's difficulty 
- Some events occur between players

## Camera interactions and events [Core]

- When a character expires, dies on spot - seen on camera
- Camera zooms on body
- Some time later, garbage collector comes to mop the body away
- Player can drag an item from the dashboard over to a camera feed, and it will drop near the participant in the feed

## Overview map of the games' show arena
- The cafeteria
- The hangar
- The coliseum
- The tunnels
- The sanctuary

## Genomic Tech Tree [Core]

- View of possible upgrades to ship and colonist gene edits 
- Tree of choices: On livestream mechanics mainly
- Death tree: Style of gameplay around sacrificing colonists 
- Life tree: Style of gameplay around healing colonists 

## Reports [Core] - On Hold

- View of old events - archived here 
- Psychological reports – periodic randomly generated psych reports 
- Report generation is influenced/weighted by psych traits in character creation 
- Death / suicidal ideation / behaviour reports 
- Stability rating assigned by psychologist colonist or AI [Stretch]  
- Recommendation to address stressors, moral; advice of success is influenced by personality, moral and stress levels

## Livestream Chat Room [Core]

- All content is from generative neural networks (predictive content from GPT-3)
- View of notifications: colonists who want to speak to the player 
- Random interval, depends on personality, health/death progress, relationship? 
- Can get calls from alive colonists 

- Can talk about life and death 
- Can talk about current stressors/stress levels 
- [Stretch]: Relationship angle. Can talk to live colonists about dead colonists? (simulated by their contributions and personality traits) 

## Events [Core] 
_This section defines a few of the events mentioned beforehand._

- Chat events:
- When colonist hp < 100 && >= 75 [Type: Slight Denial] 
- When colonist hp <= 75 && >= 50 [Type: Slight Concern] 
- When colonist hp <= 50 && >= 25 [Type: Panic] 
- When colonist hp <= 25 && >= 10 [Type: Despair, Major Depression] 
- When colonist hp <= 10 && >= 0 [Type: Acceptance, Farewell, Plead] 

## Death Alliance [Core]

[Stretch]:
- When colonists die, existing alive colonists: 
- Remember dead colonist name (comrade system) 
- Remember main contributions if any 

- Will talk more about death in the next chats with player 
- Can unlock perks for future colonists and themselves 
- When colonists die, the ship gains: 
- New entry at the Mortuary 
- Obituary generated, 1 line poem, recap of contributions 
- Potential new perks to genomic tree 

## Suicide Ideation [Core] 

- Chance to Trigger if repair difficulty (mental, physical) > colonist stats by more than 50% 
- Increases stress, increased by stress 

## Suicide attempt [Core]

- Chance to Trigger if more than 3 ideations (and unresolved by mind room chatting) 
- Successful attempt means death and –15 morale to existing colonists 

## Biological corruption (hidden) 

- Lowers immune system strength for consumers 
- Lowers ship health or defense slightly 

## Disease Events [Core] 

- Chance is influenced by immune system strength 
- Base chance from repair events and demonic encounters 

## Injury Events [Core] 

- Minor: Lower HP 
- Major: Lower HP + immune system strength 

## Repair Event [Core]

- Types: Mental, Physical
- Difficulty: Low, Normal, High (% of each depends on ship destination progress
- Successful: Base chance + Random chance + Weighting with colonist's skills in Mental, Physical + Moral levels
- Successful: Base + Scaling with difficulty reward in ship resources, potential perks 
- Failure: -5 morale, +5% stress levels