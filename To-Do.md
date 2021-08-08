To-Do:

# Pre-development work
- ~~Analyze resource/requirement costs and technical feasibility~~
- ~~Add a link to the OneNote folders.~~
- ~~Finish on-going pre-development work : brainstorming sketches/low-fi visualization~~
- ~~Finish pre-development work : high level thoughts~~ // This is kind of ongoing

# Development work

### Rapid iteration 1 

High level idea: The character edit menu is replicated and subverted to talk about the meaning and speculative dangers/benefits of GT around death and parenting.

- [Core]: ~~GeneEditing scene UI elements are bound to the dynamic (runtime) instantiation of the player's newborn baby.~~ 
- ~~This could be as simple as swapping which 3D model part is loaded for each member of the body. The rig is the same regardless of any changes.~~ 
- ~~Same logic for baby skin colour changes (materials).~~ 
- ~~The player should be able to preview the baby after any changes.~~
- ~~Extension: Sound effects on each customization and narration to investigate the impact of each customization?~~
- Extension: Narrator AI system? (Version or solution #1): ~pseudo-code~, implementation // This has not been investigated thoroughly yet

- Playtest feedback 1: Pending

### Rapid iteration 2

Address playtest feedback 1 problems. High level idea of version #2: Extra cinematic/narrative layer wrapped around futuristic software. Deepen or flesh out theme through different character roles/immersive or Presence factor. Involve player with choices/interaction with software. Meta/break 4th wall.

- ~~Add placeholder 3D~~
- ~~Add first person view movement~~
- ~~Interaction with the world-rendered baby edit canvas~~

- Playtest feedback 2: Pending

### Rapid iteration 3

Address any pending implementation or issues of iteration 1. Finish its high level idea mandate.

- Experiment/think through the order and sequence of sliders, toggles, content of each UI element and how this impacts the overall meaning
- Experiment with different sounds and voices
- Finish the save system's implications: Puts baby in a pod, can walk to it and interact with it ~~(print info for now - can list the active colonists in a page of the dashboard OS)~~
- ~~Carry through with what it means to "finalize" a colonist/baby in the gameplay~~
- Conversation/consult with other experienced gamers

- Playtest feedback 3

### Rapid iteration 4

## Gameplay Development 

1. ~~Create a new colonist - Submittable – Saved to JSON and Loadable~~
2. ~~Colonist lives and receives events~~ that can improve its health ~~or diminish it~~
3. Colonists often die, until player develops a) tech to delay it, b) sacrifice other colonists to "merge" with a single one 
4. ~~When a colonist receives an event, the player can see the resolution in the dashboard.~~
5. When a colonist dies, its experiences are written down to the spaceship's 'knowledge' page, and others colonists can learn from them. The bodies can be transferred to increase ship health or other colonists health, sometimes mutating their stats and giving perks including related to their own death outcomes 
6. The ship has a health - reaching 0 means game over. Can have over-health. 
7. Repair/Problem events unattended to reduce the ship's health over time, depending on their severity. Fixing a repair event means assigning a colonist to it, which can trigger colonist health / death events (repairs are perilous, and dangerous organisms may attack the colonist whether inside (health) or outside (physical danger)). Simple event-based combat based on the colonist's and the event initiator's stats.
8. The goal is to reach the destination mentioned in the narrative. Distance to target diminishes overtime and is slowed down or even stopped completely depending on impending repair/problem events. Game is won when distance = 0. Events may increase in difficulty progressively the shorter the distance is.
9. Donating/transferring a dead colonist's knowledge and/or health (including to death) gives genetic perks to the receiving colonist

## Artistic Development 
Visual gimmicks and animations that make all the difference:
1. [CORE AND SPRINT] 2D band roller showing the colonists (events, death, repair jobs, etc.) upon creation
2. Or spaceship map
3. [CORE AND SPRINT] Notification pop-ups on death, sounds, camera shake on asteroids/death, coloured event log texts 
4. ~~Cool typeface~~
5. Re-design the creation menu OR/AND add a different creation button on the dashboard to create minions that die more frequently (Major vs Minor chars version)

At least one main expression artistic thing must be implemented fully: 

1. [CORE AND SPRINT - MAKE THIS MORE DESIGNED] The dead colonists form up a gallery in the Death Room 
2. Can be viewed up close and stats inspected, with the event/knowledge transmitted to other colonists 
3. ~~[Procedural] An obituary and maybe a poem is generated for each dead colonist~~ Not the poem yet, but shouldn't be too hard if not completely honest about the tiny huge details about it
4. [Procedural] Colonists can be chatted to - they will bring up past dead colonists and their "heroic repair/problem" resolution deeds, and 
"knowledge imparted or materials given to the spaceship". [Procedural] Colonists mainly speak about death and life, their own and others.
5. [Procedural] Periodic psych reports and some kind of stress therapy for alive ones in the mind chat feature.
6. [CORE AND SPRINT] Alive vs. dead sentiment Facebook wall idea. 

AI DESIGN CONTENT

1. I'm going to use inferkit.com to _generate starting chat narrative with dead and alive colonists_. This changes the meaning of death a lot. It reframes the idea into that of death as understood by machines - how machines will ultimately design a software to interact with death; perhaps by experimenting with life and levers. This gives the idea of just playing around with a lot of levers during creation.

2. _AI portraits_ from pics for colonists? Gallery? Weird random parts?

3. Deep fake news and connection with DEATH. Use fake AI presenter to deliver _in-game tutorials and narrative_. Shakespeare AI in Space.
