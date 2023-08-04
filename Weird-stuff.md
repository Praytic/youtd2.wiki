This is a collection of "proofs" for how some weird event stuff works in the original game (not the game in this repo!). There is no information about this in the original API documentation so need to guess by looking at tower and item scripts.

# Buffs

## Buffs without casters

* When a tower is sold or upgraded, the buffs it casted stay active until normal expiration
* Buff event handlers can still use the caster object and call functions on it but it does nothing
* So buffs without casts deal no damage for example
* Buffs that modify properties still function though

NOTE: in youtd2 this is implemented differently. Buffs are removed when any of the objects which implement their handlers are removed from the game. For example, if a tower applies a debuff on a creep and the tower script contains a periodic event handler for that debuff, then when the tower is sold, the debuff will disappear from the creep. This implementation was chosen because there's no way for event handlers implemented in tower script to continue working after the tower object is removed.


## Cleanup event should be the last event

There's a tower called "Broken Circle of Wind" that applies a debuff to a creep and when the debuff expires, it deals AOE damage. This is done inside the cleanup event handler. If we don't enforce cleanup event being the last event, buggy situations like this can happen:

1. Debuff expires
2. Cleanup event gets triggers
3. Inside cleanup event handler, tower deals AOE damage to creeps
4. Tower kills the creep that has the debuff
5. Cleanup event gets triggered a second time!

Cleanup event getting triggered more than once is a problem because some cleanup event handlers free resources. For example, the CbStun buff destroy's the stun effect inside it's cleanup event handler.

Therefore, it's logical to enforce a rule that after the cleanup event is triggered, no other events are triggered in the buff. This is done by setting a flag.

# Damage event

When should damage event be emitted? Naive answer is "every time the tower deals damage" but that conflicts with many tower scripts.

## Damage event SHOULD NOT be emitted from doSpellDamage().

See "Tentacle Spawn" tower.

> The tentacle has a 25% chance to rend a target, making it suffer 3% increased spell damage and dealing 20 spell damage per second for 6 seconds. Does not stack.

Periodic damage effect is implemented as a debuff that's applied when the tower damages a target. Periodic damage does the damage to the target using doSpellDamage(). If doSpellDamage() were to emit the damage event then the damage caused by the debuf would be able to trigger a new application of the debuff. A debuff being able to refresh itself is not the correct behavior, therefore doSpellDamage() shouldn't emit damage events.

## Damage event SHOULD be emitted from doAttackDamage()

See "Militia Watchtower" tower.

> Militia guardians throw axes to up to 3 enemies at once, but each attack has 33% chance to miss.

Tower throws extra projectiles (axes) that deal damage using doAttackDamage(). Chance to miss is implemented in the damage event handler. Therefore, damage event needs to be emitted from doAttackDamage(), otherwise extra projectiles would never miss.

## Damage event SHOULT NOT be emitted recursively from damage event handler

See "Star Gazer" tower.

> This tower deals an additional amount of spell damage to its target equal to 100% of its attack damage. If the creep is immune this damage is dealt as energy damage equal to 80% of its attack damage not affected by level bonus.

This tower has a damage event handler which calls doAttackDamage() for some immune targets. Damage event handler has 100% chance. If the damage event handler could recursively emit more damage events, then this would cause infinite recursion for this tower.

# Event.isMainTarget()

## Event.isMainTarget() should be true for main tower attacks.

Includes simple direct attacks on creeps, main target of splash attack, main target of bounce attack.

## Event.isMainTarget() should be false for non-main targets of splash attack and all calls to doAttackDamage().

Check "Fragmentation Round" item.
In handler for projectile hit event tower checks that isMainTarget() is false. According to tower description, projectile hit event should apply to "further fragments and splash damage".

## Event.isMainTarget() only matters for damage and damaged events.

Because it's only used inside those events.

# Event.isSpellDamage()

## Event.isSpellDamage()

Used with significance only in damaged event handlers, there it matters where it's true or false. It's also used in damage events but without significance, like this:

`if Event.isSpellDamage() then stop event handler`

Meaning that can set it to false for all damage events.

# Autocast.buff_type

Description from engine doc:

<blockquote>
AUTOCAST_buffType is the buff type of the buff, that this autocast will apply onto units. You must enter your used BuffType here for two reasons:
First, the tower uses this buff type to check if a unit already has the buff. If it has, it will target another unit instead. Second, if you leave the event handler "onAutocast" totally empty, but state a buff type
here, then the autocast will automatically apply this buff onto the targeted unit using the towers level as buff power and buff level.
If the only thing your autocast does is applying the buff onto the target, then do it like this. Leave the handler empty. The enigne will apply the buff for you (which is a bit more performant than calling the
autocast handler which then applies the buff). However, if your spell does something else in addition to casting this buff, you have to use the autocast handler and apply the buff yourself. If the autocasthandler
is not completely emtpy, the engine won't apply the buff for you.
But even if you apply the buff by yourself, state its buff type here, so the engine will do the check if the target already has the buff.
If you want to cast your buff by yourself and want that the tower also casts it onto units that already have it, then set AUTOCAST_buffType to 0, then the engine will not check if the unit already has the buff
</blockquote>

"If target unit already has the buff type, autocast will target another unit". What about autocast that uses the target of tower's attacks? Which target will it switch to?
Tested this with "Small Frost Fire" tower by building 3 of them. That tower deals debuffs to units in radius around main target. What you would expect is that towers would shoot at a group of mobs, apply the debuff and then switch to the next group that doesn't have the debuff yet. That didn't happen, autocast kept casting on targets that already had the debuff until they went out of range.

Maybe this feature only works for aoe autocasts.

