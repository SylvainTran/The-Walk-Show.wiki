# Wed, July 7th, 2021

## The Orientation Session

Today was the orienting session (15:00-16:00) with Pippin and the rest of the group. I had already written down several pre-development ideas on a separate OneNote file using my Concordia 365 account as it was easier to keep tidy there. From now on, I'll try to make a bit more sense in my writing and be concise. [Edit: This didn't really happen]

## Design Development

I brainstormed (see the OneNote folder for more details) ideas for the past week and the following ideas have emerged:

- Hunting/survival in the future vs past - different, but same function (feed children) 
- Weapons as means to provide? Relationship between parent protector and weapon? 
- Kidnapping game (breed and raise other parents' children as spawns from hell) 
- Futuristic baby delivery weird game – connection between mother and infant, infant and womb, infant and world 

The desire is to find the main features/likings of each of these points and see if there's anything connected. If nothing is connected, then we could still connect the ideas. Once unified, the emerging idea will seem to be the most satisfying to me.

The most important thing to take from here is the design question: What could go wrong with allowing the parent to have a role in the gene selection of a newborn's future traits? The reflection question is: How would other players choose compared to the player? Reference: Catherine.

Further design questions:

-> Character Creation Mechanic in video games – how would this be used to show differences in the future? 
-> How are a parent's idea about the best for their children/socially/biologically best connected to their desires? How does those materialized desires relate to existential anxiety and fear or own inner fears? And how does technology enable or disable that? Futuristic sperm bank? 
-> Parent (FPS) walks in a futuristic baby creation DNA shop, selects traits for future child (UI/fake software screen. All very formal and serious. Baby character creation scene). DNA therapy/engineering.  
-> Human vs. Android (Detroit become human) selection? Bidirectional framing Android vs Human. -> Choosing android model features tells about choices made on our idea of desirable children/human 
-> what is the experience of seeing what traits you selected (with money in) come to life? DNA shop scene + Giving birth scene with baby with those traits 

_More raw details in the OneNote folder. (Omitted for clarity and space)_

## Implementation Development

### Tool Analysis

- Unity was chosen to implement the project based on logistical reasons, namely the projected use of 3D and the speed to prototype UI-based screens. It is also the tool that I am the most familiar with so far. 

### Changes

`- Commit 5e1a3fd: I added a scene which displays basic UI elements for the baby character creation menu. This is called a GeneEditingMenu for now, as the speculative technology is supposed to be about gene editing and parenting choices in the future. Well, we have a nice title, a few checkboxes for the baby's sex, and two sliders for desired adult height and skin colour. I also wanted to give a bit of personality to the menu so I added a placeholder name for the fake software: DreamBabySoftware (version 1.3.1). Doing all of this character creation stuff inspired from MMOs and 3D modelling reminded me to add a little baby preview screen to the right, which would help the player to make these life-altering choices obviously.`

Thoughts: 

-[Design] This commit was a fantastic foot-in-the-door for the project as it gave me a quick preview on the main feature that I'm interested in: a character creation menu. 

-[Programming] It looks like I'm going to have to bind the UI elements with a configuration file that will contain the settings for the player's newborn baby. This update should be dynamic ideally as there is a preview box to show what the baby currently looks like on the right of the menu (blank image for now). The preview box should show a 3D model that will load the configuration file each time any of the UI elements are interacted with. Attaching events on the UI elements and an event listener in another class should do the trick. For simplicity, there will be different 3D model objects pre-loaded and selected discretely, and for colour-related changes, the change will operate on the materials of that 3D object directly. If this feature is kept, then we will look at whether a continuous character change is desirable next (in a future commit).

# Thu, July 8th, 2021

### Changes

`Commit 8ebc0e7: Binded the togglers for the baby's sex and the sliders for the baby's skin color to placeholder baby 3D model. Changing the sex of the baby through a single click feels like power already. It's only printing it via the console log, but it's binded. Same goes for the baby's adult height and skin color. The skin color sliders in particular are interesting - the continuum of float values that the baby can have seems to do a good job at objectifying (reducing) the baby to a material. I think there may be potential in the act of changing a baby skin's color via sliders, but the whole edit doesn't feel satisfying yet. However, providing continuous values for the skin seems a better deal than selecting individually different color boxes as one usually does in many games, as there is more freedom. I didn't think making the same deal for the baby's sex was a good idea though, that would add to much complexity but it would be entirely possible (e.g., anima/animus). The block placeholder that shows the baby is obviously underwhelming to look at, and I'm wondering if it would be a nice surprise for the player to only see the baby's final look after all the choices are made versus at each step like this.`

Thoughts:

-[Design] I'm not sure I want to be as controversial as to allow a continuous change of the baby's sex via a slider instead of checkboxes as of currently. I decided to keep it simple as is for now, but the sliders for skin colours seem fine. All of the prejudice of race of humanity seems absurd and sad when reduced to an array of RGB values, 256 integers times three. Would the player be enabled to feel the unanimity of human skin colour when interacting with these sliders? I don't think so, but it would be interesting to attach a statistic cue next to the sliders in the line of: "Lighter coloured skin babies tend to earn 15% more in adulthood.", or when seeing a pure black baby "Chances of being perceived as a law offender increased by 10%". Anyways, this isn't really what I'm interested in, but it's there. What I'm more interested in is comparing the player's choice with other players' choices: "Your baby is 16% darker than the average of players." What does that say about your choice? Could such a simple thing be used for scaffolding reflection?

-[Programming] The next step is to add more customization (bindings) for the baby. These would be separate canvas screens (there are only a few in scope, maybe 5 pages). Then I'll need to add the 3D model preview. After that, I'll need to saye the BabyModel's data to a JSON file, and load it in the. next step of the game.

# Fri, July 9th, 2021

### Changes

`05b6df4: Added controls for the gene editing menu, set canvas to world renderer and changed the 3D orientation of the canvas (slight horizontal tilt futuristic effect). Added baby preview. This edit changes the visual appearance of the menu completely. The canvas is now set in world orientation instead of overlay which makes it possible to incline it and give a futuristic or modern effect. The problem of the baby 3D model preview was reframed as a consequence of this - it previously was about embedding a miniature camera scene inside the canvas overlay, but now that the canvas is set to world, the baby's model just simply shares the 3D space with the canvas, like happy friends. The modern feel of this menu makes the presentation less direct and serious (slight playfulness due to the canvas tilt? size of baby model?)? Don't know yet if it's a good thing. Also bundling the baby's customizations per general category (e.g., biological data, socioeconomic status) seemed a better idea than having the player have to go through the whole sequence of pages - if there were 5 pages and they needed to get to page 3 they would have to click next or previous 2 times from page 1 or 5 at worst, and they'd probably forget what each page was about.`

Thoughts:

- [Design] I need to see if adding more categories helps creating the impression of managing/invading a future person's life. I anticipate that I'll need some gimmicks to create the images that I'm after, which is "am-I-crossing-the-line?" and "not-optimal-but-I-should-just-trust-life". Edit1: If I could make the player feel like, "this is a bit too much..." and then make it even worse, "that is a huge exaggeration of what you can do" to "I feel uncomfortable as hell, this shouldn't be possible in the game", then the character creation menu will have succeeded. The feeling that by the time that you're done with the baby creation, you "know" the person that the baby is going to be already is necessary. Then if I added a birthing scene, the player's thought should be like, "what did I do".

- [Programming] Let's just add a few more pages of customization using the same script for PageController. I might have to refactor it to make it easier to extend.


# Sat, July 10th, 2021

Thoughts: 

Adding more customization options seems to be the wrong approach. Is it possible to change the qualia of each customization option? Going depth-first instead of breadth-first? I wonder if adding weird sound effects and a narrator voice over would do the trick. Other than that, I could go weirder and ask the player things like "are you sure it's a human baby?" 

I guess it's about criticizing the choices of the industry a bit here right? I mean, do I care about the size of a character's ear lobe? Their waist size? What about the thickness of their nose? Is it justifiable to add 5 pages of physical customization? Why not 1,600 instead?

I've added sound effects, and narrators reading the wikipedia description of each sex.
While playing with the narrator sounds, the idea of a "fighting editor" came: what if the game had a meta-narrator that served a different purpose than the player's during the baby's edit? Breaking the 4th wall, etc. The obvious reference is Stanley's Parable. The problem to solve is to make the edit slow (most games have you go through dozens or hundreds of sliders/checkboxes) and deliberate to make reflection on the nature of the interaction more likely. It would be interesting if the game did not leave the character editor, counter expectations (most players would expect moving on and using the edited baby for another part of the game). You're wrestling with the edit - stuck there against the narrator, and you need to figure out why he's never satisfied? The narrator questions your interactions in other words?

The idea is then, as soon as you finish editing, the narrator throws you back to square one and reviews your choices, randomly criticizing them based on garbage reasons, and the player thinks that he must find the correct solution/combination to satisfy the narrator but there is never a correct solution. Eventually, the player would realize this and may be prone to think "I can't create anything/I have no control or agency". The key point is that they realize that they have no CONTROl at that point: each combination is met with a problem of some sort, an unintended meaning or side consequence.

For example, a sequence of the story could be:

- _The player chooses a green, tall male baby and hits finalize_
- _The narrator comments, "that baby is too tall, making it hard to hide from predators"_
- _The player goes back and makes the baby shorter and hits finalize_
- _The narrator comments, "That baby is too short, it might get eaten by predators"_
- _The player goes back and makes the baby average and hits finalize_
- _The narrator comments, either on the same dimension but with different verbs / different problem or another comments on dimension completely_

The game either blocks the player from a correct designer baby and keeps the player in the character edit forever (the game lasts 5 minutes at most), or it allows choices to lead to results but to different endings possibly all disastrous, sending the player back to the lab with the same mandate each time. The game for the second route would simply to find all the possible endings, but all are negative.

# Sun, July 11th, 2021

Thoughts:

I wondered about how to make the current sliders and toggles grab the players' attention more, so I added sound effects and experimentally, a little voice over describing each choice. The general inclination is to find ways to deepen how the current choices feel like instead of adding a million customization choices. Moreover, there seems to be a few generative conceptual clicks from the idea of sound and narration - namely a pointless struggle against the narrator, and an extra narrative/cinematic layer on top of the futuristic software.

I forgot to mention that for the narrators, I used Microsoft's Azure neural network based text to speech AI (Clara and the other guy). These two neural network voices sound completely on a different league than the previous generations. Bottom line, they sound almost human which is desirable here, and probably an interesting experiment by itself (Turing test for human voices?)

# Mon, July 12th, 2021

The plan is to continue working on iteration 1. I'm done with some of what I wanted to do with iteration 1 but not to the extent necessary. Then I need to have someone playtest it?

# Tue, July 13th, 2021

### Changes

- [Programming] I refactored the code into a MVP architecture to make it easier to change the code later. The general pattern is event-driven, decoupling most classes and using listeners instead. So far it has been mostly bottom-up iterations, with compositions but not much abstraction or generalization yet. The first example is using the MVC to update the marker for baby adult height, as well as the head and torso meshes.

- [Design] I decided to refer to an article that reported higher user productivity with scrolling questionnaires than page-based questionnaires, so now the biological data tab is a single page within a scrolled view. I've added discrete head/torso choices (and maybe a randomization option on the vectors of vertices of the meshes later to create unique variations?).

- [Question] Should I add a goal to the experience to make it game-like? In addressing the theme of death, such a goal could be to counter a certain disease/problem on the colonized planet etc. or a unique situation belonging to a certain generation. However, this is probably an idea that is unnecessary if I'm going with the narrator-meta-enemy-AI of version 1.


# Wed, July 14th, 2021

Thoughts:

- [Design] The idea of adding meaning to the edits/progressing occurred this morning - I simulated the version 1 and it won't cut it like this. The general idea is to add an overarching frame behind the player's actions. First, to add persistence for colonists in the game : saving the colonists into a database or a JSON file will unlock new interactions over time. The general connection with the theme of death is the goal of reaching a distant planet colony with as many survived humans - these are reared from the "human baby farm" that the player, as the benevolent AI onboard the starship, will care until the destination is reached. This borrows ideas from Caravan RPGs, the survival/farming and the management genre. The game essentially stays a software in the future (the ship's colonist management software).

_The software has different menu screens (perhaps the player will be able to walk around the spaceship too, to interact with colonist pods):_

- 1 The colonist creation screen (what we did in iteration 1)
- 2 The colonist dreamworld (mental link to each colonist's consciousness/mindscape as they remain in cryogene tubes until the colony planet is reached) where the player can meet in 3D the colonist and train/assign work to them as they grow to become adults/of age. Here psychology will be paramount to the healthy growth of the colonists (and perhaps religion)
- 3 The database of the current colonist (to check their stats, age, learnings, diseases/conditions)
- 4 The colonist trait R&D tree (to skill colonists up after they grow in the dreamworld)
- 5 The gene cultivation farm (gene editing over the years of progression require materials)
- 6 Destination galaxy map (starboard)

Important colony stats come into mind related to gene editing:

- Age
- Expected lifespan
- Expected QALYs (expected quality of life years)/Disease free

Education now becomes an ongoing stat in this version since the dreamworld will see the colonists evolve over the years...


# Thu July 15th, 2021

### Changes

I'm adding a ton of psychological variables in the character edit. It feels awful. Just to add to it, I added cardinal sins and the dark triad to the list. Definitely feels wrong already! The only interesting "thing" here is to realize that there may be too much to the list. I wonder how to make it more soulful? I think about cinema and audience a little bit. Maybe this is where I insert the Narrator. The narrator would contradict the player's choices here - put the baby's agreeableness to high and the narrator jams it down to low and laughs at you? Removes the confirm page or finalize button until you do what they want? So the narrator personifies that desire for control, while removing control from the player - the sense of elusiveness. Maybe other things could happen during the edits? The page grows darker... Random FX on sliders, a random plant pot appears and the player must pick it up. Basically opposing/interrupting/contradicting the player would serve a purpose to this stage. While "working" at it, the player constantly gets interrupted. This stuff is version 1, where the player doesn't really go far from the edit page/some hallucinations. However, it's still missing the "good stuff" from gene therapy, mainly disease prevention and other positive things. That doesn't matter too much if version 1 is about the reflection behind character creation in games (but where does death come into play) and version 2 is about the technology behind GT and what it entails supposedly.

The idea about "breaking the designed rules" is like Pippins' game where the king in the chess game leaves at the start of the game. It makes the player think about the absurdity of the game and wonder about their existence in the game, and ultimately, it exposes the whole system. The idea is about countering expectation with surprise and "opposing" or flipping predicted rules. What if that happened? Wouldn't it be ridiculous/weird if it did? Assuming it does happen, what does it mean? This is a bit like a proof by contradiction - assuming the hypothesis, we show that the implication would lead to a contradiction. In this case, making your own choice is not enough - what if you couldn't make your own choice? What if you never made up your mind? Would you just sit there forever at the character edit screen, never to venture beyond the window into the game, to become that fantasy hero who saves the princess? All because you couldn't make your mind about what face or hair colour to choose.

In reviewing _moon_, one of the first "flip it around" games, I think about a few possibilities. Why must the player choose his own character? Why must he be allowed to customize the character and bend it to its will? Does the player truly have that right? (You would say, of course, he's the player, but what does that say about the game? The game is permissive. It allows, but not without responsibility). What if there was a shadow character made after the edit? The shadow character is like the opposed version of your baby's edit, its nemesis. Or what if we showed a bank of unloved, unedited template characters? Those would become the characters in the story - the people that the player didn't choose or "prefer". 

Thoughts:

_The player scrolls down the expected, normal looking edit page and finds a tiny door._
_He gets sucked in it! Turns out there's a living world inside the canvas. The UI of the character editing menu was hiding another world._
_The player walks around. They find a lot of tiny sumos characters wrestling with each other!_
_There are corpses of rejected outcomes everywhere. It is truly hard to attain a high IQ, one of them says. I'm a cucumber!_
_Another slider is blocked by a bush stuck in the middle. You can't move it. Same goes for the fridge on the middle of the sideroad!_
_Very, very hard paths. Then the player needs to fight. They wake up in an apartment toilet in Manhattan. There is a super hero wearing 
a costume that breaks through the window and he points the finger at them._
_Then you end up back at the Pods. There, the pods are tilted towards the player. They're smiling widely. The pods are sleeping humans._

This is reflexive - it talks to the player actively. It forces him to enter another plane, literally. It makes him/her realize that they _are_ in another plane, after all. How dare they forget? It is desiring to interact, more than passively listening, as in version 1 where I only listed sliders and checkboxes to play with. It must enter the dream world.

So the tiny door inside the character edit UI menu is the new conceptual click. It generates a cluster of general ideas: embedding pocket worlds or scenes inside the UI, making the screen a journal of some sort. The journal of a creator - or player. One must choose to be either, not both. That is sufficient. Lots of design and art, opportunities for stories and strange characters to meet. The characters urge the player to take responsibility.

Experimentally we can also see if it's interesting to add citizens to that pocket world - making characters is adding new NPCs to encounter! The story/encounters are defined by yourself. What does this entail? What data structures and algorithms will be involved in this journey?

# Fri, Jul 16th 2021

I'm working on the transition between version 1 and 2. While I'm doing that, dropping in the 3D environment made me think about the idea of visualizing artistically the "behind the scenes" of creating a character and dropping it in a virtual world. Creator/creature. The game would display a split half screen for each - or some form of relationship between the two sides. Garden pocket worlds.

### Sun, July 18th 2021

### Changes

- [Art] I added the models for the space station and colonist pods. 

- [Design] I added the interaction of the player with the creation menu in the world. Side note: Sliding the camera's vertical FOV values can create a hyperspace effect; along with the star skybox, it's an interesting combination.

- [Programming] I refactored a few things. 

Thoughts: 

- [Reflections] In talking about death, the dynamic relationship between creature and creator comes to focus.
The conceptualization of death as the expiration of the biological limits of the creature invokes the tragedy of the creator, whom by causative origin would have something to say/do. In-game, this means that there could be another lens to view the design: the Creator's lens. The nature of the player as the originator / creator of virtual NPCs (colonist, babies, etc.), expands the narrative framework as one that is relational between the player itself and what it created. However, most games have the player both being the Creator and the Creature. That is, the player is fully aware that they are creating future playable entities. Another set of games will have the player create AI controlled bots, such as in Quake or Unreal Tournament. So playing with this future role playing may be interesting. In desiring to speak about God or to create a kind-of virtual religious experience, one could manipulate the relationship between Creator / Creature in its gameplay components to evoke a metaphor or expand the image of God vs Man's components.

Another possibility for the current iteration is to create a sequence of pages in order to tell the story of Creation. Instead of having all the pages in one, the pages could be split across the story making it a goal to get to the fuller end of the creation menu, component or slider by slider. Along the way would be visualizations of that creation process?

- [Edit] There is specifically another kind of death, the spiritual death. 

# Mon, July 19th 2021

Thoughts:

Today I'm trying to tie up the last commit to make it more coherent. Namely, I've still no clear idea what to make of the persistent babies made during the creation menu.

- The babies are persistent.
- Something about creator/creature in relation to death and birth is appealing to me.

Assignment: BACKTRACK and get back to first intentions; make a tree of decisions so far with associated commits

# Tue, July 20th, 2021

Thoughts (backward commits analysis):

The last 'On Track' commit was on Tue, July 13th, 2021. I somehow started making different branches of design decisions after the following commit:

Commit a0d5ca4: `Added scriptable object for 3D assets; Adde base async JSON save syst…
…em; Added base tooltip system; Added base identification tab for the newborn, and initial psychological parameters; Added stats for the colonist; Changed the design of the view (monochrome). This commit is a transition between version 1 and version 2 of the game, while adding a few small game systems mentioned in the title. The main one being the save system, which allows for data persistence. The shift comes from realizing that version 1 seems a bit contrived? I felt the need to add a narrative framework around the game to make it more of a "complete" game experience. This is entirely subjective, but also related to my interests in creating a more accessible, marketable game of its own. I'll have to watch out for the scope and feature creep, but for now, it seems the fake software will have a few more pages outside of the newborn edit, and work around the theme of death and parenting in a more holistic way. At least that's the intention.`

This commit was when I started blending the first version, which is only the character edit, and the second version which includes an extra 3D layer around the software. Why did I feel like adding that layer? I think I was concerned about the dissatisfaction of the character edit. Just before that, I had added sounds and narrator to certain toggles in an attempt to address those perceived issues. I hadn't play tested yet, though.

Commit a0d5ca4 had the save system started and the tool tip system added. The next commit:

Commit 77d4f0e: `Added base psychological traits editing choices; Added FPS starter; Added greybox placeholder space station 3D environment; Moved the character creation UI in there; Put starfield skybox. I added base psychological traits for editing belonging to trait theory the big five. Basically a really supported view of lifespan and personality development. Not sure how it's going to play out - pretty complex to deal with, but I'm curious to see how it might be used in game design? So far I haven't played a game with explicit editable psychological variables, except DnD traits. Aside, I've added the WIP 3D space station and colonist pods that I'm modelling in Blender, along with a starfield skybox to make it like it's in space. I also imported the starter FPS from Unity to be able to move around. The design issue is whether the Presence and immersive factor of this extra layer is worth it. I appreciate the sci-fi-ness of seeing the character creation UI float in air like a holograph though. The next issue will be to make it raycastable/interactable like this.`

...Was also trying to address the perceived lack of the character edit through adding more variables to the editing choices (contrary to what I had observed would be a bad idea in the conversations page) and the start of the 3D layer from my ideas of version 2. Basically, I got a design block there and I have been stuck on it the past few days.

The next is the last commit: 

Commit 6c907b7: `Added world-space interaction with creation menu (overlay vs. world); Added player states; Added player reset location scriptable object. This commit brings together the newborn edit menu of version 1 and the placeholder 3D virtual world of version 2. Speculation is that it generates new conceptual clicks from making the player play as a double-entity : Creator and Creature. This would enable interesting play around metaphysical aspects of gameplay, to be generalized for any creation-endeavor that happens in-game, and ultimately create an artistic metaphor for Man vs. God components outside the game, which is the intended desire.`

I mentioned a new conceptual click, something about the Creator and Creature angle. It seems a bit silly now; why do we have to forget stuff so easily? [MDM] Could the designer be a cursed amnesic? I vaguely remember the excitement I had about the idea. Something about potential exciting gameplay involving multiple views... The main interest was in the metaphysical aspect of the gameplay that the interaction with the menu in the 3D world could evoke or enable. Ultimately, the desire was to connect it with my biased interests in the Man vs. God theme, which is probably why I was enthused and forced myself in that direction.

I'm particularly interested in what happened on July 14th, 2021 in the process journal.

`# Wed, July 14th, 2021`

`- [Design] The idea of adding meaning to the edits/progressing occurred this morning - I simulated the version 1 and it won't cut it like this. The general idea is to add an overarching frame behind the player's actions. First, to add persistence for colonists in the game : saving the colonists into a database or a JSON file will unlock new interactions over time. The general connection with the theme of death is the goal of reaching a distant planet colony with as many survived humans - these are reared from the "human baby farm" that the player, as the benevolent AI onboard the starship, will care until the destination is reached. This borrows ideas from Caravan RPGs, the survival/farming and the management genre. The game essentially stays a software in the future (the ship's colonist management software).`

`_The software has different menu screens (perhaps the player will be able to walk around the spaceship too, to interact with colonist pods):_`

`- 1 The colonist creation screen (what we did in iteration 1)`
`- 2 The colonist dreamworld (mental link to each colonist's consciousness/mindscape as they remain in cryogene tubes until the colony planet is reached) where the player can meet in 3D the colonist and train/assign work to them as they grow to become adults/of age. Here psychology will be paramount to the healthy growth of the colonists (and perhaps religion)`
`- 3 The database of the current colonist (to check their stats, age, learnings, diseases/conditions)`
`- 4 The colonist trait R&D tree (to skill colonists up after they grow in the dreamworld)`
`- 5 The gene cultivation farm (gene editing over the years of progression require materials)`
`- 6 Destination galaxy map (starboard)`

`Important colony stats come into mind related to gene editing:`

`- Age`
`- Expected lifespan`
`- Expected QALYs (expected quality of life years)/Disease free`

`Education now becomes an ongoing stat in this version since the dreamworld will see the colonists evolve over the years...`

Here I sporadically outlaid the plans for a radical departure from version 1, which I then called version 2 (and kept calling it version 2 after that, so it was somehow cognitively fixed by that point and solidly distinguished from version 1). I believe one of my personal problems methodologically is that of a lack of concentration in my design history. If I lag too much in the implementation of a feature arising from a design decision, and if I feel that I need to update my design somehow in the journal, then it is likely that I will start adding details or problems/decisions that aren't necessarily grounded in the "real state" of the project. I need to somehow keep focus on the most important thing and to avoid this, I would benefit from mentioning a priority, no-brains-required todo list at the end of each session for the next session to pick up on immediately. That and to explicitly remind myself of the biggest stake and direction I had chosen and enthused during the last session. Most importantly, I think, I should just delay making any new design decisions UNTIL I completed all the implementation of the previous design major decision. 

In conclusion, I'm not done with the life editing menu just yet. Once I'm done with it completely, then I should get feedback on it and test it before I decide to invest any more design that is beyond the version 1's scope. Specifically, I will take a look at my todo list again and make sure I completed everything from iteration 1 before moving on (it's a bit of a spiral though): Playing with the meaning of the character edit by changing the order of buttons, content of buttons/sliders/toggles in order to influence the overall image. Finishing the persistent aspect and reflecting about how to extrapolate it in its current direction, finishing the newborn preview thoroughly, making sure that the whole thing is cohesive?

### Changes

- [Programming]

- [Design] It's not metaphor friendly, the UI for the character edit. Not in an obvious way, at least? Hard to make an organic connection with something sensual and mechanically satisfying. Furthermore, I need to distinguish the needs/options between GT for current people, and GT for newborns. Idea: it may require deeper insight on the context of the tool. If such a tool was ubiquitous, it would have economical repercussions immediately, if GT was privatized. The connection with monetary gain for each change could be important. To show how an individual's lifespan might change with each change might be a way to show a different meaning, that of privilege or the absurdity of paying for edits? Basically, the high level idea is now about monetizing death.

- [Design] This means adding a cart summary page, notification about item added to cart, adding a futuristic money resource, and adding a cost to each edit. Also an estimated lifespan improvement notification/label? 

- [Observation] In many games, character editing is a cash shop thing (real life money feature). Here the customizations would cost virtual money - but it would be interesting if the costs were attached to a real website's shop...

- [Thought] So the parallel website would show you what you could buy, what others bought, and perhaps the whole thing would create a meta-game effect? How could a website influence the gameplay and create a feeling that you are editing yourself in the future? 

- [Design] ~~An idea to make the interaction feel more organic/impactful is to connect any changes in the character edit to an animation on a model (the actual patient coming in, or the baby in the newborn pod). Shaking the screen, with some painful screams?~~ Nobody would use a self-service gene editing tool if it was that painful!

~~- Death Whisper App / Embedded: If something happens to someone in the network, it alerts the others and they remember that~~

- [Grim] On a side note, if the idea with the character edit doesn't work, then I'll just consider it as a failed experiment and move on! That is, focus on other aspects of the game.

- [Thought] Played a bit of XCOM 2. GT is discussed in there as well, although it's more of a narrative theme and upgrade mechanic. The lots of custom soldiers getting promotions and then dying on you make you think about death a lot. Also replay-ability. I hadn't thought about the fact that character editing probably incentivizes replay-ability and emergent narrative (the characters make up their own stories, aren't defined by a set story).


### Wed July 21th, 2021

Discussing the idea of playing any software in a different environmental context (providing the player different information/cues/feelings) is interesting to me. The idea of bringing up the same tool/software but as you walk around, in different rooms... Maybe the software reacts to your location? But backtracking to the idea of software UI being holographic/AR/spatial enabled, that would justify adding a layer of walking around. The software follows you, not station/static anymore. Connection with remote/presence/locomotion.

The idea of a database management software in relation to the colonists that were created came to mind.

Sorting, filtering, searching... These things could be playful, and made to connect to some kind of meaning? Order by most likely to survive? Some fake AI worker comes in and grabs the 10 most life-able babies from your database each Tuesday? 

I quite like the idea of using sorting/searching as these are known techniques in CS, and they can be used potentially to create meaning in this context: the act of sorting becomes scary if you know that the list will be used to gather up/collect/group the most likely to survive/fitness ranking etc.

## Meeting 2

We talked about people's games - I enjoyed hearing about others' projects and to get some feedback on mine. Pippin said that a cheap way to make it more expressive would be to generate stories of what happens to the colonists. Good stuff about generations here too!

Madeleine mentioned Spore, which has a very extensive character creation. Lots of discrete choices, and the idea of God and evolution stuff.

I kind of lean towards a mix of making it cheap and making it complicated for the fun of it - you would tend for the babies (they don't instantly become adults, right?) and the materials to feed them are exchangeable / re-assignable by you. You could "track" their progress and decide where to re-allocate the materials depending on projections (fitness scores?) - starving off or killing off some unlucky babies on the way. Then it would be all about death - make it an economic death? Fake database - with CRUD operations - kind of UI for this. The cheap part to trim the scope would be the "results" of each operation. No need for fancy stuff here like animations, etc. Potentially.

_Dreamworld_

The growing babies plead/beg you to let them live and see the end of their journey. But they don't know that you only plan to use them and kill them off for materials for the next new babies! Or they just get to live a happy life after. But, under the constant fear of death, they beg you to let them live!

_Mini-game?_

A software that kills people by using their IP address... Defend yourself from attackers... Death Note Software... (Okay, probably not. But a completely different direction would be a _killing software_ weapon.

_Alteration_

An embedded death-tracing software... Elite soldiers in the future wear it. It simulates deaths, and optimizes by choosing the least likely path to death. Detects fatal injury-causing objects from the environment. Focus on the word _path_. A path for the baby: life or death. What are its paths... The database decides...

_Beauty of Life and Death_

- `Death dotes her sister`
- `Who walks on fragile high heels `
- `Made only of glass that glimmer`

The interface of the software that creates the colonists could have a sister interface -- that of death, permitting to kill things... including the colonists... CHARACTER DELETION IN GAMES! IT'S MURDER!

### Thu, July 22th 2021

- [Programming] Today I put up the input interaction system for opening and closing the dashboard OS and made sure it didn't conflict with the in-world UI triggers (there's only one for now). I had to learn how to use Unity's new input binding system but it was surprisingly easier than expected. For now I'm still using an event-driven pattern and trying to avoid mutating too many states to simplify debugging, and scaling across different game components.

- [Design] I'm at the point where I need to design the core gameplay other than the character edit. Keeping in mind Pippin's advice for being cheap (I wasn't crowdfunded 50k for this game), I'm going to try brainstorming a few cheap ideas. The ones I have in mind currently:
  - A drag and drop enabled hearthstone UI board when the player opens the dashboard OS: allows ordering the current colonists in terms of... this is the part I'm unsure of. Managing a fake database was the idea of this part of the software--if there are only four colonists at all times, then it will be a kind of one-to-one managing of a small team of colonists. The opposite end is a much bigger, generated database of colonists, but that would take away the point of editing characters one-by-one, unless it's supposed to grow indefinitely. Micro.
  - A much larger list of colonists to trie, but with the choice of now editing a lot of them for various results through the character editor? Though the point is death, the angle could be massive genocide or sacrifice? Macro.
-[Design] For scope, cheapness and for more personal interaction opportunities, I prefer the micro for now. It seems the macro would turn the experience into an actual database simulator management game, which gives me a cold feeling. Prototyping the micro version needs a few requirements and details established... The point is to give the aura of "death" in this part of the experience.
I want to give the player the impression that each colonist's life is fragile, and that they are skirting on the edges of life, or flirting with death constantly. The feeling of walking on eggshells? Predatory death? First, the colonists grow like plants.

Let's say there are four colonists. For each colonist, there is a set of parameters that are vital for its survival (either a target weakness, or fatal condition). A fitness score is calculated... after the character's base stats are setup already (we are editing the result). This makes each character a combination of procedural and user-generated. The player can only increase as long as they have enough resources on the ship, and the ship has its own health/fuel to maintain.

A few sketchy ideas:
- Option #1: [Fitness statistics and procedural growth]
- Battle: fitness depends battle performance <- player can spend resources to edit genes for battle skills/talents that can be helpful statistically? Likened to sport and randomness performance in a match?
- Health: fitness depends on health <- player can spend resources to edit genes for diseases/healthiness in a preventive or corrective way?
- Option #2: [Graph] Da, Jo, Bin, and Koo. Upon the player creating them, they are put together in a common graph. Each wants to survive - to survive is to reach the end of the colonist's character creation path, sending them off successfully on the colony planet (happy cheap ending here). The user-defined parameters each define a value that needs to be matched or exceeded, like the filling of a progress bar. But to reach each value, a resource material is consumed from the player's colonist hatching ship. Too much consumption too quickly, and the ship runs out of fuel, and it's game over. Thus the colonists have to generate a resource to fuel the ship, which they do by reaching each desired value in the graph. However, there are four colonists at all times. If one colonist attempts to fill a node's target value too intensively, then the others won't have enough to meet their own target values... [Thoughts] Doesn't sound fun yet.

Survival is at the hand of the player ultimately? 

### Fri, July 23th 2021

- [MDM] If I plan something, it will likely not turn out the correct way or as intended. I have then wasted design resources on speculative design - but I want to materialize the designs concretely. The most direct way to do this would be to design incrementally in a hacker/tactical and planner/strategical way both. I start generating limited options from the last iteration only (that is they have to branch from previous choices). At each pass, I estimate the likelihood of continuing down that path by testing minimal changes to the design and program. That is, I start by implementing the core experience first. What are the minimal things for it? Then I implement it, and then I ask myself if I reached the objectives of the experience. If so, I stop and backtrack to polish previous steps, if not I continue to revise existing branches. I ask myself what are the next branches?

- [Programming] Needs to figure out if the colonists are added to the scene at the end of the character edit, or always loaded upon querying the database/printing all the colonists in the dashboard OS. Since we have a finite and small max number of colonists which is 4, we can just store these in an array. First, we check if the player has enough resources to create any character. If they do, check if the max n of colonists is not reached yet.


### Mon, July 26th 2021

- [Reflection] I watched Cosmic Sin on Netflix yesterday (B-list sci-fi about quantum bombs and Bruce Willis, nothing to see there) and one of the characters said something along the lines of: "Killing culture is like killing creation itself." That made me think of changing the contents of the editing menu into a more abstract, culture theme. This speculative software could be about a "thought experiment" machine, that would simulate cultures and create them, which is likely to involve generations of colonists living out possibilities. If culture is the new baby, then killing a culture is... I don't know. That sounds complicated, but interesting, unfortunately. 

- [Design - Reality Check] First, I only have about a month left, and so far I have a working UI with data bindings to a mesh object and a save system. Secondly, I have a working first person controller and colliders that allow me to interact with the UI in world space, for some reason (this path has a lot of potential, but may be out of scope and out of brief?).

- [MDM] Perhaps one of the flaws of my approach so far has been in over relying on written thought experiments. Almost always, the concept _just sounds good_ on paper, like fiction, but then feels completely different on a gameplay level. That's as expected, but there is a different result in trying to make meaning using language for meaning, and in trying to use language to communicate design intentions. But why can't I tell that as I'm imagining a concept? I want to think more about this, but I need to get back to my prototype.

### Stupid idea
I already have a file called "colonists.json". But I don't have a file called "deadcolonists.json".
deadcolonists.json: Used to load a gallery of dead colonists in the dashboard OS. Perhaps also how they were killed by the player or by events?

### Tue, Jul 27th 2021

The following isn't a new idea thread but the culmination of my brainstorming and realistic assessment:
- The colonists can be chatted with through the dashboard OS interface, in the Mist Room or database.
- There is a cooperative, mixed procedural algorithimic personality and lifespan parameters - health/fitness - combined with the simplicity of the user's defined parameters through the character edit
- The content of the chats are themed on life/death, the colonists' fear of death and cues that they might die / at risk to die soon
- The User can potentially save colonists from death from reading chat logs with the said illness/death cues, at the expanse of Materials
- Dead colonists will be remembered by colonists in the same group / generation (max of four at all times for now) - mentioned in chats sometimes, might influence their outcomes too
- Dead colonists will be salvageable for Materials for keeping other colonists alive longer, and this also influences the chat discussions about life and death and cannibalism/consumption

Art:
- Beautiful, sorrowful statue of twins representing a Dervish dance of death

### Boring but Useful Scientific Papers

I was reading an abstract about what advanced Cancer patients wish for: https://link.springer.com/article/10.1007/s00520-016-3260-9
I'm aware reading stuff like this is pretty boring and "anti-art" but for some reason due to having to do it for work, I am starting to find it to be a valid tool to generate relevant ideas. The seduction is probably that the ideas would be based on actual, real life data, so the effect of doing an art work on it would probably end up very connected to people's realities. Plus, all those papers are just wasted if nobody uses the knowledge, so why not? Not that I would continue doing this necessarily, but again, I had to do so for the other RA work, so it is just life. The results of that paper are interesting:

`Median age (interquartile range = IQR): 56 (27–83) years. Age, sex, ethnicity, marital status, religion, education, and cancer diagnosis did not differ significantly among the four groups. All patients were able to complete the GWG and/or LOS. The ten most common wishes identified as very important by patients in the first and second test were to be at peace with God (74 vs. 71 %); to pray (62 vs. 61 %); and to have family present (57 vs. 61 %). to be free from pain (54 vs. 60 %); not being a burden to my family (48 vs. 49 %); to trust my doctor (44 vs. 45 %); to keep my sense of humor (41 vs. 45 %); to say goodbye to important people in my life (41 vs. 37 %); to have my family prepared for my death (40 vs. 49 %); and to be able to help others (36 vs. 31 %).`

Potentially, seeing / gathering death wishes from colonists who are terminally ill or about to die could be something in the game.

Seeing Pippin's link was also pretty interesting. I think that's where I kind of felt tempted to focus more on narrative expressivity.
Thinking about it again, I think when Pippin mentioend the idea of the "cheap ending", it kinda responds well to the idea of not necessarily needing/wanting to do stuff with the character after creating them (submitting is enough). Of course, the journey with custom characters is awesome but it's out of scope mainly, hence the whole mini-scope on the character creation thing.


### Wed, July 28th 2021

The To-do page contains the new iteration's goals. It's hard to program something without having clear ideas, so I tried to make it clear. I might go a bit over 60 hours but since I'm practicing more advanced programming and development I see it as training and portfolio development now. The idea about death is now around this spaceship maintenance idea - life and death are balanced like the repairs needed on a spaceship in a destination towards a better future.

The current solution to my earlier design problems concerning the character creator's lack of expressivity is to add "artistic surrogate" components to the game. Colonists that die trigger a generated obituary/poetry to pay them tribute for their contribution to the spaceship's and other colonists' welfare. There will be death-themed dialogue and 3D sculptures. The onion design will be to make everything feel like it's death themed, while creating new colonists, and managing dead colonists to help those alive will be the core experience. Colonists are dramatic and confused and panicked due to this strange world. Like a space soap opera. The name of the game is now tentatively:

The Surrogates


### Thu, July 29th 2021

- [Design] Revamped the fake OS. It now has a clearer game design function in terms of being a fake _spaceship OS that deals with death through the game actions it provides to the player_. For example, the goal is clear: to reach the end of the _Highway_, which is explained in-game further, by providing a distance in miles left to destination. The ship health and repair events make sense given it's a ship maintenance OS, and at the same time they're game design functions too: the health is what the player focuses on keeping above 0%, and repair events are the player's focus or what they do.

-[Design - Name change] The "database" is now the _Med Bay_. If this is something I like, it may change into the _Vocabulary Bay_ later (weird thought experiment version analogy)
- The "Mist Room" is now the _Mind Room_, where speculatively the software allows talking into the minds of a simulated dead or alive colonist for ... content. May occasionally get "Colonist X wants to speak to you" red notification alerts.
- _Genomic Tech Tree_ was added. This is where the player makes meaningful choices about upgrades to the ship and colonist genes that can be played with. Sense of playful progression representation
- _Ship Repairs_ This is what the player mainly deals with to keep the ship alive. This is represents the problem space for the player. The player assigns colonists to work on things to repair as they break down; colonists may get injured or into space collisions with cosmic demons there, and hopefully catch fatal diseases or even die (so that the brief is met)
- _Event Log_. That's where we cheaply (Pippin's idea) see what happens to the colonist as they work on the ship repairs or while they are on offline duty! 
- Reports - that's where old event logs get archived. Also where potentially the hugely liked "Fake psychological reports" may end up. Hugely like the idea of psychological reports from previous time served at Correctional Services Canada, and Mass Effect 2 had such a system that was really satisfying to me
- _Ask Gortana a question_ Experimental chatbot feature. Not quite sure honestly. The AI angle is hot as hell but I want a solid core gameplay first.

### Artistic Surrogates

This is a core part of the experience: having bits of expressivity that makes the brief happy (and myself. And Pippin probably.)
- Fake colonist obituary with small poem "headlines" about their contributions and dreams
- Death sculptures
- Sad violin and piano music
- Interesting death themed chats with alive - and dead - colonists in the Mind Room. Meaningful if the colonists are still alive and about to die functionally (low health), and weird if they're already dead

### Fri, July 30th 2021

- [Programming] I implemented the clock event system. Because I want to get to testing what happens to dead colonists, I added events that are more or less lethal. Fatal Injury, Battle Event (not an actual battle system, but leads to dying more), and Disease Event. Abou the battle one, the game doesn't deal with the battle directly, just the aftermath (and before) consequences. It's just meant to say that game battles is a way to die (quickly) - might appeal the meta on games in general this way. I'm using it as a way to get to the interesting part, which is the procedural counselling or therapy that will be possible for such colonists - via the Mind Room (chat). The chat will be themed after death in general and death in video games.


### Tue, August 3th 2021

The last changes are pretty pivotal and they create momentum/snowball/generate conceptual clicks. The software _remembering_ data seems critical now to address the problem of what to do with the characters created. Focusing on how to _use the data on the dead_ seems to be promising. All functions aside, the specific gameplay forms and core experiences have yet to be centrally defined, beyond the general idea of surviving on a spaceship. In essence, the gameplay is like a strategy, tactical caravan RPG with crafting and survival elements. (MOBA/Merge games too apparently). The theme is deep space exploration/survival of mankind. On the side, the expressiveness is not satisfiable yet but I need to take care of finer details/trees instead of forest to get there. However, lots of laying out were necessary, which probably means I might have overscoped a bit again. However, it's not too bad as I now have "software" that remembers the living and the dead, and it's not really out of scope to read files and display their data. What to do next is what. I laid out paths in the living 3Cs for that matter. It seems easier to focus when I'm not thinking about the journal though - just technical stuff sometimes clears it out.

## Making it out of the woods

Really need to get to obituary generation, mind chatting with the living about the dead using the software (now a telepathic spaceship motherboard OS hellbent on self-preservation of life forms/organisms onboard) and psychological reports. How to make these functions' forms interactive, playful and expressive? That's core.

## Possible Developer's Block Breakthrough!

I was washing the dishes and I started imaging an audience laughing at what the player picked for their character edits. From Shakespeare's A Midsummer Night, some mischievous fairy. From there the idea of re-imagining the seriousness and coldness of the spaceship into a speculative entertainment device used for space tourism, a Theatre Circus Space Tourism Software. The player must entertain four hosts, these hosts stay at rooms aboard the spaceship and "need to be entertained". So the player sends minions to the occupy themselves and repair the spaceship and most of them die in a gruesome way, against the laughter of the Shakespearean Space Tourists. The device... is to make the player self-conscious during the game?

- Parody of life/death themes in video games focused on entertainment?
- Things that die so easily
- Gestures of entertainment, to serve whimsical, bored guests from a Shakespeare tale
- In space
- They comment and accuse: depending on the moment of inception of their personality, they must be pleased
- They look - They point the finger - They laugh hysterically
- (they are whimsical and bored)
- They are _important_ guests - They desire to refresh their remniscience of life and death by looking at things die
- Space Hotel Rooms. _Dance, Dance, animations_

The core experience: The player feels like they are a _Theatre Dance Tourism Spaceship Hotel Circus Software_ Slave to serve the Four Guests of Venus/Othello/Deep Origins/The Cinema of Life.

### Whatever I End Up Doing: Three Core Design Problems

Here are my design problems that require practical and testable solutions:
1) Disconnect between Character Edit and Dashboard OS
- The former feels too slow and involved? Thematically disconnected too?
2) The core player experience is still fuzzy
3) Not completely sure how to connect alive vs. dead colonists

Addressing these should also reframe the scope a bit. I need to formulate a plan with these in mind tomorrow (this week).

### Sat Aug 7th, 2021

Commit: `Added obituary generator cut up technique; Added med bay's mortuary on portrait click handler; Added Exon Regular typeface to most texts components; Added auto-save on application quit to update registry and dead colonists; Save now includes eventMarkersMap and lastEvent babyModel fields; Added serializable dictionary to hold the events map; Added character achievement system; Added creation menu input field validation; Fixed various UI layout anchoring problems; Fixed wrongs done on dealing with UI menu triggers. This update adds a lot of fixes and adds the first major artistic thing (obituary generator), and the typeface. Various fixes to UI layouts in the game. Pretty important commit.`

The content of the text generated plausibly from what events the colonists went through, seems to start telling a story and it gives a small feeling of aliveness. It's not exactly random as it's counting the frequency of events and taking an array that represents the theme of that events, but it does feel coherent and satisfying. The typeface also help make the thing come more alive. Small gimmicks like that are to be the main currency, it seems.

It also feels pretty great to finally have understood the anchors of the UI so that the thing displays properly. The event system being able to be persistent is also going to open a lot more ideas of previous iterations.

- [MDMA] It seems old ideas are chipped and built again on top of newer ideas, and older ideas that seemed bad take a different "concrete" turn when it's time to implement them, where I am in the technical implementation. The ideas need to be hammered down - they feel general, vague and undirected, like a loose nail on a board, until a real connection is made between the words and the visualization and interaction with the implementation itself down the road. When the nail is hammered inside the block, other nails next to it seem to appear like lost siblings - sometimes rusty and neglected nails also seem to be more tempting to hammer down next.

I am trying to notice the gut intuition or sensation about the project, through implementing older ideas. It seems confusion is easily generated when thinking too far wide and spread ahead of the technical details. They need to be hammered down first and to see the tree for the forest once in a while is important. Laying down some ideas is the step to take before calling the designer in and making it juicy - adding design and art layers around the simple, same functionality made by the programmer, revealing the lost tuna in the salad sandwich. It's crucial to play around with "tangible ideas" some more. And then, with enough time maybe there's going be some luck and off to spot something fortunate and weird. Something that must have some kind of deep feeling to the artist himself. I need to feel pleasure and love for it to work, in the end.

### Playing with the mind room

I added the event log in the first place because I wanted to see the aftermath of creating a new character. There is vestige and echo in the ensuing stream of event-called data. The frames draw themselves madly so that the player can read one or two lines about what's going on - I wanted to keep it brief. The problem may be in the language itself - "damage taken" and "battle" is likely to associate with games like pokemon. I could change the wording into something more related to the theme - closer to death and sci-fi. It's also that I want to add the Shakespearean stuff, but that line is because I see the character creation becoming a "character conversation" rather.

If the creation becomes conversation, then it's possible to finally get rid of the unsatisfying sliders and toggles that I put in the character creation. Going back to concrete nails - thinking of adjusting four characters' appearance, and a little bit of their personality, but they could be personality archetypes going by literature : Titania, Romeo, Macbeth, Iago, Lear - each could be fixed variations on the Queen, Knight, Rook, Rook, King abandoned idea from before.

Fixating on life vs. death though, I contemplate the simple ideas: click to create, watch it die in the back. For making trees that die, any number of metaphor can be about dying. Ars Moriendi, walking backwards from the dead spirits...

### The sentiment wall

The idea of a graveyard - not grapeyard - is already implemented in the Medical Bay's mortuary. Merging and mixing up conversations said by the live and dead is most concrete and simple. The mind chat canvas has a few vertical layouts in it - I made one of them about the sentiments voiced by the living and dead as they go. The living express procedurally generated lines of English about their desires of deeds (events), or fears of dying according to remaining HP. The dead are pulled from their list and express regrets or wise counsel to the living. Lines of the living and dead are intertwined in the same Facebook-like UI wall, with names and timestamps next to them. Watching those should be interesting, if there is also typing animation and font to match - and a proper UI kind of sci-fi futuristic hacker look to it.


### Sunday Aug 8th, 2021

Design-wise, I am facing the following problems in the short run: Not a lot of time to generate a lot of narrative contents, but text is essential with this idea.

I can brainstorm like crazy, but I as I looked for a solution, I came upon an interesting neural network inference API (no ML knowledge required, only uses a JSON endpoint) that allows AI generated content production. It's totally free and no attributions are required, and after a few tests, I saw that it does an amazing job at generating brief texts about death and regrets of life! So I'm going to edit/design around these procedurally generated death briefs and use them in game. Now the meaning is altogether different: AI teaches the player or creates a surrealistic interesting opportunity to reflect about death and life regrets when the words are straight out of the mouth of a machine (that copied humans by scraping millions of web pages). So now the project is about experimentally researching how to use AI content generated media to design new experiences.

The second AI thing is a fake AI news presenter video - same thing here. I could experiment with adding that fake AI presenter to guide the player in game tutorials and frame the narrative context.

Yet another thing is the use of deep fake AI portraits. I'm still obsessed with portraits, but didn't know AI could animate old photos! This could potentially be used in-game too.

To extend the project, if I could connect the end point of the inference API to the game, the player could in essence have ad hoc AI generated  dialogues with the dead or alive NPC! Like a chatbot. Should keep the experimental agenda happy.

Anyhow, those ideas are very much in-scope and offer a cheap and also experimental solution to my design problems and time constraints (less than a month). I'm very curious to see how this will go now. It feels that the ideas so far led to using these AI things, strangely. Really like the premises.


### Mon Aug 9th, 2021

So the tool I've been using, InferKit, is based on GPT-3 (OpenAI API). The use of that and VINCI to generate AI presenter tutorial clips prompted a redesign of the theme of the game. 
The new version of this game connects news outlets and an AI world trying to understand the meaning of death by creating new robots and almost killing them off. 

Some changes:
- The theme is a weird "Creator Reality Show With an Audience", where Life and Death are the show's main objects of interest
- Colonists become "Materials"
- Med bay becomes "On Air"

I've added camera "lanes" (from MOBAs) to track the creation of new Materials. It's supposed to be a visual design gimmick to show simple animations for events and deaths, and also to give a "reality show" vibe to the experience since that is what it is about now.

### Wed Aug 11th, 2021

Alright, it's the final form. It's set now. I know because I feel satisfied about the concept every time I open up the project. However, it took me a month and a week to crystallize the final concept of a life and death "hunger games/CREATE A CHARACTER / KILL A CHARACTER LIVE cinema/tv show". There are two "main selling points": the weird "death captured live on camera" tv show concept, and the AI stuff: All the narrative content is either fully AI generated (through a prompt, now using MODEL: GPT-J-6B neural network to generate inferred text, because it's open source and free compared to InferKit) or cooperatively edited with my own ideas. I believe this is weird and satisfying at the same time, and experimental enough (I think?).

I have various bugs to deal with, but I removed a lot of the bad scoping that I had around walking in 3D-- now the 3D comes to the player through viewing and watching, two relevant technological phenomenons today with Youtube and surveillance based geo-political interests. Therefore, the speculative software is now relevant for those reasons, and connects death as a form of future entertainment on media. This is already seen in weird crimes that people (esp. young ones) already watch through videos (Luka Magnotta decapitating someone live, it was considered a "bragging feat" to have watched it completely). This media angle is both relevant and sinister/disturbed, so it's perfect for the project, and at the same time we get to test out fancy AI content design stuff, which is also scary and relevant.

The first commit today details the changes associated with this entry.

### Thu, Aug 12th 2021
***

From the releases/tag page on github for v.07-pre-alpha:

> This release sets the foundation for the final form of the project, which is a more integrated version 2 and 3 of the project. It reverses the need to move in 3D space and lets the world "come to the player" as they become observers of their creations, through camera render textures placed in the UI and in various places of the game world. The cameras also follow the characters alive.

> Design-wise, the death and life texts are entirely generated by an open source version of GPT-3 (OpenAI), or cooperatively edited with my own touches.

> Technically-wise, fixed and solidified most of the UI problems/layout placements required for the game to work.
> The character registry was removed and the search for UUIDs in the loading of some pages are more efficient due to avoiding to look at the whole character registry like before.

> The vertical layouts in each page scroll correctly and the canvas are scaled and should be fully resolution independent through the canvas scaler and anchors setup in each canvas elements (layouts may not be not device independent yet). Happy to move on to the experimental, next v0.7-pre-alpha release which will target camera features more closely...

### Fri, Aug 13th 2021, 8:33 AM

Just a throw away note to say that I've been mostly lost in my heads the past couple days (or weeks), been thinking about... nothing in particular and just getting on from day to day. That sort of fitted with needing to just deal with technical stuff growing around iterations 2 and 3 (leftovers, really, with a bit of an itch for vengeance). However, for some reasons the clouds are getting out now as I'm getting around the end of my summer vacations and getting excited about going back to school in person. It's also probably because I'm doing away with old ideas for this project that seemed to hold me back or maybe constrain me too much. 

A good example of that is the need to think in terms of UI/software. Oddly this really has done me tough, although usually technical constrains help creativity. But for some reason I end up expressing a desire to be spatially exploratory when and if I'm using an engine like Unity (3D). So I think there was a bit of a clash there. Ironically I listed "ease to prototype UI" as one of the core analytical reasons as to why I should use Unity. Yesterday I realized how complicated the UI system in Unity can be (they're even making a new system...) and how many things can be complex and go wrong on you, down the road. The graphic raycaster in particular was an insidious thing - it just comes bundled up innocently when you create a new canvas game object, and for me at least you don't really think much about it. After all, who has time/desire to read all of the components' technical documentation especially with Unity's charming documentation? Anyways, that made me think about how important it is to _not_ assume understanding how something "intuitive" (I need to click on the UI, of course it needs a raycasting system somewhere) something can be when the project's needs scale up and you windup using it incorrectly somehow (that seems to be recurrent). Another thing to say is that so many complexities I hadn't anticipated caused me to spend hours refactoring things - just not thinking about what I would really need to save for the player's components down the line ended me making changes that took hours. Before the characters were just models, and now they are also game objects due to the latest version's requirements that they are actual walking entities - but changing how they were stored and retrieved from the save system was insidiously hard! There was _too much_ separation of concerns in this case, stupidly. 

Another thing that held me back a lot creatively was too much reliance on the initial idea of the character edit. I made myself want to extend and make it work no matter what (sunken cost fallacy?), and it burned me out to just think of it that way. When finally I saw another better opportunity (one that was good), I could discard it and feel free again, at least temporarily. But it was easier to not hesitate to cut it off, because I saw something better come up within reach. For the creation menu, isn't it more generally fun that the player 'doesn't know' about what the characters are going to be (hybrid randomization is fun in this context?) and then deal with that in-game? Defining parameters in advance is more reflective of my own tendencies, probably, but when I _think about the user_ they probably don't want that here, especially with how I treat the characters (they so easily die - that's the focus).

Anyways, I felt like updating the journal in a more extensive manner regarding the latest committed changes and why exactly they are: most of them address the problems I listed before. I changed the way the player interacted with the creation menu because there was no clear or intuitive connection with death in the act of moving in to the world canvas. I wanted to make elements "closer and tighter together", and that was reflected in my choice to scrap off the psychological and talents' pages and even reduce the rect transform's width and height of the creation menu so that it becomes a tiny thing - tiny here that I wanted to also associated with a "speedy/quicker" process of interacting with the action of creating a new character. I also placed the menu next to the events log to make a clear contrast with what happens with them. The fragility of life and death is much more quick to realize like this - that's why I did that?

I gotta say that the current aesthetics of the UI is very modern and geometrical. For some reason that makes me feel guilty? Most games really like the pixellated filter to mimic ps1 era graphics (maybe sometimes conveniently hiding lack of skill and/or time to produce realistic graphics, and that's perfectly okay). There's a charm there, but in thinking about a speculative future, I wasn't sure how to approach that. It's interesting to map the desire to create a game _for today_ and in terms of _today's relevance/grasp_ and not have to worry about what in reality games in the future _could be graphically_. After all, there's no reason to think that games need to become infinitely more realistic, although they will in the industry probably. But the concepts are still the same - they don't have to be part of that concept of the future, maybe.

Anyways, the last big changes are around the camera lanes. Why that? I suppose I wanted to put more attention on ways to make the player _watch_ life and death. Most of that choice comes from realizing how all of that creative act could _be_ a show - it's all work to someone to make these character edits - wonder what people couldn't pay to want to watch on twitch these days? People watch people watch other people, literally. It's insane. So the connection and angle with death was clear at that point to me - it's probably a good idea to talk about that relevant thing of today - streaming software - especially seeing how media is important with death. Everyday news report more deaths and tragedy, and it's become somewhat desensitized? The most extreme example of this is watching live executions from certain areas of the world, and sometimes even in our own towns' famous criminals. Not wanting to make it too serious, but I knew there was an opportunity there with the state of the character creator and deaths' disconnect problem still begging to be solved. In the end it comes down to that: something had to connect the problematic dots, and the live camera feeds seem to do the job. Watching someone die live? Being the person interacting with the possibility of seeing someone die? AIs trying to understand death through generating data sets of death events, free of public scrutiny? That's what it is now!

It's also true that watching things move is immensely gratifying by itself, and I wanted to exploit that in connection with the deaths and creation ideas.

### Random materials research increases luck? Decidedness in relation with deadline anticipation?

A side note on how impromptu searches often increase luck in finding a conceptual click. How long in general does this take time to occur too, and at what timing in a project if situated against a deadline horizon? How does the deadline provide or modularizes the opportunity to search for "luck materials"?

### Using the dead to scavenging items, as colossal monuments (tributes, just an oversized sculpture of their model with in-game obituary), and using Camera as Art

The main vehicle of art in this project are by far the camera feeds embedded in the UI, now. How to use cameras artistically? That I should ask Pippin about. I recall his game where he cut off the camera angle to watch Marina's face, and then a close-up on the player's tears. Also an older idea bout 3D sculptures of death now comes around with simply putting the mesh of a dead participant in the arena in an "oversized display of sculpture art". So like the camera feeds may pick that up and watch the dead's meshes in-game, through the camera feeds. Other participants still alive may pay homage when passing close by?

### Putting a webcam feed of the player himself in a corner like a real twitch live stream?

### Twitch UI elements mimicry

I started adding some stream-specific UI elements basing myself on Twitch's UI. The Viewer LEADERBOARD strikes me as particularly imbecile and interesting - it's been since a state of things that viewing other people is gamified competitively in public? Damn. How could this be put futuristically though? Need time to imagine which I don't have, but could be a different game. Also relation between player and spectator - top donators could ask the player to execute some participants in public for their entertainment and refusing would be a risk to lose their donation statuses?

### Sat, Aug 14th 2021, 1:46 PM

### Keywords obtained: streaming, watching, reacting

Hmmm... I need to ask Pippin about UI metaphors related to the keyword 'streaming'. As in a waterfall and also a data stream, and a livestream.

After changing the language inside my pages to that of "stream related", I'm thinking about adding "wavy stream motion" animations and sound effects to UI (the UI subtly moves like a stream?), a background waterstream and cricket sounds, and maybe for the arena, traps like siphons and sand pits.I'm also hearing a siren (a water siren, not a "siren" as in a cop's siren) singing on death events. A siren's voice singing a lullaby, to be consistent with the rest of the generated content, some AI generated lyrics and singing voice? I'm keen about hearing some tune anyways.

### Generating song lyrics and music

The player observes the life forms dying and dancing with EDM music in the background. Eva-D for "Eva-death" and her alter-ego AI, Eva-L are the only composers for now. Unlock more songs by playing the game...


### Sun, Aug 15th 2021

So I replayed the game a few times. I felt that watching the characters walk around, die and become statues kind of lacked something sparky... I added a bit of context information to help reframe the experience into something more "guided"? There is a sandboxy feeling to it, but it occurred to me that I still hadn't connected the character edits with the rest of the game as much as I wanted to. So now I'm working on expanding the concept of the reality show with "seasons", which would make creating characters kind of embedded in a "timing wagon" in the game. I was thinking about Pippin's idea (way back probably, not sure if still relevant) of target vs source systems. 

I'm kind of waddling around in the source system right now -- adding meanings, deepness in terms of symbolic connections and stuff. DEATH IS REFRAMED AS DATA/INFORMATION. The last commit and the next ones are adding rewards related to death - AI music around the machine's view of death, AI poems and lyrics (open mic declarations), death sculptures/tombstones when things die. These are "progression" things to unlock - and they function as source information too, since they are the content / theme's vehicles. But gameplay-wise, they're things the player aims to unlock and that makes them targets. Death is a gameplay element to unlock freebies, and items to help characters survive.

It's hard to tell whether it's OK without a few elements in - animations, FX, and such. Heck, I could end the project right here and polish for the next two or three weeks. But I felt the resulting experience lacked tangibility or continuity. I'm biased towards trying to make a side income with my games in the future, so I'm sucking it up? I apologize for being like this.

The idea of adding a target gameplay set of rules - like enabling a victory condition to be 3 deaths and 1 survivor each successful season - would actually be fun. It kind of anchors the source ideas around something the player can rely on in the gameplay's mechanics or "anchors". I sketched up a few things. NOTE: The point is not really the thing - it's the relation between subscribers' feedback/reactions and the player's choices awkwardly framing around that web. I guess the targets are what I'm conceptually trying to work on, by working on what the player can do (TODO include pic here). THE CORE QUESTION was for me, why would the player want to cause deaths in the game? We had a problem - why would they want to create things that are born to die? I could put up a gallery of the dead or make a "birth form to death form" game, but I was hungry or obsessed by the cameras and survivor reality show idea as targets. Looking at it this way: Why would they create characters that die almost instantly? This led to the expensive idea of making the player care/be attached to the characters. They observe but survival is passive. Why live at all? Why even bother? Because you can get subscribers, of course. You can be popular, and you can be in control. This connects using the source system of framing DEATH AS DATA/INFORMATION, and also using that source to generate PLAYFUL TARGETS, hence the following systems:

### Grids

The game world is divided into four quadrants (cartesian). Each quadrant is themed after a season (FALL, WINTER, SPRING, SUMMER becomes MEADOW / PLAINS, TUNDRA, FOREST, DESERT / BEACHES), and each quadrant is further subdivided into four quadrants, numbered like levels in Super Castlevania 4 or Mario: 

- 1-1, 1-2, 1-3, 1-4;
- 2-1, 2-2, 2-3, 2-4; 
- 3-1, 3-2, 3-3, 3-4;
- 4-1, 4-2, 4-3, 4-4 

CAMERA as art is the goal - the camera should capture watchful moments, and camera angles show enough for each quadrant, but you can switch to the characters' FPS too.

This map can be represented as a 4x4 matrix in a two-dimensional square array, for a total of sixteen grids. 

### Seasons

The seasons are subdivided into four stages. Each created character does this, by the player's choice:

- Choose to move to quadrant 1 to 4 -> Can't die here
- Scavenge for food in the quadrant's subzones (establish a mini-base) -> Can die here
- Events/Freeplay/Sandbox -> Can die here
- End of season recap/Intermission -> Can't die here

### Channel's subscribers vote for favorite survivor

At the intermission phase, the subscribers/patrons/donators vote for any of the three characters that the player created at the start of the season to be the elected survivor. They also therefore vote preference for the other three to die. Not sure if randomly or based on some criteria.

The player earns more points for trying to make that character survive during the next season, but can also potentially generate hype if they die. But they don't have to obey, obviously - but if they don't, it may cost them that particular patron, and that reduces the channel's health along with their donation money. The first season doesn't count. So the player has a target goal - try to make choices based on making the character survive.

HOW DOES the player curry favour or make sure a particular character has a better chance to survive? By providing gifts from the sky. ITEMS. You click on a raw camera feed and the game drops that item near the character in that feed. To keep it simple - here's the connection with the subscribers and MONEY: Subscribers vote for deaths, deaths generate hype, hype generates channel donations, and donations give the player choices for buying items for potential survivors. So death FEEDS the living, but DEATH was a choice, and DEATH was money. Anyways, not going to go too weird about it, but I think there's potential here. Alright, so we have a core game loop.

- Deaths generate hype, generate money, generate subscribers, generate source and target elements/information (music, open mics, etc.).
The dead generates information about something -- generates items materialistically to help the living, and generates art (death sculptures, music, open mics)
- The living lack of death implied by the survivor/living each season generates information too: anxiety, guilt, about living. The living reflects bias and choice, hard work, etc. etc.

With enough information, more AI-presenter VIDEOS are unlocked. These tell the story behind the game's world. They unravel connections... story... the player's identity and role... It's supposed to be mysterious and interesting. I've already setup the video page with EVA in it.
So you create a star, and that star is picked up by the Foundation.

### Moment to moment

Without some element of time, reacting to events and making choices to pick up a certain event happening in any of the quadrants' sub quadrants (the player is cueing / nudging the participants to their next move), it could be weird. Each event has a time window to occur, and after that time window disappears, the event disappears. So the player must decide against pressure of time, and do so simultaneously with four characters across all camera feeds showing all the cardinal quadrants. At the same time, they receive subscribers' notifications about what hypeful things could be desirable? The main experience is doing all those things on the camera lanes with the subscribers screaming/reacting at the back. The stream is the host's game. The game is about generating death-generating information to teach AI about what death means, and this is done through "survivor" seasons and moment-to-moment calls to help, deny or mislead season characters in each quadrant, by using items that are gained through previous deaths.

### Tabletop

Through the camera feeds - the game looks like a table top board game now. It even functions kinda like one too with its set waypoints. Wonder if I'm in trouble.

### Wed, Aug 18th, 2021 10:40 PM

Yeah. I added support for assigning characters to a specific region of the game map as intended, and events that were once only logs now also come up as buttons on each camera render texture. They also disappear after a while. The bits are coming up together slowly. It's very clear that the jukebox's page music is too important to ignore. I also feel like moving the contents of the 'Creator's Bridge' page to the 'On Air' page, to make it look more like a livestream. But it would _frame_ the experience further, as Sabine would say. However, it's true that having to switch tabs to read the event logs would kill the timing factor that is wanted in the first place - especially the live stream's chat comments from the subscribers. So I'm thinking of adding an optional button to make it appear on and off around the edges of the screen.
The subject of icons is also there - I added placeholder black circles (that would fade in and out later) for the UI action events for now, but just thinking about the effect of icon design is making me wonder how much a complex experience can be resumed to pretty buttons.

I'm probably going to write about the weirdness of feeling tense about not wanting to making a game that sells and making it for the sheer work that's being put in. Anyways, I'm getting there I think, but there's still quite a lot of work to do. These little systems are way worse than they seem - even adding method pointers to UI click events can be insidiously tricky. Seems like all the stuff has to be at the right place. Luckily, I haven't gotten too much trouble yet. Next iteration will be adding some signs and feedback to what's already there, finishing tying up the UI action events, and finally adding the fake livestream's subscribers/patrons/viewers in the chat next to the camera feeds.

### Thu, Aug 19th, 2021 10:37 PM

The character creation disconnect problem was finally solved - it's now reframed as CHARACTER AUDITIONS. As in a play with actors. Past ideas come up from their abstract generality to more concrete concepts (I think this came from my previous Shakespeare actors idea/desire). This made sense given the reality show and the need for "actors" or people willing to die for the benefits of generating data for the AI overlords. People are auditioning, making the character creation process semi-automatic (you can cast or reject auditions, these come from pre-randomized stats but you can alter the stage name for example).

Further than that, I need to now focus on phase 3-4 of the actual host game (in-game events and intermission stage where people vote for a survivor). I also put in the JSON corpus files (from cart 263) for interjections and emojis which will be useful for the live chat bot reactions. I also made a default music to start at load (EVA-L DOPE LIFE) as I couldn't do without the music anymore. Starting to worry a bit about the need for art and design signs and feedback soon.

### Tue, Aug 24th, 2021 10:40 PM

It's been a while since I wrote anything here! I've been pretty much building most of the game in the last few weeks! The ideas seemed to be more coherent and accepted by myself after the one month mark, in this project.

I was chopping off our overgrown apple tree today (21 years~ large) with a steel saw, and I noted a few things. It's easy to begin and end sawing a big chop of wood. But at some point the sawblade gets stuck in the deep part of the cut - the friction from either side of the blade makes the sawing very useless. It's like sawing at nothing or air. There is in fact a chewy part inside the wood (at least the one I was working on) that is resistant to sharp cuts - but it was more useless to continue sawing from that deep cut than anything else. Once I had the idea of flipping the piece of wood around, I was done in seconds after sawing the outer end of the same cut from the exterior - a part without any friction. For another branch, putting the wood at an arched angle where there is nothing below the point of cut is much more powerful than trying to saw the same piece laid out flat on the ground. The power used is that of nature's gravity - that is also the same story.

Maybe it's the same with creative projects. At least mine. Sometimes the experience is to flail uselessly, coding away at nothing around a problem that was never meant to be solved. Or sometimes it's a genuine problem, but it's no man's lands. It's deeply coded already but there's too much friction. Too much noise and resistance. So that's when another perspective should be regarded. To flip it around from the exterior, and saw the outer end of the same problem from another angle, or another version of the same problem but simpler. And to use libraries cleverly is to use gravity's power. It's really interesting to observe nature, and cool, I've put nature watching in my project.

Project-wise: Lots of changes. It's too much to list really, but the concept down to the language of each page in the game's dashboard UI was reworked over and over again. What was a ship now became a staging audition and reality show - then a speculative streaming software of the future where robots audition other robots to livestream their finality in order to contribute to the Cloud's database knowledge of death and life. Bots trivialize death still by casting actors to die, and comments in the chat do nothing but instill a sense of vulgarity and ridicule - much forced to be like past humans of our time. It's up to the player to gain some humanity in social dialogues with the "death actors" of the reality show, if they are willing to chat with the player too. EVA-D, the mother AI of the operation, tests the player by warning them at the beginning of the game against socializing with the "materials" in the streaming. The story continues down the player's choices to spend the donation money (at that point realized to be infinite, as bots do not need to work for money, resources are resumed to experiences - including dying on stream to become famous or "complete data") in what way. That might have to be worked on in the stretch phase though, but up to that point, the player is able to assign directions to the actors and watch headless bots walk in no man's lands, seeking coins or fame for a head, seeking death in no man's lands, all on live camera.

ALSO the character creation makes sense with this idea => the actors get DRESSED with costumes, and it's funnier to watch them wear those clothes and live out their last moments in funny clothing - this is also meant to be a metaphor about wearing a different skin or being someone else (especially if the character is a bot simulating a past human personality in a role). SO the show is also about death's connection with identity. The simple mechanic is to give mesh costumes to the actors (can't change anything else but their stage name other than that), and the rest is about watching them live and die in those costumes (and also giving them some directions, chatting, etc.). But you see my point - it makes sense now to USE clothing on a stage actor when it's "Created", and clothing is a much more powerful metaphor vehicle than merely creating life and assigning biological or psychological traits. Much more powerful probably. Also, the characters are headless - and the head can be a symbol for the seat of identity, personality and the soul. They don't have heads, they don't have souls, and they wear funny clothing. They walk in no man's lands. They seek life and death. The player watches himself watching robots watch what he is watching. In a nutshell! I'm very satisfied with the end concept, but now execution is what matters...!

### The Performance of Streamers

Are streamers kind of like a new kind of artists performing?

### Tue, Aug 31th, 2021 / Wed, September 1st, 2021

So I've neglected the journal for a few days. The truth is, after sending out a build on itch, even if incomplete, and having someone play it, kind of makes me feel distracted or pensive but not in a writing kind of pensive. However, let's get back to it.
I've fixed up the wander behaviour on the character bots yesterday. Now that actors don't stop moving, the stream feels more "dynamic" and seems to support the adjacent livestream chat bot reactions better this way. I think I'll put the livestream reaction over to the virtual bar page to keep the text stuff focused there. I've felt a slight disconnect and "less of a need for" the fake notifications and chats since focusing more on what's happening in the camera lanes/actual game. That's what the player should focus on.
I also find that 4 cameras can be overwhelming, especially for a new player, so I'll start off the game with a single actor and show the game progressively from there.

Next up, I've created a fake documentation website using Read the Docs. It is in the language of the game itself, and pretends to be the official manual for the Lifestream Studio 2521: Professional Edition software.
I've started fleshing out what actions the player can take following Pippin's really helpful feedback on that. Reflecting on user action prompted me to design "actor roles" since actors usually follow a script (they're not always improvising, although they can interpret scenes and improvise certain bits - they still work with a script largely). So that made sense. It is tying the actors with their respective archetype scripts, tied to a certain predefined scenario related to death. In this case, I've picked a "zombie survival" theme since that seemed appropriate. Plus, zombies are great hunks that directly appeal to Buddhist like meditations on the reality of decay and death. I'm not a Buddhist obviously, but I thought zombies would make sense given how creepy the characters already are and what I mentioned before on decay. Mostly because of how they represent decay and death. 

It's probably worth mentioning that I've taken a death and dying class in 2013 (a religion course). Hugely interesting. David Chidester was the reading. Also, I've been working as an extra on a few movie and pilot tv series (I was a student walking on a sidewalk in 9 lives), so I believe that those experiences probably crept their way up my head in this project. Probably.

A thing I've noticed while working on the fake docs front is that writing up scene-writing scripts alongside technical instruction/documentation and code just goes so magically well together. There's something about language there. I wonder if generatively writing up movie-like or game-like scenario scripts (with dialogues, etc.) can be very easy to append and create "highlight moments" in a game that could be emergent. Even the semi-passive/interactive feat of an actor carrying out a pre-written script is hugely interesting to me--what could the freedom that lies in the actor's interpretation offer for a game designer? Very generative stuff, working alongside classical writing - that's interesting/satisfying.


### Wed Sep. 1st, 2021

The concept is not that we kill off actors (that would be pointless and too quick), but that we have the actors FLIRT / DANCE with death. This is how they generate data/information about death - through fear, anxiety and ultimately their demise too, but it wouldn't make sense to create actors and kill them off so quickly unless the game was more of a joke. Of course, at this point the reader knows what I'm going to do... Anyways, I've felt like making the actors grow in their acting career and especially in _the script_ that's being played is important - and it wouldn't be nice to kill off actors off script like that now would it? The player wouldn't know what to progress towards/have time to feel attached to the actors/see the end of the story. It's more rewarding to try and keep them alive, and THE POINT is that the actors EXPERIENCE dancing around possibly dying, and avoiding death narrowly. That creates interesting emotions and text for us, more than just slaying them off abruptly would in terms of generated data. Interestingly this is both true in the narrative and in terms of gameplay/design too.

Now being said, even if the players can enjoy a sane goal of keeping actors alive as long as possible so that they stressfully generate death-dancing-data for everyone, nothing prevents them from dying at some point. I could tie it up with the "script" that's been working on, as in trying to enact a death theatrically at the right time in the script is the gameplay, or I could create some other opportunity. Either way, there's a lot of room for emergent storytelling in how and when and where things happen, even if there's a scripted story (or not). Basically, since actors' wandering and the player's direction/directing cueing is unique to every play through, the times and places they can run into predators/zombies/gifts/hat changes (the hat is now the item that will enable an actor to take on a role in the script, given the four archetypes - see Eva's docs) other threats is theoretically unpredictable. Because of that theatre group simulation thing going on, it would be fine indeed if the actors could progress in their careers - at least I got the save system working so it should be kind of fun to do something more persistent with them, perhaps, but that's probably for another time.

Anyways, I've implemented a drag and drop action tool belt system that will allow the player to interact/take action with the actors more directly and intuitively. Funny enough, the saying that God wouldn't give someone a snake for an egg is what's going on _for the player_ since there's only the icon of a bread, but what's being spawned is a huge SNAKE. 

The key would be to balance everything out well too. That takes time. On a side note, a nice "action highlight camera" would be great, to highlight zombie chases etc. I had another thought but I seem to have forgotten it, so I'll continue this entry later...

The thought came back. It's the tension between the game elements, as actors enacting narrative, and the real life player's game goals. The player wants to find ways to torture and kill the actors, and the actors want to survive but die too. What kind of NPC seeks death? In the previous version, the player wants to see the characters live, but the actors have so little code programmed to keep them alive (e.g., bare no instinct) that they simply die prematurely. Interestingly, the more code lines I add, the longer the NPC/bot/AI's life endures. It grows in proportion to the effort... There's something mysterious...and weird here, right? I might, to nobody's surprise really... but the programmer is trying to keep the bot alive by adding more code to keep it alive. (More code, more bugs). Of course, you might give one instruction to kill/destroy the bot at once, but that's exactly it -- you wouldn't write 10,000 lines of code to kill the bot. It only takes one line of code, one instruction... Ah, but one could give full immunity to a bot in one line, too, but I meant that the _game_ doesn't work like that. By adding ways to keep things alive in an interesting way, you can't avoid adding more code for it, unless there's a rule that extends to all other future conditions. But it takes setting health to zero to die, and there's at least 99 health separating life from death for a character with 100 health, so there's always more life than death. Setting health to only zero would mean death, but setting health to anything but zero is still life.

Perhaps just like in life. We're setting guard conditions, much more than "death conditions", and the death condition usually grabs more attention. It only takes one moment of distraction across the street, or a single bullet to the heart, but there are a million moments learning to avoid these. And for that, there is so much more effort, creativity, stratagem and work to nurture life successfully. Knowing the sheer value of it, why would anyone waste a single life by hurting anyone else? To do so would be pure evil, or Satan, probably. I just don't get it - life's worth so much. If there's anything to take from this, that's it (not that the rest is bullshit, just that it's less immediately intuitive).

### Thu Sep 2, 2021

Maybe it should be the opposite way around. The bots run towards snakes and dangers and the dangers run away from them. Until the bots become normal by adopting acceptable behaviours through the roles...

The "slayer" actor role needs animation, but maybe the actor taking that hat could talk about his/her feelings after slaying a predator... Or after being slayed by the predator. That role is supposed to represent the lead violent action role in video games.

### Fri, Sep 3rd 2021

The animations are hilarious. Dropping snakes on unwitting people changes everything. Ah heck, let's make it humorous then.

### Wed, Sep 8th, 2021

I have a build where actors can software_scope::die. The main questions are: Where do dead actors end up next? What does the software do or prioritize at that moment? How does the software link up anything these dead actors must have caused to happen? I need to define what happens next. Over the last few days, I worked on polishing the AI for behaviours and navigation and the animation reactions, so these questions are still in unresolved completely. The plan from before was to cause some kind of linkage to happen between "dead objects". The linkage has several layers: it can cause new data to manifest, or change existing ones. It can trigger some reactions in other actors, in the subscribers, etc. The challenge for me is to reduce the many possibilities down to a single solution now (there are just too many paths).

### Sat, Sep 11th, 2021

So I'm still working on this "art game" apparently. I ran into a few bugs that were interesting in their semiotic locality:

- Bugs related to the game confusing the "hat" as the point of origin for distance calculations in prey/predator situations
- Bugs related to snakes killing themselves accidently as they include themselves in physics collision checks - the self's body as as a collision / contradiction

I feel I could probably write a few thousand pages of words related to these two bugs alone...

I also visited the lission gallery website and was surprised to see 'Marina Abramović: Seven Deaths' there. Interesting that the symbolism behind the Snake is a big part of her work... (Othello and Desdemona). Not a fan in particular (I don't know anything, really), but there was some common ideas with this project (it's about death, evidently) that jumped at the screen, like the duel with the snake (right now the "Slayer" role allows the player to make a main actor lock itself in a duel with a snake, to certain demise), the poison (atmospheric dangers)... It's pretty interesting. In the Fall, she's showing a person leaping to her death in slow motion. Visualizing death before it happens dramatically and cinematically. 

A gallery of "deaths" or ways of dying. The art of dying, or how to have a good death... Ars Moriendi. In the current build, I can also switch hats to change roles at runtime - this is a big like a performance switching between roles/genders/etc. Maybe there's something there. The plan anyways is to finish about next week, so I'll continue working on the roles/actor deaths. I see flowers being more important than before. Flowers... where deaths occur... A graph network connecting the actors death... etc.

A question I still have is, should the main actors be allowed to "try again" after they die? The game seems to _want_ to continue playing itself, but when an actor dies, we've got a blockage. What happens at that moment, and right after it? Do I hire another actor to replace the role? Does that actor come back around and live again? Does that mean anything with deaths in video games? 

- Passivity in danger
- stillness/energy/calm
- physicality endurance persistence
- loss of control
- The body, pain exhaustion
- Quest, spiritual transformation
- "Immersive film installation" video game => the installation of the audience provoking death? The breaking of thin ice empathy towards radical exposure or action?

These concepts seem to be important.

### Saturday Sept 25, 2021

Damn, no update in a while. I'm taking this course, ENG 255 (Video Games and/as Literature), and it's been pretty illuminating in some aspects. I had no idea that I was struggling with the hardcore semiotics in the concept of this game. Two things related to agency come up:

- Lack of agency as death.
- "Agency in death" - from Shakespeare, nonetheless. Women having more agency as dead bodies as they are in life. 

The ideas about discourse and agency in video games, and a lot of my "complex/tangled up" ideas or sapling of ideas are actually caught right in the debate between narrative and ludic elements. That's why I'm so confused/undecided right now - ALL of them are caught right in the thick of it. It's clear to me now that I'm working with a lot of meaning related to actors/bot agency, the player acting as an agent inside and outside the storyworld simultaneously... I need to clean up the mess across all those channels and make a straight picture of the meaning I'm actually making. The software really is about manipulating agency, and death IS the consequence of a complete lack OR a surfeit of agency.

### Sun Sept 26, 2021

I added rain and snow toolbelt actions. I must have done something right because it was extremely easy to add new actions correctly! Now I intend to work with the bots to create human character design and narrative. Thinking about the dynamic between story and sandbox. I've added a LoadStory scene.

### December 23rd, 2021 

The last commits have been about updating my current vision for the project. Version 10 is about learning from past versions and updating my general taste of the project's premises, and starting to build on what I consider to be good choices for the game's future. I began this effort by writing the start of the specific secondary game engine appropriate for my game's requirements, and using known design patterns in my code to streamline the game's flow. I added the 3D assets for the Streamer's Room, and the spaceship's layout. The game will feature a spaceship interior as a layout after all.

After three months of hiatus due to the Fall semester, I reached these conclusions:

- An authentic story will probably have more lasting impact on the player's emotions than a procedurally generated set of stuff in my game's case
- I currently prefer developing deep, complex characters to convey my theme rather than attempt to replace this aspect with gameplay elements. It just won't do the same job
- The game would incorporate gamified work processes that are favourable to UI design and have some metaphorical potential. This is mainly the new scheduling system, which would address some of Pippin's feedback about knowing what actions to do.

Here's the link for my flow chart which has the final, updated design:

https://drive.google.com/file/d/1QPnDZMcWL8uWjYkk_yiw7zJ4Lp5V3ztf/view?usp=sharing

The theme has also changed a lot after all these months, and curiously, my prior ideas of the spaceship came back again, only in a different order of specification.

What is it now: Speculative Reformative Space Jail Ship
A Streaming/Surveillance/Psychological/Character Management Game

Design theme Question: How might we speculate turning life-sentenced criminals into artists performing art duties in space while being live streamed? (Note the utility value in providing psychological data, entertainment, art, and market value at the same time.)

The software context: Advanced networking allows remote view and control (criminals yield these rights by default) of “actors’ programmatic routines” over extremely long distances...

The connection with death: Loss of freedom in a criminal → worse than death → rebirth in art service? 
Tacit background: I worked at Correctional Services Canada before.

A few more sub theme design questions:

~~Question 1: What does an artist feel when an audience interacts with their work?~~ Too vague!
~~Question 2: What would an artist born in space behave like if they had never interacted with an audience on earth?~~
Question 3: How might we imagine a future artist’s social vs. professional life, and how might we characterize it on the dystopian/utopian spectrum?

For the purpose of the project, we speculate that the artist in the future who is bound to a "streaming" spaceship relates to nobody, but digitized shadows. They imagine their audience to be themselves. That alienation can turn the artist into a monster. So design-wise, the theme is also the idea that "Death" for the artist is an unforgiving audience, or a guilty self as an audience. How might the player, with their agency over the game and story ease the guilt and pain? 

### Game in a nutshell:

The game does not have a linear ending: Finish all the characters’ growth/development arcs/storylines/main cutscenes to finish each of their “game”. Lose if the ship is destroyed (maintenance conditions are critical and unmet), or all the artists are “hijacked/abandoned” by the sponsors. As “Streamer”, motivate the criminal artist to perform well over the course of the journey, or they will lose reformative rights and be ejected into space. Max 100 days? If an unsatisfactory score by that time, that actor is ejected into space.
Can decide to let/allow a character to die for unlocking story paths?

### Art 

I executed a lot of 3D models, in full-on prototyping mode to visualize the game better. In parallel I've also started to mockup a few things using only the lowest resolution possible visual authoring strategy, and because I still greatly suck at Photoshop. (I do have actual mockups shot in Blender, will link them up later here). It's odd how satisfying the Ascii graphics feel. I'm also forced to use the simplest interactive UI available to make it work, kind of.

### Sun, Dec 26, 2021

I woke up with a dream about the game. It was hard to recompose the ideas together, but I believe that while sleeping my mind, System 1, was trying to create an understanding of the ideas through chaotic imagery, analogies and metaphors. Waking up, my System 2 tried to make sense of it in a logical story structure. Honestly thinking about the game for several months do strange things to a person's brain.

### Gym Pool Death Metaphor Idea:

– [Narrative Element Only 👍🏼] : The player is in an indoor gym pool. At the bottom of the pool, he sees several famous artists under 30 years old who died floating (in the dream, they weren't artists or famous people)

– [Narrative Element Only 👍🏼] : Pool manager (Goey) asks you to go back through 30 years of data or (30 years ago) to figure out if there is a link or connection thread between them, anything that might help future artists like them (e., 27 year club). Can't figure out what the pool manager asked precisely in the dream, but it should be something about changing the past to save the future or figuring out something mysterious and secretive. So it's like a puzzle.

– [Theme 👍🏼] : Speculative future world based on China where people’s lifetime are collected in data: can we speculate that such data then could predict people’s likely death or murder etc. in the future? Underlying theme 1. Assuming we can accurately predict people's health outcomes, there is probably a good deal of interest in predicting a person's death? But why the need to know, and why should we know or not? This is a new emerging theme that the software could point to.

– [Narrative Element Only 👍🏼] : All the data collection is able to create a simulated personality projection of the former artist/person: this is what some people (sponsors, fans) PAY for to interact with on the "Spaceship”, forever… this is like a creepy reality about **personality+popularity materialization or preservation ** (people not moving on, good old idolatry). 

– [Narrative Element Only 👍🏼] : The second pool manager, Olympiad, asks you to ditch the other manager’s intents/mission and collect data for keeping the memory of the artists/persons who died in the pool alive or to begot more, so that they can profit the fans and sponsors more who would gladly pay for DLCs or extra materials from their favourite stars’ former lives. He is asking you to create bots for the Eva Foundation, an AI organization led by AI who are attempting to make their own kind able to dream like former humans. Artists being excellent dreamers, they are natural subjects of interest to the Eva Foundation, putting you in a delicate but thick spot.

– [Gameplay Element 👍🏼] : To get different endings, you decide which manager to help more in the game, by coming back from a view with the new piece of data (from interactions with the simulations, or finding out a new thing somehow) and handing/selling the data to either manager 1 or 2. That is, the Diver's job is to salvage that data (needs to do a formal psychological report as well, but that's probably for another game).

- [Gameplay Element 👍🏼] : Here’s the twist: If you sell the datasets to Manager 2, then they also won’t let you uncover the mystery that would help future 27ers from undergoing this premature death (Manager 1), because they need to keep the club and this is profitable for DLCs to occur (Project Preserve Status). If you knew how to help future artists, then you wouldn’t have the club anymore, no profits there. If you sell the data, then you would never know the truth or be able to help.

- [Narrative Element Only 👍🏼] : Now crucially for me and the project, here's the conducting link for the story and the game's UI: The UI Software is a speculative dreamlike device that is the only interface able to connect / reconfigure / simulate the dead people's data into lifelike projections that the player can talk to for information (why and how they died, their connection - the puzzle of the game), or if following the second manager's advice, to get into relationships with them that would help generate new data and sell "**this DLC experience**" to the dead stars' fans out there. 

- [Gameplay 👍🏼] : 
It's a database view and backward/forward surveillance on areas of a person's life through continuous public and private mass data collected.
- [Theme and Narrative 👍🏼] : The interface naturally allows for remote control view of the simulated actors (like the Sims) and creates simulated dialogue from the Introspection. The Introspection is so peculiar that both the system/interface cannot introspect itself, and the simulations themselves don't know that they are real or not (of course, like cloning), 
[Gameplay / Puzzle 👍🏼] : but the player might question them about their existence throughout at the risk of the whole simulation collapsing under the madness of infinite Recursive Endemic Introspection Loop (REIL or R-E-A-L) occurring (if this happens, then the player must break the recursion by finding a base case). Each character has a differential risk tolerance of REIL due to different memory space allocated for their datasets.

[Story 👍🏼] : 

Some dream-like character ideas/impressions/flashbacks from the dream are: 

- A black woman, a friend and the player waiting for the subway car to come. They stand in the middle of the tracks and there are tracks on either way. The platform on which they stand is so cramped and narrow that they are crouching on the platform and holding their hands on it to avoid falling on either tracks. They are having an important discussion about Sonic the Hedgehog being a god and Knuckles being an equally dangerous fellow (The black woman didn't know about Knuckles). Then an alarm rings, and everyone in the metro rushes out upstairs (but the stairs are convex) before disappearing for no reason because that's how dreams work. The black woman and the player get back to the metro, but the player doesn't have a ticket. The end. 

- A mother looking for her daughter. Apartments and a beach recall point. Daughter is angry with the mother's behaviour for some reason. She can't compute anymore. They're in Florida, and there are palm trees and festivities outside. It's a long way up from where they used to live in poverty, but the mother is still absentminded.

- A gym pool manager staring out emptily ahead at the player. Player just saw a bunch of dead people at the bottom of the pool. The manager calls the pool, "The Goey", or "The Olympiad" depending on which alter ego you talk to. I don't know what the chocolate this all means.


### Mon, Jan 3. 2021

So I've been working on the design of the game and characters this morning. While working on the Unity game, I wanted to do a low-res remake of all the ideas that "worked", without all the fluff. It's pretty much the same ideas but extracted and reduced down to the core elements of the game, using pure GUI elements and pixels. When reduced to pure UI elements, it essentially becomes UI toolset game (e.g., using forms in WPF for game mechanics and focusing on telling the story). I'm also putting the camera views but in forms of simple pixel-moving shapes in windows. There may be a render window showing an actual 3D asset in a separate window when interacting with a pixel element (a simple rectangular geometric shape), but that's still undecided.

1) You are presented with a render view of the place(s) concerning the artist's story; the interview/chat takes place, and that's it, you can close the render window

2) A "form UI" opens up (essentially a toolset editor -> basically you're a futuristic journalist who gathers information from dead artists that are simulated by the game's software, but you can also through a separate UI form re-schedule the simulated artist's routine/shift, creating different contexts for the plot to unfold, which basically means you're changing what the artists say depending on the hour and place)

3) You can fill a new form concerning the interviewed artist* and submit it to the game, which is going to save it to a text file and the game reads the text file back (potentially you have to reload the game after submitting a form in the toolset, so the game is using a meta-interaction requirement that you HAVE to reopen the game since the player's character is someone who interacts with a software that simulates interviewing dead artists); the form is submitted to manager 1 or manager 2, with consequences for the plot and character(s)

* In the game's narrative, the goal is for the player to help gather materials for a certain artist/idol fanbase's long/shortly after they are dead (a rough backstory idea is that they were killed by a corporation at the peek of their projected popularity to preserve legend status and create more profits from creating DLC materials and icons to remember them). As a puzzle, the player has the choice to submit the form to either gradually reveal what the connections between the artists of the 27 club were with the secret people, or submit the form and get a cut on the materials

This "toolset + reload game" game is strange but it makes sense since the software is supposed to do that! It's also an annoying step but this might make it work to our advantage if the goal is to make the player "think" about what's going on. To test if it's actually interesting vs. a standard realtime.

Now, the player picks things in the form (picks the questions to ask the artist in the render window, after closing the toolset) and the interview IS the DLC material for the artist's fans. It is monitored. Now, I also have a vague idea about an "Introspection mode"...

### Wed, Jan. 12th, 2022

Note to self 1: Take note of relationship between time (clocks) and death. This is a natural regression. In the game, adding some form of control (as a core user action) over the characters' time helps or interferes with our understanding of death. The primary mechanism for this is the scheduling system on the spaceship, in which the hope was to alter the chronology of these small ambient conversations about death. In this way, the impact of chronology on psychology is also data, something that is hard to capture in a video game?

Note to self 2: The view is a tool. A way to reframe. The game exposes _viewing_ behaviour as a visual mechanism for interacting with death.