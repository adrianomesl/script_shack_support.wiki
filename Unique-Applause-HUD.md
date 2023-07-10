SS{sng}'s Unique Applause HUD is Unique Applause system for personal use. All the functionality from our Applause system is compacted in a minimalist HUD. 

## Configure the Applause HUD

### Memory constraint

A configuration file will be processed up to the first *60 000 bytes*. Everything beyond this limit will be ignored to prevent the script from crashing due to memory overflow.

When updating the machine with a new set of emote phrases, it helps to sort the lines by length from shortest to longest. This way more lines will fit.

### Configuration file

Applause machine is configured via a notecard. The settings are grouped in the following optional sections:

  * [General]
  * [EmoteVars]
  * [Emotes]
  * [Sounds]

#### [General]

**ShowEmotes** (yes|no) - Default: yes
Whether the emote should be said in local chat or not.

**PlaySound** (yes|no) - Default: yes
Whether the sound should be played.

#### [EmoteVars]

We can define variables to be used in emote phrases to inject values in real time. A variable must have a name and a value; as shown in the example below:

    ArtistName = Paradorn


#### [Emotes]

List of phrases that are emoted in local chat by the avatar who clicks on the machine.
Since these are emotes the phrases must be written in third person **not including the author**, for example: `screams loudly`.

If we want to inject a variable we just use the name of the variable enclosed by `{}` like this: `screams {ArtistName}'s name loudly`. When this phrase is emoted everyone will see: `... screams Paradorn's name loudly`. 

Variables are not needed in most cases because the Applause machine allows us to update phrases on the fly, so we can just hardcode the artist name in the phrase.
However, using variables makes it easier to share phrases with other Applause users.

**Don't worry if all this is a bit confusing now. Just know that the feature exists and go on using the Applause machine without variables. You'll find out what they are good for when you need them**.

#### [Sounds]

You may use as many sounds as you want. The number is limited by available script memory. Keep in mind however that the script itself uses memory, as well as the list of emote phrases and, if you are using throttling, a record of users who have touched the object is also kept.

There are two ways you can use sounds: 

  * **Sound name**. If you have restricted permissions on a sound; the only way you can use them is to copy them inside the object hosting the script and invoke them by name.

  * **Sound UUID**. If you have enough permissions on a sound you own, you can use it's UUID. Also, if you know the UUID of a sound you don't own but it's available in SL, you can use it. 

**To get the UUID of a sound you own**: 

1. Open your inventory and look for the sound file.
2. Right-click on the sound to open the contextual menu.
3. Click the option: "Copy Asset UUID".

This will copy the UUID in your clipboard. From there, go to the settings notecard and paste the value as a line below the section titled [Sounds].

# What's next?

**We are here to help**. Use the [Contact](https://github.com/adrianomesl/script_shack_support/wiki/Contact) page to learn how to get support.

## Was this page helpful? 

If this page was not helpful enough or it's out of date; please let us know; **we want to make it better!**.

