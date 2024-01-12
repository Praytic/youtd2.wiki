Tower animations will create bloat because there are so many towers.
Bloat might affect these areas:
* Binary size
* Load time
* VRAM

# Estimation

Total tower count = 700

But common and uncommon tiers reuse sprites between tier. So we should divide the number of common and uncommon towers by 2.

Common and uncommon tower count = 450

Unique common and uncommon tower sprite count = 225

Unique sprite count = 700 - 225 = 475 = 500 (round up for convenience)

FPS for animations = 30

Animation duration = 2 seconds

Frame count per tower = 60 frames

# Test
I created 500 duplicate spritesheets based on existing "boss stun" animation. Each spritesheet has 56 frames which is close enough to 60 frames. 
Note that each frame is 140x140 and currently some tower sprites are 300x300, so this test is a *lower bound*.

![2024-01-12 07_39_46-Window](https://github.com/Praytic/youtd2/assets/13269470/42d7fd43-56f4-4f41-b66b-a27cc1bab3e6)

Effect on load time = no change

Effect on binary size = +500MB

![2024-01-12 08_14_50-Window](https://github.com/Praytic/youtd2/assets/13269470/76f8c115-a462-4bc6-9f78-754f69c5af73)


# VRAM usage
VRAM usage is harder to estimate because the game only loads tower scenes which exist in the game.

So all 500 tower animations will never be loaded in VRAM.

Let's say player builds about 100 towers over the course of the game, including upgrades.

VRAM consumption per tower is around 5MB:

![2024-01-12 07_53_46-Window](https://github.com/Praytic/youtd2/assets/13269470/bd096a52-c2c1-46fd-a123-66fc5f74df44)
![2024-01-12 08_02_25-Window](https://github.com/Praytic/youtd2/assets/13269470/336b0e40-8999-42c7-9b1f-7115ec66a398)

Did a rough test where I added an animation to a tower with 54 frames.

So total VRAM usage from tower animations = 100 * 5MB = 500MB

Currently, the game uses 500MB VRAM usage so total VRAM usage with tower animations would be 1GB.

# Summary

Note that these results assume that tower animations have been properly packed. You can expect unpacked spritesheets to worsen the bloat by 4-5 times.

* Binary size = +0.5GB
* Load time = no effect
* VRAM = +0.5GB
