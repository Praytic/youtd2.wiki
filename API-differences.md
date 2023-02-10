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
    example_buff.apply_to_unit(self, event.get_target(), get_level(), 10.0, 0.1, false)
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
    example_buff.apply_to_unit(self, event.get_target(), get_level(), 10, 0, false)
```

## Define a buff and apply to unit permanently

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

    example_buff.apply_to_unit_permanent(self, event.get_target(), get_level(), false)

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
func on_level_up():
    // code for event handler here

func _ready():
    var example_buff: Buff = Buff.new("example_buff")
    example_buff.add_event_handler(Buff.EventType.LEVEL_UP, self, "on_level_up")
```
