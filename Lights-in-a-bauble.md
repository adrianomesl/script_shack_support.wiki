**Lights in a bauble** is a script created as a decoration item which acts as an omnidirectional light source that cycles through a preset list of colors at a given speed.
The script was originally created to be used as a light source for Christmas trees cycling through red, green and blue lights; However, the same script can be used in any situation where we want to create an ambience through lighting.

# Configuration

The script requires the presence of a notecard called `config.ini` having the following sections and settings: 

## General

**`Channel` `<integer>` - Default `1`**. The bauble accepts chat commands (see **Chat commands** below). By default the channel used is `1` but you can set any channel you want here.

**`Speed` `<float>` - Default `1.5`**. Time in seconds that each light color will remain active until moving to the next one.

The rest of the attributes in this section are related one to one with LSL Light properties. I won't get into details here but I will enumerate them and provide you a link to the official Wiki with everything you need to know about them:

**`LightIntensity` `<float>` - Default `1.0`**

**`LightRadius` `<float>` - Default `10.0`**

**`LightFalloff ` `<float>` - Default `0.75`**

[LSL Light - Second Life Wiki](https://wiki.secondlife.com/wiki/Category:LSL_Light)

## Colors

Under this section we just have to list the colors we want to cycle through as hexadecimal values. For example, the included configuration file comes configured to cycle through red, green and blue pure colors.

**Make sure to enter one color per line**

    [Colors]

    FF0000
    00FF00
    0000FF

## Chat commands

Here is a list of the available commands. To enter a command you need to specify the channel on which the script is currently listening. Remember that you set this value under `[General] - Channel`.

Suppose we use channel `1`; This is how a command is entered: 

    /1 command

### hide

Hides the bauble.

### show

Shows the bauble.

### reset

Resets the script.
Resetting the script turns off all lights and puts the script in `default` mode waiting to be turned on again.
