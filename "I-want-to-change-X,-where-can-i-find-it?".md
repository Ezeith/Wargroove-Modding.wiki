The game is actually split in folders following this order : 

Codex : Everything related to the codex is stored in different sections. 
Section_0 contain .png and .ase (sprites, portraits and images),
Section_1 contain .json related for display settings (where to display the said .png etc),
Section_2 contain .json related to animations.


Config: Everything related to Attacks, Text, game configs (difficulty etc). More generally on how the game works.

There's 2 really distinctives section:
Section_1 have all the files related to Sound events (thanks to Andre111 for the info) (.ukn file cause we didnt figure out which format is the real one, this is where hex editing can be useful)
Section_0 is where Achieviements, Credits, test features, Worlds, texts and UI are.


Gallery: Everything related to the in game gallery extra (ITS NOT WHERE IMAGES ARE STORED FOR THE ACTUAL GAMEPLAY)

Section_0 only handle dummies
Section_1 have some commanders, buildings and units .png
Section_2 have all files related to display settings
Section_3 have all .json related to animations


Gameplay: This is where everything (except API which is in the .exe) is if you want to edit units stats, formulas etc.

Section_0 have script (.lua) related stuff
Section_1 have almost everything else. Index path, unit stats, tile bonuses, in battle cutscenes, battlefield menus etc.


Images : Obviously its where's all the .ase and .png files related to the game's cutscenes, animations, units etc are stored

I actually dont know how its inside cause its for my later projects, fell free to tell me what's inside in details


Maps : this is where ALL presetted maps, solo campaigns are stored.

Again i didnt bother doing any research in thoses.


Movie : It actually contain only 1 thing, the intro cutscene and a dummy file.


Music : This is where every sound of units is stored, all in .ogg format.


SFX : if you want to do something with sound effects, its there, all in .ogg format too.


Shaders : This is a big Unknown part of the game, i personally have no clue on what's in.


UI: Its all UI related stuff. Still didnt mess with these.





Ok now that you know where is what etc. Let your creativity do the work !