# Introduction

Youtd2 engine is based on the original Youtd engine and the WC3 engine. The goal is to replicate the original behavior as close as possible. Even the API and function names are kept the same, wherever possible. This way, the game can reuse original tower scripts with minimal modifications, minimizing bugs.

# Summary of the engine

The main class of the game is Unit, which is subclasses by Tower and Creep. Every Tower has a reference to Player class, which owns it. Every Player belongs to a Team.

There is also Item class which is used for items which can be equipped by towers.

Both Tower and Item classes represent the core common functionality. Functionality which is specific to a particular tower or item is implemented by plugin classes called TowerBehavior and ItemBehavior. These classes are plugged into Tower or Item class at runtime to create a complete instance of Tower or Item.

For casting spells, the engine provides a SpellType class where you describe what ability should do. SpellType can then be used to create instances of spells called SpellDummy. Examples: chain lightning, forked lightning, blizzard.

The Buff engine uses the BuffType class. BuffType stores the icon, buff effects, modifications, events. You can then call an apply() function of BuffType to create a Buff instance on a unit.

Projectile class is used for projectiles which are moving sprites that can deal damage on impact and many other things.

Below is an in-depth description of the engine parts.

# Basic structures

## Unit

Where do you get units from?

First, if you are writing code for a TowerBehavior class, then you will always have access to a `tower` variable. This is the tower which owns the TowerBehavior. For example, if you have a callback for KILL event and you want to grant mana to tower when it kills a creep, you would do this:

```javascript
func on_kill(event: Event):
    tower.add_mana(5)
```

For targeted events, you can call `Event.get_target()`:

```javascript
func on_XXXX(event: Event):
    var target: Unit = event.get_target()
```

It returns the target of this event. For example, for on_kill, on_attack, on_damage events, it gets you the killed/attacked/damaged unit.

Note that not all events have targets. For example, the LEVELUP event doesn't have a target.

You can also check if a unit is a Tower or a Creep. For some events, you can just cast the Unit to Creep or Tower because it is clear what it is. Example: on_attack event will always have a Creep target because towers don't attack each other.

If it is unclear if the unit is a Tower or a Creep, you can use Godot's builtin `is` function:
```javascript
var unit: Unit = event.get_target()
if unit is Creep:
   print("This unit is a creep")
if unit is Tower:
   print("This unit is a tower")
```

After having learned how to acquire a unit and figure out it's type, let's learn what you can do with it. Unit class has a huge amount of functions you can use. Here are a few of them. For complete list check the source code.

```javascript
class Unit:
// Returns the owning player of this unit
func get_player() -> Player:

// Calculates random spell crit ratio for this tower. Returns 1.0 if crit roll failed and some value above 1.0 if crit happened.
func calc_spell_crit_no_bonus() -> float:

// Calculates a chance for this unit.
// Use this function whenever you want something to happen to this unit on a percent base.
// Example: use tower.calc_chance(0.5) to get a 50% chance.
// Will return true on 50% of calls
// Note that input percentage will be modified by unit's "trigger chances" stat
func calc_chance(chance: float) -> bool:

// Returns a buff of BuffType if the unit has it.
// If the unit has no buff, returns null.
func get_buff_of_type(buff_type: BuffType) -> Buff:
```

## Player and Team classes

You can get Players by using `Unit.get_player()`. You can get Teams by using `Player.get_team()`.

Player and Team classes offer functions to display floating text, change gold/income and so on.

Here are some functions for Player (again, complete list can be found in source code):

```javascript
class Player:

// Creates a floating text which is only visible for this player.
// Floating text appears above the given unit.
func display_floating_text(text: String, unit: Unit, color: Color):

// Returns the number of towers this player has
func get_num_towers() -> int:

// Modifies the interest rate of this player by a percentage.
// 0.01 = 1%
func modify_interest_rate(value: float):

// Gives gold to this player. You can specify a unit for this, if you do so then
// there will be a visual effect at the unit's position (if show_effect is true) and a
// golden floating text that shows the value of gold gained (if show_text is true)
// You can use a negative value to subtract gold (then the floating text will be red instead of gold)
func give_gold(value: int, unit: Unit, show_effect: bool, show_text: bool):
```

And here are some methods for Team class:

```javascript
class Team:

// Returns the current wave level of this team
func get_level() -> int:

// Returns the percentage of lives this has has.
// 0.4 means 40% lives left.
func get_lives_percent() -> float:
```

Now you have basic knowledge of what can be done in the engine, how to acquire Units, their owning Players and their Teams.

# The Modification System

Let's start with the easiest things you can do to alter a Tower / Creep. Modifying its values like speed, damage, armor and so on.

The YouTD API allows you to alter many advanced things like critical strike chance, item drop chance.

There are many modification types: `MOD_ARMOR`, `MOD_BASE_DAMAGE`, `MOD_MOVESPEED`. You can read details about each modification type in `modification.gd` source file.

The most simple method to alter a Unit's stats is this one:

```javascript
class Unit:

func modify_property(modification_id: int, value: float):
```

Using `modify_property()` you can directly modify a single property of a unit. Note that this modification is permanent. This is not the only way to alter unit's properties. For example, buffs can modify properties for as long as the buff is applied on a unit. When the buff expires, modifications are automatically reset. This is accomplished with the `Modifier` class.

### Modifier class

A modifier is basically a set of modifications, which are also level dependent. That means they can get upgraded automatically if the tower/buff gains levels. This way you could make a modifier that gets
stronger the higher the towers level is.

You create a modifier using like this:

```javascript
var modifier: Modifier = Modifier.new()
```

And add modifications to it with `add_modification()`:

```javascript
func add_modification(modification_type: int, value_base: float, level_add: float):
```

This method adds a modification to this modifier. `modification_type` is one of the above mentioned constants which specifies which property to modify.

`value_base` is the value that is modified for a level 0 tower/buff. `level_add` is the value that is added for every level. You can add as many modifications as you wish to a modifier.

Example:
```javascript
var modifier: Modifier = Modifier.new()
modifier.add_modification(Modification.Type.MOD_ATK_CRIT_CHANCE, 0.1, 0.01)
```

This would create a modifier that modifies a tower's critical strike chance by 10% (0.1) on level 0 and +1% per level. So for a level 15 tower, this would give 25% more critical strike chance.

But this modifier is not on a tower yet. It can be added to buffs (but that will be covered in the chapter on buffs). It can also be added to a Unit directly using this method:

```javascript
func add_modifier(modifier: Modifier):
```

This adds a modifier to the unit's modifier list. Note that the modifier's strength is automatically adjusted with the unit's level. If the unit gains a level also this modification's strength's will be adjusted.

You can also later remove the modifier:

```javascript
func remove_modifier(modifier: Modifier):
```

Note that the functions `add_modifier()` and `remove_modifier()` should only be used in special cases. Most of the time you just add a modifier to a buff. Then the modifier will be on the unit as long as the unit has the buff. You don't have to care about adding and removing the modifier. This is covered in the chapter on buffs.

# Spells

Spells have pre-built visual and damaging effects. For example, the Blizzard spell deals damage in a circular area over time, and shows a blizzard visual.

Note that in original youtd, spells were intended to be the main way that towers deal spell damage. In reality, it turned out to be a nice functionality. Only a minority of tower scripts use spells - 16 out of ~300 towers. The majority of tower abilities do not use SpellTypes at all. I would recommend to not use spells unless you really feel like you need to. Almost all effects can be implemented without them.

Casting a spell requires two steps:
1. Creating SpellType during initialization.
2. Casting the spell.

Okay, that was very abstract, now let me get a bit more into detail:

## Creating SpellType
This should be done during tower initialization, so use the `tower_init()` function, create SpellType inside it and save it in a variable:

```javascript
var blizzard_st: SpellType

func tower_init():
    ...
    blizzard_st = SpellType.new("@@0@@", "blizzard", 9.00, self)
    blizzard_st.set_damage_event(blizzard_st_on_damage)
    blizzard_st.data.blizzard.damage = _stats.blizzard_damage
    blizzard_st.data.blizzard.radius = _stats.blizzard_radius
    blizzard_st.data.blizzard.wave_count = _stats.blizzard_wave_count
```

Signature for `SpellType.new()`:
``` javascript
func _init(_ability: String, order: String, lifetime: float, parent: Node):
```

`_ability` argument is unused. `order` is the name of the spell type, see `SpellType._get_spell_scene_path()` for a list of possible values.

Note that each spell type has unique parameters which need to be assigned. For blizzard, it's the amount of damage, the radius of blizzard and the wave count.

## Casting the spell

Okay, now we have initialized our SpellType. But now we want to cast it.

Here's a list of different casting functions:

```javascript
TODO
```

Getting a system into these function is very simple. The name is assembled like this:
`[CASTTYPE]CastFrom[FROMTYPE]On[TARGETLOC]`

CASTTYPE is the type of the order the dummy gets -> immediate: An immediate cast like warstomp -> target: A unit targeted spell like thunderbolt -> point: A point / location targeted cast like rain of fire
FROMTYPE represents from where the spell is cast: -> Caster: The spell is cast from the caster's position -> Unit: The spell is cast from another unit (which has to be specified) -> Target: The spell is casted
from the target's position -> Point: The spell is casted from a point which has to be specified (x,y) TARGETLOC is only used by point cast spells and specifies which point to target: -> Caster: The spell is cast
onto the caster's position -> Target: The spell is casted onto a target's position (you must specify the targ) -> Point: The spell is casted onto a point which has to be specified (x,y).

So basically you have to answer two questions to choose the correct method:

