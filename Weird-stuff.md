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
