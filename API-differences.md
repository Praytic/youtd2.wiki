# Modifier

## Define modifier

Original API:
```javascript
    local Modifier example_modifier = Modifier.create() 
    call example_modifier.addModification(MOD_DMG_TO_MASS, 0.10, 0.01)
    call example_modifier.addModification(MOD_DMG_TO_BOSS, 0.20, 0.02)
```

Godot API:
```javascript
    var example_modifier: Modifier = Modifier.new()
    example_modifier.add_modification(Modification.Type.MOD_DMG_TO_MASS, 0.10, 0.01)
    example_modifier.add_modification(Modification.Type.MOD_DMG_TO_BOSS, 0.20, 0.02)
```

# Set modifier for buff

Original API:
```javascript
    call example_buff.setModifier(example_modifier)

    call example_buff.setBuffModifier(example_modifier)
```

Godot API:
```javascript
    example_buff.set_modifier(example_modifier)

    example_buff.set_buff_modifier(example_modifier)
```

# Buff

Original API:
```javascript
    local Modifier example_modifier = Modifier.create() 
    call example_modifier.addModification(MOD_DMG_TO_MASS, 0.10, 0.01)
    call example_modifier.addModification(MOD_DMG_TO_BOSS, 0.20, 0.02)
```

Godot API:
```javascript
    var example_modifier: Modifier = Modifier.new()
    example_modifier.add_modification(Modificatio# Modifier
```

## Define a modifier

Original API:
```javascript
    local Modifier example_modifier = Modifier.create() 
    call example_modifier.addModification(MOD_DMG_TO_MASS, 0.10, 0.01)
    call example_modifier.addModification(MOD_DMG_TO_BOSS, 0.20, 0.02)
```

Godot API:
```javascript
    var example_modifier: Modifier = Modifier.new()
    example_modifier.add_modification(Modification.Type.MOD_DMG_TO_MASS, 0.10, 0.01)
    example_modifier.add_modification(Modification.Type.MOD_DMG_TO_BOSS, 0.20, 0.02)
```

# Set modifier for buff

Original API:
```javascript
    call example_buff.setModifier(example_modifier)

    call example_buff.setBuffModifier(example_modifier)
```

Godot API:
```javascript
    example_buff.set_modifier(example_modifier)

    example_buff.set_buff_modifier(example_modifier)
```

# Buff


## Define a buff

Original API:
```javascript
    set example_buff = BuffType.create(10.0, 0.1, false)
```

Godot API:
```javascript
    var example_buff: Buff = Buff.new("example_buff")
```

## Define a buff and apply to unit

Original API:
```javascript
globals 
  //@export
  BuffType example_buff
endglobals

private function init takes nothing returns nothing
    set example_buff = BuffType.create(10.0, 0.1, false)
endfunction

function onAttack takes Tower tower returns nothing
    call example_buff.apply(tower, Event.getTarget(), tower.getLevel())
endfunction
```

Godot API:
```javascript
func on_attack(event: Event):
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.apply_to_unit(self, event.get_target(), 10.0, 0.1, get_level(), false)
```

## Define a buff and apply to unit with custom time

Original API:
```javascript
globals 
  //@export
  BuffType example_buff
endglobals

private function init takes nothing returns nothing
    set example_buff = BuffType.create(0, 0, false)
endfunction

function onAttack takes Tower tower returns nothing
    call example_buff.applyCustomTimed(tower, Event.getTarget(), tower.getLevel(), 10)
endfunction
```

Godot API:
```javascript
func on_attack(event: Event):
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.apply_to_unit(self, event.get_target(), 10, 0, get_level(), false)
```

## Define a buff to unit permanently

Original API:
```javascript
globals 
  //@export
  BuffType example_buff
endglobals

private function init takes nothing returns nothing
    set example_buff = BuffType.create(-1, 0, false)
endfunction

function onAttack takes Tower tower returns nothing
    call example_buff.apply(tower, Event.getTarget(), tower.getLevel())
endfunction
```

Godot API:
```javascript
func on_attack(event: Event):
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.apply_to_unit(self, event.get_target(), -1, 0, get_level(), false)

OR

func on_attack(event: Event):
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.apply_to_unit_permanent(self, event.get_target(), get_level(), false)

```

# Events
Here's an example of original API code to define a buff that deals extra spell damage to buffed unit whenever the buffed unit takes damage:

```javascript
function exampleEventHandlertakes Buff b returns nothing 
    if Event.isMainTarget() then
        set caster = b.getCaster()
        set buffedUnit = b.getBuffedUnit()

        call caster.doSpellDamage(buffedUnit, 100, caster.calcSpellCritNoBonus(), 0.0)
    endif
endfunction 

private function init takes nothing returns nothing
    set  exampleBuff = BuffType.create(0.0, 0.0, false)
    call exampleBuff.addEventOnDamaged(EventHandler.exampleEventHandler, 1.0, 0.0)
endfunction
```

Event handler is added to buff by calling `addEventOnDamaged`. Event handler `exampleEventHandler` is defined in the same file.

In godot API the same buff would be defined like this:

```javascript
class_name ExampleTower
extends Tower


func example_event_handler(event: Event):
    if event.is_main_target():
        var buff: Buff = event.get_buff()
        var caster: Unit = buff.get_caster()
        var buffed_unit = buff.get_buffed_unit()

        caster.do_spell_damage(buffed_unit, 100, self.calc_spell_crit_no_bonus(), 0.0)


func _ready():
    var example_buff = Buff.new("example_buff")
    example_buff.add_event_handler_with_chance(Buff.EventType.DAMAGED, self, "example_event_handler", 1.0, 0.0)
```

Here's a list of differences:

| Original API | Godot API |
|--------------|-----------|
| `Event` is a global variable | Handler functions receive `event` as a parameter |
| Event handler functions have a buff parameter | Event handler functions don't have a buff parameter but buff can be obtained from the `event` parameter |
| Event handler functions are "free functions" and do not belong to any class | Event handler functions must be a member function of some class. In the example above `example_event_handler` is a member of ExampleTower class |
| Each event type has it's own "add" function | There are `add_event_handler()` and `add_event_handler_chance()` functions which have an `EventType` parameter. Some special event types have their own "add" function, for example add_event_handler_periodic() |
| Only damage, damaged, attack and attacked event types can have chance associated with them | All event types except periodic and in range can have chances |

# Tower triggers

Tower triggers are the same thing as events, but specifically for towers. See the "triggers" section here: https://interactive.youtd.best/towers/. To translate a trigger into godot API you need to determine the following:
1) Event type, defined as the title like this: "On Damage", "On Kill", etc.
2) Event chance, defined above trigger function like this: "ONDAMAGE_chance: 1.0"
3) Event chance level add, defined above trigger function like this: "ONDAMAGE_chanceLevelAdd: 0.0"
4) Code for the handler function

Then inside your tower script you need to define a buff with an event handler and apply it permanently to the tower like this:

```javascript
func _ready():
    var buff_for_triggers: Buff = Buff.new("buff_for_triggers")
    var damage_event_chance: float = 1.0
    var damage_event_chance_level_add: float = 0.0
    buff_for_triggers.add_event_handler_with_chance(Buff.EventType.DAMAGE, self, "_example_damage_event_handler", damage_event_chance, damage_event_chance_level_add)

    buff_for_triggers.apply_to_unit_permanent(self, self, 0, false)


func _example_damage_event_handler(event: Event):
#   Code for event handler here
    ...
```

## Periodic events

## Unit in range events

# Auras

# Tower tiers
[Explain how to implement all tiers in one script and define different values for tiers in one place]n.Type.MOD_DMG_TO_MASS, 0.10, 0.01)
    example_modifier.add_modification(Modification.Type.MOD_DMG_TO_BOSS, 0.20, 0.02)
```


# Buffs

Buffs in original API are broken down into two types: BuffType and Buff.
In godot API there is just Buff.

In original API buffs are defined and applied like this:

```javascript
globals 
  //@export
  BuffType example_buff
endglobals

private function init takes nothing returns nothing
    local Modifier slow=Modifier.create() 
    call slow.addModification(MOD_MOVESPEED,-0.01,-0.001) 
    set example_buff=BuffType.create(0,0,false) // apply custom timed  
    call example_buff.setBuffIcon('@@0@@')
    call example_buff.setBuffModifier(slow) 
    call example_buff.setStackingGroup("example_buff") 
endfunction

function onAttack takes Tower tower returns nothing
    call example_buff.applyCustomTimed(tower,Event.getTarget(),tower.getLevel(),5)

endfunction
``` 

BuffType variable is defined globally. The `init` function in tower script setups the BuffType. This function is called once. A modifier is created and attached to the BuffType. Buff icon is added. Stacking group is defined. Note that since BuffType instances are global, they are reused in different tower scripts. The buff is applied inside some event handler. For example, here the buff is applied when the tower attack event happens. An apply function is called. In this case it's `applyCustomTimed`. When the apply function is called, BuffType creates a Buff instance and applies it on the target.


In godot API buffs can be defined and applied in multiple ways.
This way defines and applies a buff in one place:

```javascript
func _on_attack(event: Event):
    var example_buff = Buff.new("example_buff")
    var slow: Modifier = Modifier.new()
    slow.add_modification(Modification.Type.MOD_MOVE_SPEED, -0.01, -0.001)
    example_buff.set_modifier(slow)

    var tower = self

    example_buff.apply_to_unit(self, event.get_target(), 5, 0, self.getLevel(), false)
```

You can also define a buff as a subclass of Buff:
```javascript
in subclass script:
class_name ExampleBuff
extends Buff

func _init().("example_buff"):
    var slow: Modifier = Modifier.new()
    slow.add_modification(Modification.Type.MOD_MOVE_SPEED, -0.01, -0.001)
    set_modifier(slow)

---------------------------------
in handler function:

func _on_attack(event: Event):
    var example_buff = ExampleBuff.new()
    example_buff.apply_to_unit(self, event.get_target(), 5, 0, self.getLevel(), false)
```

This style is useful when one buff is used by multiple towers. You can define it once and reuse in many towers, which reduces code duplication. In the above example, there's not much code in definition, but for some buffs the amount of code in the definition can be significant.
A good example of a reusable buff is splash attack because many different towers use it.

## Buff uniqueness

When a buff is applied to a unit, we need to know if the unit already has the "same" buff. Buff sameness is determined trivially in original API because each buff corresponds to exactly one global BuffType instance.

In godot API, buffs don't have global unique instances, so sameness is determined using id's. Id is defined in the Buff constructor.

Using buff subclass:
```javascript
class_name ExampleBuff
extends Buff

func _init().("example_id")
    pass

```

Using Buff directly:
```javascript
func _on_attack()
    var buff = Buff.new("example_id")
    pass

```

## Applying buffs
In original API there are two apply functions:
```javascript
apply(Unit caster, Unit target, integer level)
applyCustomTimed(Unit caster, Unit target, integer level, real time)
```

These two variations exist because `BuffType.create()` accepts a time argument and `applyCustomTimed()` exists to override it.

Here's BuffType constructor:

```javascript
create(real timeBase, real timeLevelAdd, boolean friendly)
```

In godot API the `BuffType.create()` and `apply()` are combined together:

```javascript
apply_to_unit(caster: Unit, target: Unit, time: float, time_level_add: float, level: int, friendly: bool)
```

There's also a convenience function to apply the buff permanently:

```javascript
apply_to_unit_permanent(caster: Unit, target: Unit, level: int, friendly: bool)
```

# Events
Here's an example of original API code to define a buff that deals extra spell damage to buffed unit whenever the buffed unit takes damage:

```javascript
function exampleEventHandlertakes Buff b returns nothing 
    if Event.isMainTarget() then
        set caster = b.getCaster()
        set buffedUnit = b.getBuffedUnit()

        call caster.doSpellDamage(buffedUnit, 100, caster.calcSpellCritNoBonus(), 0.0)
    endif
endfunction 

private function init takes nothing returns nothing
    set  exampleBuff = BuffType.create(0.0, 0.0, false)
    call exampleBuff.addEventOnDamaged(EventHandler.exampleEventHandler, 1.0, 0.0)
endfunction
```

Event handler is added to buff by calling `addEventOnDamaged`. Event handler `exampleEventHandler` is defined in the same file.

In godot API the same buff would be defined like this:

```javascript
class_name ExampleTower
extends Tower


func example_event_handler(event: Event):
    if event.is_main_target():
        var buff: Buff = event.get_buff()
        var caster: Unit = buff.get_caster()
        var buffed_unit = buff.get_buffed_unit()

        caster.do_spell_damage(buffed_unit, 100, self.calc_spell_crit_no_bonus(), 0.0)


func _ready():
    var example_buff = Buff.new("example_buff")
    example_buff.add_event_handler_with_chance(Buff.EventType.DAMAGED, self, "example_event_handler", 1.0, 0.0)
```

Here's a list of differences:

| Original API | Godot API |
|--------------|-----------|
| `Event` is a global variable | Handler functions receive `event` as a parameter |
| Event handler functions have a buff parameter | Event handler functions don't have a buff parameter but buff can be obtained from the `event` parameter |
| Event handler functions are "free functions" and do not belong to any class | Event handler functions must be a member function of some class. In the example above `example_event_handler` is a member of ExampleTower class |
| Each event type has it's own "add" function | There are `add_event_handler()` and `add_event_handler_chance()` functions which have an `EventType` parameter. Some special event types have their own "add" function, for example add_event_handler_periodic() |
| Only damage, damaged, attack and attacked event types can have chance associated with them | All event types except periodic and in range can have chances |

# Tower triggers

Tower triggers are the same thing as events, but specifically for towers. See the "triggers" section here: https://interactive.youtd.best/towers/. To translate a trigger into godot API you need to determine the following:
1) Event type, defined as the title like this: "On Damage", "On Kill", etc.
2) Event chance, defined above trigger function like this: "ONDAMAGE_chance: 1.0"
3) Event chance level add, defined above trigger function like this: "ONDAMAGE_chanceLevelAdd: 0.0"
4) Code for the handler function

Then inside your tower script you need to define a buff with an event handler and apply it permanently to the tower like this:

```javascript
func _ready():
    var buff_for_triggers: Buff = Buff.new("buff_for_triggers")
    var damage_event_chance: float = 1.0
    var damage_event_chance_level_add: float = 0.0
    buff_for_triggers.add_event_handler_with_chance(Buff.EventType.DAMAGE, self, "_example_damage_event_handler", damage_event_chance, damage_event_chance_level_add)

    buff_for_triggers.apply_to_unit_permanent(self, self, 0, false)


func _example_damage_event_handler(event: Event):
#   Code for event handler here
    ...
```

## Periodic events

## Unit in range events

# Auras

# Tower tiers
[Explain how to implement all tiers in one script and define different values for tiers in one place]