Ideally we will have a concise and repeatable testing story for MaxMix devices. This includes hardware/component testing as well as software functionality. We want to have the confidence that any device built, whether it be for a friend in the discord or sold through some storefront, is going to work as expected.

To that end we will likely have two variants of the testing procedure:
1. End users testing their own devices to verify functionality in an ad-hoc manner.
2. Builders wanting to verify everything more aggressively and without assembling the device fully beforehand.

The ability to test basic functionality ad-hoc in a repeatable fashion is really useful for reporting bugs and testing after upgrades. It would be nice when offering support to say "try running the test suite and see if it works for you. At what step does it break?" or "The tests finish on 1.3 but after upgrading the light ring turns on but doesn't animate."
This kind of interactive test could also make sense as a sort of interactive tutorial to get new users started but that's a discussion for the future.

For builders the needs are more involved. There is a special kind of frustration one gets from completely assembling a MaxMix only to find out _one_ of the leds on the ring is dead. We want to prevent this kind of frustration and the wasted time that comes with it.
Much of this testing should be done _before_ assembly. I believe the best way to go about this is to design a jig to facilitate testing individual components. The jig should be easily built and well documented in its own right. Components should be easily attached/detached with no soldering and as few fasteners as possible. (ToDo HeuristicBishop: This should probably be described and documented in its own page)

For now we just have a list of items that _can_ be tested. After getting all of the ideas down we can prioritize them and get some real testing going.
We may also end up separating this testing roadmap into multiple roadmaps, separating out the hardware and software aspects.

# Components:

## Light Ring
* Do all of the lights work
* Do they uniformly brighten and dim
* Do each of the LEDs display Red, Green, and Blue. (no dead colors)

## Rotary Encoder
* Count the pulses on ~1 full rotation
** Count the pulses rotating clockwise and anticlockwise
* Does the push button work properly across multiple actuations

## OLED Display
* Are there any dead pixels
* Does the display animate fully across all pixels

## MCU (should this require a custom flash to run through the test procedure to validate basic hardware functionality?)
* Does it power on
* Does it flash the test firmware
* Does it count the pulses from the rotary encoder
* Does it animate the OLED
* Does it animate the light ring
* Does it count the push buttons
* Are additional pins operational (to support expansion/modding)