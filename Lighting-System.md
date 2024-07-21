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

The seed is used to calculate the communication channel, therefore the switch and the lamps it controls must have the same seed.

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
### [General]
[General]

**ChannelSeed** key - Default: 00000000-0000-0000-0000-000000000000

The seed is used to calculate the communication channel, therefore the lamp and the switch that controls it must have the same seed.

**Faces** Comma separated list - DefaultL: 1

This is a list of all the faces of an object that need to be turned into lights.
In the great majority of cases we only want to have one face as light source because whether we use projectors or not, the we can't really control where light is coming out from.
The only reason why we may want to set more than one face here is to take advantage of the fact that these faces will change color and glow... thus for aesthetic purposes only.

### [LightOn] and [LightOff]

The other two configuration sections correspond to the settings of the light and faces when the lamp is on and when the lamp is off. Both states have the exact same attributes so we will describe them once. 

**LampColorHex** Hex - Default: ffffff

The color of the light and also of the face(s) listed above.

**ProjectorTexture** string/key - Default: none

By default `ProjectorTexture` is empty which means that the light will not use a projector; Instead it will be a normal light bulb.
To use a projector we need to specify the UUID of a texture or the name of a texture that is inside the object's inventory along with the script.

The rest of the attributes are related one to one with LSL Light properties. I won't get into details here but I will enumerate them and provide you a like to the official Wiki with everything you need to know about them: 

**LightIntensity** Float

**LightRadius** Float

**LightFalloff** Float

**LightFov** Float

**LightFocus** Float

**LightAmbience** Float

**GlowIntensity** Float

**ColorAlpha** Float


[LSL Light - Second Life Wiki](https://wiki.secondlife.com/wiki/Category:LSL_Light)

## Included resources

The package includes multiple objects to help you get started with Lighting System.

### Light bulb

A simple mesh that looks like a light bulb. This object includes the lamp script and will work out-of-the box with the provided switch.

### Directional light

A low poly foldable lamp. This object has two linked parts which allow you to fold and rotate the lamp to aim the light to any direction.
This lamp includes the lamp script in projector mode. The projector texture used in this lamp is also included in the package: look for `light_projector-circle_light-white_20blur - cmt`.

### Single button two-states switch
The provided switch object is a wall mounted switch with a two state button. The button can be in one of two possible states: on and off. The object is animated by using one face for the on position button and another face for the off position button. These faces are referenced in the **Switch configuration** section as `FaceOn` and `FaceOff`. 

This switch has a all-in-one version of the script including: light control + sound control + switch state control.
You can use this script in any object you own provided that the object has two alternate faces dedicated to the on and off positions.

If your custom switch does not work this way, don't worry: you are covered... please keep on reading.

### Prim cube with 