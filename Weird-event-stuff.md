This is a collection of "proofs" for how some weird event stuff works. This is not documented anywhere and can only be guessed by looking at tower and item scripts.

# Damage event

When should damage event be emitted? Naive answer is "every time tower deals damage" but that conflicts with many tower scripts. By looking at tower scripts, it's possible to guess what the behavior should be.

## Damage event SHOULD NOT be emitted from doSpellDamage().

See "Tentacle Spawn" tower.

> The tentacle has a 25% chance to rend a target, making it suffer 3% increased spell damage and dealing 20 spell damage per second for 6 seconds. Does not stack.

In damage event handler, tower adds debuff that deals periodic damage to creep. Periodic damage is dealt using doSpellDamage(). If doSpellDamage() emitted damage event, then that would call tower's damage event handler and cause debuff to apply again (25% chance). Debuff deals damage 6 times over 6 seconds, chance of debuff is 25%, so that's very close to 100% chance of debuff staying forever on the mob because it keeps triggering itself.

## Damage event SHOULD be emitted from doAttackDamage()

See "Militia Watchtower" tower.

> Militia guardians throw axes to up to 3 enemies at once, but each attack has 33% chance to miss.

Axes deal damage using doAttackDamage(). Missing mechanic is implemented in damage event handler. Therefore, damage event needs to be emitted from doAttackDamage() so that axes can miss.

## Damage event SHOULT NOT be emitted recursively from damage event handler

See "Star Gazer" tower.

> This tower deals an additional amount of spell damage to its target equal to 100% of its attack damage. If the creep is immune this damage is dealt as energy damage equal to 80% of its attack damage not affected by level bonus.

This tower has a damage event handler and inside it it calls doAttackDamage(). Handler has 100% chance. If damage event handler could recursively emit more damage events, then this would cause infinite recursion.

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
