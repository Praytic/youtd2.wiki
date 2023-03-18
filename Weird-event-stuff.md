This is a collection of "proofs" for how some weird event stuff works. There is no information about this in the original API documentation so need to guess by looking at tower and item scripts.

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
