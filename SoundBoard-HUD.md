SS{sng}'s SoundBoard is a minimalist HUD offering up to 32 programmable buttons distributed in 4 pages of 8 buttons each.

## Configure the Applause HUD

### Configuration file

SoudnBoard HUD is configured via a notecard. The settings are grouped in the following sections:

  * [General]
  * [Page1]
  * [Page2]
  * [Page3]
  * [Page4]

#### [General]

**BackgroundTexture** <string> - Default: <empty string>
The area behind the buttons can display a texture. Here we can use the name of a texture that is inside the HUD's content or the UUID of any texture.

**BackgroundColor** <string> - Default: #000000
An hexadecimal representation of a color.
If we use a texture via `BackgroundTexture` we should use light background colors to make it visible.

**BackgroundAlpha** <float> - Default: 0.5
Transparency of the area behind the buttons.

#### [Page1], [Page2], [Page3], [Page4]

The HUD has four pages from 1 to 4. Each page has up to 8 buttons. In the notecard we assign sounds to each button of each page as follows: 

  1 = Emote#<sound>

  * **Emote**. The emote is said in nearby chat along the sound. This should be 

  * **<sound>**. This is the name of a sound inside the HUD's inventory or the UUID of any sound.

# What's next?

**We are here to help**. Use the [Contact](https://github.com/adrianomesl/script_shack_support/wiki/Contact) page to learn how to get support.

## Was this page helpful? 

If this page was not helpful enough or it's out of date; please let us know; **we want to make it better!**.

