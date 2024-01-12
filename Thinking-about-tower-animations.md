Tower animations can potentially consume a lot of resources because there are so many towers:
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

Total frame count = 60 * 500 = 30000

Memory per frame = ~50KB

Total memory used = 30000 * 50KB = 1500000KB = 1.5GB

This means that we can expected that binary size will increase by about 1.5GB.

# Correct for real spritesheet size

Note that real memory size of spritesheets doesn't equal to [number of frames * frame memory size].
