# MagicianApprentice
Magician Apprentice is a game console which is remake of the classical game "Zork" with some new amaizing stuff like fights at **real time** and **spells**

Here you can find the [web](https://vandalo.github.io/MagicianApprentice/).

## Story
You are a magician apprentice. After many year of studies you have arrived at your final exam. This time the exam is different, it consists on a real work that magic council have assigned to you.

You will have to face monsters at real time, fighting with the spells you learn throw the game to complete your mission.


## Commands
The commands are the actions you can do on the game.
### General commands
* Look: Says you what you have on the room you are.
* Look me: You can see yourself.
* Look _item_: Says the name, definition and properties of the item. This item can be in your inventory or in the room.
* Look _monster's name_: Says the name and definition of the monster apart from the behaviour it has.
* Inventory: Says what you have in your inventory.
* Stats: Says your stats.

### Movement commands
You can move through the rooms of the game using direction commands. One direction can be locked by a closed door or a monster which is in front of it.
* North / Go north: You try to move to the room which is situated at north.
* South / Go south: You try to move to the room which is situated at south.
* East / Go east: You try to move to the room which is situated at east.
* West / Go west: You try to move to the room which is situated at west.
* Up / Go up: You try to move to the room which is situated at up.
* Down / Go down: You try to move to the room which is situated at down.
### Actions
* Open _direction_: This will try to open the door which is situated at the direction given.
  * The locked door can be opened on different cases:
    * Player must have an item at his inventory to unlock the door.
    * Player must have more than 75% HP to unlock the door.
    * The monster which is in the room must be defeated to unlock to door.
* Use _item1_ on _item2_: This will try to use the _item1_ on _item2_.
* Use _item_: This will try to use an item.
* Take _item_: This will try to take the item into your inventory. Some items require an other item to be collected.
## Spells
You will have to face the monster you will go finding during your adventure. To fight them you have the support of your spells. 

To use an spell you must have the item _SpellbookPage_ which correspond at the spell apart from the mana needed to cast it.

To cast them just say the name of each spell.

* Ignite: 
  * Cost: 20 mana.
  * Cooldown: 10 sec.
  * Effect: This will cause 10hp damage at the monster on the room.
* Exura: 
  * Cost: 20 mana.
  * Cooldown: 10 sec.
  * Effect: This will heal yourself 30hp.
* Tortolize: 
  * Cost: 10 mana.
  * Cooldown: 60 sec.
  * Effect: This will give you a 120 seconds energy shield. All the damage you receive while you have this shield active will be reduced by the shield. The shield will lose as seconds as damage receive.
* Emitwols: 
  * Cost: 20 mana.
  * Cooldown: 20 sec.
  * Effect: The room enemy's cooldown will be doubled forever. 

## Map

You can find the map of the game [here](https://github.com/vandalo/MagicianApprentice/wiki/Map)

## Guide

You can find the guide step by step [here](https://github.com/vandalo/MagicianApprentice/wiki/Guide) _**SPOIL!!!**_

## Monsters

You can find the monsters and how to kill each one [here](https://github.com/vandalo/MagicianApprentice/wiki/Monsters) _**SPOIL!!!**_