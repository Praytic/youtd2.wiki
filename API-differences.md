# Modifiers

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

# Buffs

## Define a buff

Original API:
```javascript
    set example_buff = BuffType.create(10.0, 0.1, false)
```

Godot API:
```javascript
    var example_buff: Buff = Buff.new("example_buff")
```

## Set modifier for buff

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

## Apply buff to unit

Original API:
```javascript
    call example_buff.apply(tower, Event.getTarget(), tower.getLevel())
```

Godot API:
```javascript
    example_buff.apply_to_unit(self, event.get_target(), get_level(), 10.0, 0.1, false)
```

## Apply to unit with custom time

Original API:
```javascript
    call example_buff.applyCustomTimed(tower, Event.getTarget(), tower.getLevel(), 10)
```

Godot API:
```javascript
    example_buff.apply_to_unit(self, event.get_target(), get_level(), 10, 0, false)
```

## Apply to unit permanently

Original API:
```javascript
    call example_buff.applyCustomTimed(tower, Event.getTarget(), tower.getLevel(), -1)
```

Godot API:
```javascript
    example_buff.apply_to_unit(self, event.get_target(), -1, 0, get_level(), false)
    OR
    example_buff.apply_to_unit_permanent(self, event.get_target(), get_level(), false)

```

## Define buff and apply it to unit

Original API:
```javascript
globals 
    //@export
    BuffType example_buff
endglobals

private function init takes nothing returns nothing
    local Modifier example_modifier = Modifier.create() 
    call example_modifier.addModification(MOD_MOVESPEED, -0.1, -0.01) 
    set example_buff = BuffType.create(0, 0, false)
    call example_buff.setModifier(example_modifier) 
endfunction

function onAttack takes Tower tower returns nothing
    call example_buff.applyCustomTimed(tower, Event.getTarget(), tower.getLevel(), 5)
```

Godot API:
```javascript
func on_attack(event: Event):
    var example_modifier: Modifier = Modifier.new()
    example_modifier.add_modification(MOD_MOVESPEED, -0.1, -0.01)
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.set_modifier(example_modifier)

    example_buff.apply_to_unit(self, event.get_target(), 5, 0, get_level(), false)
```

# Events

## Add an event handler

Original API:
```javascript
globals 
  //@export
  BuffType example_buff
endglobals

function onLevelUp takes Buff b returns nothing
    // code for event handler here
endfunction 

private function init takes nothing returns nothing
    set exampleBuff = BuffType.create(0.0, 0.0, false)
    call exampleBuff.addEventOnLevelUp(EventHandler.onLevelUp)
endfunction
```

Godot API:
```javascript
func on_level_up(event: Event):
    // code for event handler here

func _ready():
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.add_event_handler(Buff.EventType.LEVEL_UP, self, "on_level_up")
```

## Add an event handler with chance

Original API:
```javascript
globals 
  //@export
  BuffType example_buff
endglobals

function onDamage takes Buff b returns nothing
    // code for event handler here
endfunction 

private function init takes nothing returns nothing
    set exampleBuff = BuffType.create(0.0, 0.0, false)
    call exampleBuff.addEventOnDamage(EventHandler.onDamage, 0.5, 0.01)
endfunction
```

Godot API doesn't have an equivalent function but you can achieve the same effect by adding an if statement with `calc_chance()` to the event handler. You'll find that many original tower scripts do it this way:
```javascript
func on_damage(event: Event):
    if !calc_chance(0.5 + get_level() * 0.01):
        return
    // code for event handler here

func _ready():
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.add_event_handler(Buff.EventType.DAMAGE, self, "on_damage")
```

## Add a periodic event handler

Original API:
```javascript
    call exampleBuff.addPeriodicEvent(EventHandler.periodicHandler, 3.0)
```

Godot API:
```javascript
    example_buff.add_event_handler_periodic(self, "periodic_handler", 3.0)
```

## Add "unit comes in range" event handler

Original API:
```javascript
    call exampleBuff.addEventOnUnitComesInRange(EventHandler.rangeHandler, 300.0, TARGET_TYPE_RACE_UNDEAD)
```

Godot API:
```javascript
    example_buff.add_event_handler_unit_comes_in_range(self, "range_handler", 300.0, Buff.TargetType.RACE_UNDEAD)
```