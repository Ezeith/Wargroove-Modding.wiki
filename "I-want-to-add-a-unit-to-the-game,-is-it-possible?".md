YES ! 

Thanks to Andre111 and his modpacker here the steps (full credit to him, this is a straight copy/paste from his post): 

Start by copying one of the [class_name].config.json files in gameplay.dat/secton_1/gameplay/units.

Change the "unitClasses.id" to a new class name.
Also change all the "units[X].class" of all the faction units to this new name.

Now also use the new Spritesheet patching system in Version 1.6.0 of the modpacker to add a "unit_icons_[new_class_name]" sprite to the ui.sheet.json. 
Otherwise the game will crash when opening the unit info for your new class.

After that you should have a working new unit class that is basically a copy of an existing one.
I leave figuring out what to modify for name/value/sprite changes to you.