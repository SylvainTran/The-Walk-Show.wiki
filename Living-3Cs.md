### Living 3Cs
_This document is a living creature that evolves over time. Items marked [Core] are high priority in terms of brief relevance and artistic expression potential. Items marked [Stretch] are only envisioned if polish time is good enough and the idea has survived by then._

### Movement
 
- Left/Right/Forward/Backward 
- [Stretch] To get to different ship rooms   
- To view the stars, colonists 
- [Stretch] Menus react differently in rooms 
- [Core] Pages chance with buttons, [Stretch] Shortcut bindings later

### Camera
 
- First person view, no arms/hands 
- Can rotate view by 365 degrees using the mouse 
- Camera centred at the origin, of view, mouse cursor is locked at the centre of the screen 
- [While in a menu] 2D view of menu overlay, player is not rendered temporarily [Core]

### Character Actions
  
- Interact Button: 
- To interact with death-related objects (dead gallery, sculptures, poetry)  
- Input Binding: "Enter" 

### Creation Menu (Need to make fast, intuitive, rewarding, simple and playful since many creations will be done) [Core]

- To create new colonists  
- Can see costs/benefits ratio? [Core]
- Sex, age, height, color, face, torso, voice? Immune system strength (COSTS here) [Core]
- [Narrative quirks, potential relationship system later. [Stretch] Favorite thing, hated thing 
- Temperament and OCEAN psychological traits, stress tolerance levels, baseline moral levels [Core]
- Skills (Physical, mental, social) (COSTS here) 
- [Stretch] Can choose to start with max 3. perks from past dead colonists/existing ones (COSTs here) [Core]
- To edit current colonists' genes (interact while in range with the world space creation menu, genomic room) [Core]
- [Sister interface idea - if genomic tech tree perks chosen] To kill colonists or decrease their resource consumption?
- Merge with existing Major?

### Dashboard OS [Core]

- Input Binding: "Tab"
- Exit Binding: "Esc"

### Creation / Merge

- Create a new Major
- Merge Majors into a new Major

###  Medical Bay [Core]

- View of colonist Name, HP, conditions: immune system strength, stress levels, moral level 
- View of colonist portrait icon [Stretch: Face reveals pain/hurt/psych state] 
- View of colonist dead or alive status 

### Mortuary [Core]

- View of dead colonists Name, age, death cause, occupation, overall contributions 
- View of dead colonists' overall contributions 
- View list of what colonist's dead body could further contribute to other colonists or ship health 
- View of procedurally generated obituary depending on above elements, and one line poetry, favourite thing 

### Ship repairs [Core]

- View of impending ship repair events 
- Can assign alive colonists to each event 
- Can view progression of repair (%) 
- Can remove active worker from event [Cooldown] 
- Can see repair costs for each event, and directly how each colonist could contribute to it (work benefit, or health sacrifice) 

### Event log [Core]

- View of active colonists' states / event ticks 
- If working, periodically add random event to queue of events 
- Scale tick rate with the event object's difficulty 

### Injuries, illnesses, possessions, corruptions, demonic battles, suicide ideation/attempts can occur while working [Core]

- Health and life events are examples of random events 
- All events cannot remove more than 10% of health, unless big injury then scale with object's difficulty 
 
## Genomic Tech Tree 

- View of possible upgrades to ship and colonist gene edits 
- Tree of choices 
- Death tree: Style of gameplay around sacrificing colonists 
- Life tree: Style of gameplay around healing colonists 

## Reports [Core]

- View of old events - archived here 
- Psychological reports – periodic randomly generated psych reports 
- Report generation is influenced/weighted by psych traits in character creation 
- Death / suicidal ideation / behaviour reports 
- Stability rating assigned by psychologist colonist or AI [Stretch]  
- Recommendation to address stressors, moral; advice of success is influenced by personality, moral and stress levels

## Mind Room [Core]

- [Stretch] Guided by OSCOVA chatbot AI? 
- View of notifications: colonists who want to speak to the player 
- Random interval, depends on personality, health/death progress, relationship? 
- Can talk to alive colonists 
- Can ask for status/thoughts 
- Can talk about life and death 
- Can talk about current stressors/stress levels 
- Can resolve stressor by agreeing to change repair job assignment by motivational interviewing, or fake AI CBT 
- Can talk to dead colonists (simulated by their contributions and personality traits) 

## Events [Core] 
_This section defines a few of the events mentioned beforehand._

- Chat events:
- When colonist hp < 100 && >= 75 [Type: Slight Denial] 
- When colonist hp <= 75 && >= 50 [Type: Slight Concern] 
- When colonist hp <= 50 && >= 25 [Type: Panic] 
- When colonist hp <= 25 && >= 10 [Type: Despair, Major Depression] 
- When colonist hp <= 10 && >= 0 [Type: Acceptance, Farewell, Plead] 

## Ship Repair Events [Core]

- [Types: Minor Injury, Demon Alien Battle, Strange Illness, Repair Attempt Success, Repair Attempt Failure, Suicide Ideation, Suicide Attempt] 
- When colonist progression on repair < 100 && >= 75  
- When colonist progression on repair <= 75 && >= 50  
- When colonist progression on repair <= 50 && >= 25 [Type: Fatal Injury, Greater Demon Alien Battle, Fatal Disease, Demonic Alien Possession, Berserk/Frenzy Illness, Biological Corruption] 
- When colonist progression on repair <= 25 && >= 10 
- When colonist progression on repair <= 10 && >= 0 [Last Temptation, Boss Battle (low chance)] 

## Death Alliance [Core]

- When colonists die, existing alive colonists: 
- Remember dead colonist name (comrade system) 
- Remember main contributions if any 
- Will talk more about death in the next chats with player 
- Can unlock perks for future colonists and themselves 
- When colonists die, the ship gains: 
- New entry at the Mortuary 
- Obituary generated, 1 line poem, recap of contributions 
- Potential new perks to genomic tree 

## Contributions [Core]

- Direct ship health transfer 
- Direct life (complete health) ship transfer 
- Total ship resources generated by successful repair events 

## Ship Events 

- Minor asteroid damage (-2.5% hp) 
- Major asteroid damage (-10% hp) 
- Minor warp drive failure (-15% velocity) 
- Major warp drive failure (0% velocity) 
- Minor shields failure (-15% defense) 
- Major shields failure (-50% defense) 
- Treasure Found (+25% temporary defense, +10% HP) 
- Perfect moral, astounding AI (+30% HP, + 30% temporary defense, + 5% velocity) 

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

## Mutiny event [Core]

- If moral is < 15% for all alive colonists, highest in leadership + boldness + aggressiveness may trigger mutiny attempt to kill player 

## Repair Event [Core]

- Types: Mental, Physical
- Difficulty: Low, Normal, High (% of each depends on ship destination progress
- Successful: Base chance + Random chance + Weighting with colonist's skills in Mental, Physical + Moral levels
- Successful: Base + Scaling with difficulty reward in ship resources, potential perks 
- Failure: -5 morale, +5% stress levels