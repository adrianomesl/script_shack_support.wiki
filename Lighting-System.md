Lighting System is a set of scripts created to allow home owners to setup lamps controlled by wall switches.

Most lamps in Second Life are clickable, which is good but in real life we don't touch the ceiling lamp to turn it on, we use wall switches. This Lighting System is meant to do exactly that same thing.

The package includes one switch, one light bulb and a foldable ceiling lamp which uses a projector to provide directional light.
These three objects are provided for demonstration purposes but they look decent enough to be used.

## Setup
The minimum setup we can build is composed by one switch and one lamp. One switch can control any number of lamps. At the same time, one lamp can be controlled by more than one switch.

### Controlling one lamp with multiple switches
When we set up one lamp to be controlled by more than one switch we have to specifically mark the lamp as having multiple switches: we are going to see this in detail in the **Configuration** section below, look for `HasMultipleSwitches`. 

## Switch configuration
### [General]

**ChannelSeed** key - Default: 00000000-0000-0000-0000-000000000000

The seed is used to calculate the communication channel therefore, the switch and the lamps it controls must have the same seed.

**FaceOff** integer - Default: 1

The number of the face to show when the switch goes to off position.

**FaceOn** integer - Default: 2

The number of the face to show when the switch goes to on position.

### [Sound]

**On** string/key - Default: click_sound

The sound to play when the switch goes to on position.

**Off** string/key - Default: click_sound

The sound to play when the switch goes to off position.

### [Lamps]

Here we list the lamps that are to be controlled with this switch by name.
**Enter one name per line**. 

## Lamp configuration
### [LightOn]
### [LightOff]
