# Before you start

Follow these steps to understand what the tower does:

1. Find your tower on this website: https://interactive.youtd.best/towers/
2. Read the specials and spells section.
3. Press on the "Toggle Triggers" button to open the triggers section. Some towers do not have this.
4. Press again on individual triggers to see contents.
5. Look at existing scripts for towers that are similar to the tower you are scripting.
6. Translate the description of specials and the scripts in triggers section into your tower script.

# Modifiers

## Define modifier

Original API:
```javascript
    method addModification takes integer modId, real baseValue, real levelAdd returns nothing

    local Modifier example_modifier = Modifier.create() 
    call example_modifier.addModification(MOD_DMG_TO_MASS, 0.10, 0.01)
    call example_modifier.addModification(MOD_DMG_TO_BOSS, 0.20, 0.02)
```

Godot API:
```javascript
    func add_modification(modification_type: int, value_base: float, level_add: float)

    var example_modifier: Modifier = Modifier.new()
    example_modifier.add_modification(Modification.Type.MOD_DMG_TO_MASS, 0.10, 0.01)
    example_modifier.add_modification(Modification.Type.MOD_DMG_TO_BOSS, 0.20, 0.02)
```

# Buffs

## Define a buff

Original API:
```javascript
    static method create takes real timeBase, real timeLevelAdd, boolean friendly returns BuffType

    set example_buff = BuffType.create(10.0, 0.1, false)
```

Godot API:
```javascript
    func _init(id: String)

    var example_buff: Buff = Buff.new("example_buff")
```

## Set modifier for buff

Original API:
```javascript
    method setBuffModifier takes Modifier mod returns nothing

    call example_buff.setBuffModifier(example_modifier)
```

Godot API:
```javascript
    func set_buff_modifier(modifier: Modifier)

    example_buff.set_buff_modifier(example_modifier)
```

## Apply buff to unit

Original API:
```javascript
    method apply takes Unit caster, Unit target, integer level returns Buff

    call example_buff.apply(tower, Event.getTarget(), tower.getLevel())
```

Godot API:
```javascript
    func apply_to_unit(caster: Unit, target: Unit, level: int, time_base: float, time_level_add: float, friendly: bool)

    example_buff.apply_to_unit(self, event.get_target(), get_level(), 10.0, 0.1, false)
```

## Apply to unit with custom time

Original API:
```javascript
    method applyCustomTimed takes Unit caster, Unit target, integer level, real time returns Buff

    call example_buff.applyCustomTimed(tower, Event.getTarget(), tower.getLevel(), 10)
```

Godot API:
```javascript
    func apply_to_unit(caster: Unit, target: Unit, level: int, time_base: float, time_level_add: float, friendly: bool)

    example_buff.apply_to_unit(self, event.get_target(), get_level(), 10, 0, false)
```

## Apply to unit permanently

Original API:
```javascript
    (same signature for applyCustomTimed)

    call example_buff.applyCustomTimed(tower, Event.getTarget(), tower.getLevel(), -1)
```

Godot API:
```javascript
    func apply_to_unit_permanent(caster: Unit, target: Unit, level: int, friendly: bool)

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

## Event handlers on towers

Original scripts don't contain code that adds event handlers on towers, so you'll have to figure it out yourself.

Look at the tower on the website. Find the "Toggle Triggers" section. Look at what types of events the tower has. Then create event handlers like this:

```javascript
func _ready():
    var triggers_buff: Buff = Buff.new("")
    triggers_buff.add_event_handler(Buff.EventType.DAMAGE, self, "on_damage")
    triggers_buff.add_event_handler(Buff.EventType.ATTACK, self, "on_attack")
#   etc...
    apply_to_unit_permanent(self, self, triggers_buff, true)


func _on_damage():
#   trigger code here


func _on_attack():
#   trigger code here
```

# getUnit()

In original API, Tower and Creep classes have `getUnit()` method. It returns the unit that these classes wrap. In godot API Tower and Mob(Creep) are subclasses of Unit, so getUnit() is not needed. Whenever you encounter `tower.getUnit()` you can replace it with just `tower`.

# Add specials modifiers

Towers can have "Specials" modifiers, which are displayed on the website under "Specials" section but not defined in any way in trigger scripts. To add such modifiers in godot API you should read the modifier description and figure out what is the modification type, value and level add. Then define the modifier in tower's _ready() method.

For example, here's how you would add a specials modifier for "+30% dmg to masses (+1%/lvl)":

```javascript
func _ready():
    var specials_modifier: Modifier = Modifier.new()
    specials_modifier.add_modification(Modification.Type.MOD_DMG_TO_MASS, 0.3, 0.01)
    add_modifier(specials_modifier)
```

# Buff power level pecularities

Sometimes in original tower scripts the power level parameter of BuffType's apply() function is used in a strange way.
For example, consider this script for the Haunted Rubble tower:

```javascript

globals 
    //@export
    BuffType velex_slow
endglobals

//The init function
private function init takes nothing returns nothing
    local Modifier slow=Modifier.create() 
    call slow.addModification(MOD_MOVESPEED,0,-0.001) 
    set velex_slow=BuffType.create(0,0,false) // apply custom timed  
    call velex_slow.setBuffIcon('@@0@@')
    call velex_slow.setBuffModifier(slow) 
    call velex_slow.setStackingGroup("velex_slow1") 
endfunction

function onAttack takes Tower tower returns nothing
    local Unit creep = Event.getTarget() 
    local integer size = creep.getSize()
    local boolean calc

    if size == SIZE_BOSS then 
        set calc=tower.calcChance((.15+tower.getLevel()*0.0015)*2/3)
    else
        set calc=tower.calcChance(.15+tower.getLevel()*0.0015)
    endif
    if(calc==true) then
        call velex_slow.applyCustomTimed(tower,Event.getTarget(),R2I(0.15*1000),5)
    endif
endfunction

```

The effect of this script should be:
"When this tower attacks a creep it has a 15% (10% for bosses) chance to slow it by 15% for 5 seconds.
Level Bonus:
+0.15% (0.1% for bosses) chance"

The important parts here are the calls to addModification() and applyCustomTimed().
`addModification()` receives `0` for `baseValue` and `-0.001` for `levelAdd`, which doesn't make sense because tower should slow the target by 15%.
`applyCustomTimed()` receives `R2I(0.15*1000)` for `level` which makes even less sense. You would expect to see tower's level used as an argument here.

Here are all of the reasons:
1) Modifier was set using `setBuffModifier()` function which means that modifier and it's modifications will scale by buff's power level. This means that the final value of slow modification will be `0 + -0.001 * R2I(0.15*1000) = -0.15` which is the expected -15% slow based on effect description.
2) Buff power level passed to `applyCustomTimed()` is used to compare buffs when a buff of same time is already active on a mob and we need to determine whether the old or new buff has priority. This is why we can't use tower's level here because in that case Haunted Rubble of level 50 would override the effect of Haunted Debris level 10 even though the slow effect of Haunted Debris is stronger. (Haunted Debris is the second tier in the family of towers that Haunted Rubble belongs to)
3) `0.15` is multiplied by `1000` because buff power levels are integers. For the same reason, modification has to use `-0.001` for the `levelAdd`, to remove multiplication by `1000`.
4) Modification `levelAdd` is negative to make the final slow value negative. Power level can't be negative because then comparison of buff power levels would be incorrect and buff's that slowed mobs less would be considered stronger.

When translating scripts with logic like this, you can translate it without changes because all of the related functions accept same parameters as in the original API.

For example, here's the script for Haunted Rubble translated to godot API:

```javascript
func _ready():
    var on_attack_buff: Buff = Buff.new("")
    on_attack_buff.add_event_handler(Buff.EventType.ATTACK, self, "_on_attack")
    on_attack_buff.apply_to_unit_permanent(self, self, 0, false)


func _on_attack(event: Event):
    var tower: Unit = self
    var mob: Unit = event.get_target()
    var size: int = mob.get_size()
    var calc: bool

    if size == Mob.Size.BOSS: 
        calc = tower.calc_chance((0.15 + tower.get_level() * 0.0015) * 2 / 3)
    else:
        calc = tower.calc_chance(0.15 + tower.get_level() * 0.0015)

    if calc == true:
        var atrophy: Buff = Buff.new("velex_slow")
        var slow: Modifier = Modifier.new()
        slow.add_modification(Modification.Type.MOD_MOVE_SPEED, 0, -0.001)
        atrophy.set_buff_icon("@@0@@")
        atrophy.set_buff_modifier(slow)
        atrophy.set_stacking_group("velex_slow1")

        atrophy.apply_to_unit(tower, mob, int(0.15 * 1000), 5.0, 0.0, false)
```

# How to use a single script for all tiers of a tower family

Towers in the same family are arranged into tiers and each tier differs from others by value of it's effects. For example, if towers in a family have a chance to kill a target instantly, then tier 2 will have a higher chance than tier 1. The logic of the script is the same for all towers. In original scripts, each tier had it's own script so code was duplicated with only the numerical values changing.

Here's are example scripts for tier 1 and tier 2 towers:

```javascript

function onDamage takes Tower tower returns nothing
    local Unit creep = Event.getTarget() 
    local boolean calc = tower.calcChance(0.10)

    if (calc == true) then
        call tower.killInstantly(creep)
    endif
endfunction

```

```javascript

function onDamage takes Tower tower returns nothing
    local Unit creep = Event.getTarget() 
    local boolean calc = tower.calcChance(0.20)

    if (calc == true) then
        call tower.killInstantly(creep)
    endif
endfunction

```

There are no changes between these two scripts except for `calcChance(0.10)` changing into `calcChance(0.20)`. And this way scripts would be repeated for other tiers.

Here are the above scripts translated into godot API:

```javascript
func on_damage(event: Event):
    var tower = self
    var creep: Unit = event.get_target()
    var calc: bool = tower.calc_chance(0.1)

    if calc == true:
        tower.kill_instantly(creep)
```

```javascript
func on_damage(event: Event):
    var tower = self
    var creep: Unit = event.get_target()
    var calc: bool = tower.calc_chance(0.2)

    if calc == true:
        tower.kill_instantly(creep)
```

And here is the reworked script that can be used by all tiers of the tower family:

```javascript

func _get_tier_stats() -> Dictionary:
    return {
        1: {instant_kill_chance = 0.10},
        2: {instant_kill_chance = 0.20},
        3: {instant_kill_chance = 0.30},
        4: {instant_kill_chance = 0.40},
        5: {instant_kill_chance = 0.50},
    }

func on_damage(event: Event):
    var tower = self
    var creep: Unit = event.get_target()
    var calc: bool = tower.calc_chance(_stats.instant_kill_chance)

    if calc == true:
        tower.kill_instantly(creep)
```

(Note that code for adding on_damage() event handler was omitted for clarity)

You put the value that is different for each tier into a Dictionary and place it in `_get_tier_stats()`. That function is called by the base class Tower and stores the stats for current tier in `_stats` variable. Back in the tower script, you can access stats for current tier in `_stats`. Each tower tier will use the same script but will get it's own version of `_stats`.

# Effect functions

|Original|Godot|
|---------|--------|
|Effect(id).destroy()|Effect.destroy_effect(id)|
|Effect(id).noDeathAnimation()|Effect.no_death_animation(id)|

Instead of using `.mdl` paths, use paths to effect scenes:

```javascript
call Effect.createSimpleAtUnit("Abilities\\Weapons\\Bolt\\BoltImpact.mdl", creep)

Effect.create_simple_at_unit("res://Scenes/Effects/BoltImpact.tscn", creep)
```

Check before using an effect path, it may not be implemented.

# Misc functions


|Original|Godot|
|---------|--------|
|RMaxBJ()|max()|

