### Wed, July 7th, 2021

## The Orientation Session

Today was the orienting session (15:00-16:00) with Pippin and the rest of the group. I had already written down several pre-development ideas on a separate OneNote file using my Concordia 365 account as it was easier to keep tidy there. From now on, I'll try to make a bit more sense in my writing and be concise.

## Design Development

I have brainstormed (see the OneNote folder for more details) ideas for the past week and the following ideas have emerged:

- hunting/survival in the future vs past - different, but same function (feed children) 
- weapons as means to provide? Relationship between parent protector and weapon? 
- kidnapping game (breed and raise other parents' children as spawns from hell) 
- futuristic baby delivery weird game – connection between mother and infant, infant and womb, infant and world 

The desire is to find the main features/likings of each of these points and see if there's anything connected. If nothing is connected, then we could still connect the ideas. Once unified, the emerging idea will seem to be the most satisfying to me.

The most important thing to take from here is the design question: What could go wrong with allowing the parent to have a role in the gene selection of a newborn's future traits? The reflection question is: How would other players choose compared to the player? Reference: Catherine.

Further design questions:
- Character Creation Mechanic in video games – how would this be used to show differences in the future? 
- How are a parent's idea about the best for their children/socially/biologically best connected to their desires? How does those materialized desires relate to existential anxiety and fear or own inner fears? And how does technology enable or disable that? Futuristic sperm bank? 
-> Parent (FPS) walks in a futuristic baby creation DNA shop, selects traits for future child (UI/fake software screen. All very formal and serious. Baby character creation scene). DNA therapy/engineering.  
-> Human vs. Android (Detroit become human) selection? Bidirectional framing Android vs Human. -> Choosing android model features tells about choices made on our idea of desirable children/human 
-> what is the experience of seeing what traits you selected (with money in) come to life? DNA shop scene + Giving birth scene with baby with those traits 

_More raw details in the OneNote folder. (Omitted for clarity and space)_

## Implementation Development

# Tool Analysis

- Unity was chosen to implement the project based on logistical reasons, namely the projected use of 3D and the speed to prototype UI-based screens. It is also the tool that I am the most familiar with so far. 

# Changes

`- Commit 5e1a3fd: I added a scene which displays basic UI elements for the baby character creation menu. This is called a GeneEditingMenu for now, as the speculative technology is supposed to be about gene editing and parenting choices in the future. Well, we have a nice title, a few checkboxes for the baby's sex, and two sliders for desired adult height and skin color. I also wanted to give a bit of personality to the menu so I added a placeholder name for the fake software: DreamBabySoftware (version 1.3.1). Doing all of this character creation stuff inspired from MMOs and 3D modelling reminded me to add a little baby preview screen to the right, which would help the player to make these life-altering choices obviously.`

Thoughts: 

-[Design] This commit was a fantastic foot-in-the-door for the project as it gave me a quick preview on the main feature that I'm interested in: a character creation menu. 

-[Programming] It looks like I'm going to have to bind the UI elements with a configuration file that will contain the settings for the player's newborn baby. This update should be dynamic ideally as there is a preview box to show what the baby currently looks like on the right of the menu (blank image for now). The preview box should show a 3D model that will load the configuration file each time any of the UI elements are interacted with. Attaching events on the UI elements and an event listener in another class should do the trick. For simplicity, there will be different 3D model objects pre-loaded and selected discretely, and for colour-related changes, the change will operate on the materials of that 3D object directly. If this feature is kept, then we will look at whether a continuous character change is desirable next (in a future commit).

