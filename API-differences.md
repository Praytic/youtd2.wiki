# Buffs

Buffs in original API are broken down into two types: BuffType and Buff.
In godot API there is just Buff.

In original API buffs are defined and applied like this:

```javascript
globals 
  //@export
  BuffType example_buff
endglobals
//The init function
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

    example_buff.apply_to_unit(event.caster, event.target, 5, 0, event.caster.getLevel(), false)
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
    example_buff.apply_to_unit(event.caster, event.target, 5, 0, event.caster.getLevel(), false)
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
1) `apply(Unit caster, Unit target, integer level)`
2) `applyCustomTimed(Unit caster, Unit target, integer level, real time)`

These two variations exist because BuffType constructor accepts a time argument and applyCustomTimed exists to override it.
Here's BuffType constructor:
`create(real timeBase, real timeLevelAdd, boolean friendly)`

In godot API the BuffType constructor and apply are combined together:
1) `apply_to_unit(caster: Unit, target: Unit, time: float, time_level_add: float, level: int, friendly: bool)`
2) `apply_to_unit_permanent(caster: Unit, target: Unit, level: int, friendly: bool)`

`apply_to_unit()` is equivalent to `BuffType.create()` and `applyCustomTimed()`.
`apply_to_unit_permanent()` is a convenience function for permanent buffs. Not sure how permanent buffs are applied in original API.

# Events


# Auras