**Ultimate Card** (HHC) is a versatile **full permissions** celebration card system. Everywhere in the sales literature I claim that this is *the last card system you will ever buy*. Here's how I backup this claim: 

## Versatile

A celebration card usually have a nice design, sometimes also some kind of short message on one face and a custom text on the other side.

Most cards in the market offer this but HHC has a rare feature that makes it stand out: **when the card is rezzed, any person can touch it to make it rotate and expose the other side**.

If the recipient of a card want's to show it to other people or just hold it to show, they can *add it to the current outfit*. When held, the avatar's left arm is animated to hold the card in front of its eye line. 

## Full permissions

Being full perms, the owner of this system can give away an infinite number of cads with purchased or custom-made designs and messages. 

## Freedom to use any textures

The card mesh has two square faces that can be textured. Literally **any** texture can be displayed there. All that's needed is a couple of full perms textures that can be thrown inside the object's inventory and given away.

# How to use

In this section I'm going to guide you through the steps to setup a card to give away. 

## Create a copy

The first thing you will want to do is to create a copy of the object named **Ultimate Card**. I suggest that you rename it in a way that you can later find it in your inventory, for example: "To Mica for Xmas". 

Move this copy to the folder where you will want to keep it from now on. It's important that you do this at this point; it will make things easier later. 

## Change permissions

Right click on the object from your inventory and open the **Properties**. From there, make sure that the **Transfer** permission is unchecked. You can keep **Copy** and **Modify** checked. 

## Stamp the textures

There are two ways to do this, the best fit for you depends on how comfortable you are editing objects in world. 

Regardless of the method you choose I suggest that you start by rezzing the card. When you rez the card, the object will become larger; Don't worry about this, it is the expected behavior.

### Set the textures on the faces

Experienced SL users will prefer this method because it's the most reliable.

Open the object editor dialog and activate the **texture** tab (see image below).

<a title="View full size image" target="_blank" href="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/ss%20wiki%20-%20object%20editor%20screenshots%20-%20texture.png" rel="noreferrer noopener">
<img src="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/ss%20wiki%20-%20object%20editor%20screenshots%20-%20texture.png" width="600px" />
</a>

The image shows screenshots from FireStorm and LindenLab viewers. Make sure to:

  * Enable the "Select face" option.
  * Touch the one face you want to put the texture on to make it the only selected face.
  * Touch the texture square (Diffuse in FireStorm). This will open a dialog that lets you select the texture from your inventory.

You will have to repeat these steps for the other face.

### Drop the textures in the object's content

If you choose this method, for example because you want your recipient to have the texture itself as well as the card then **make sure that the textures are full-perms, this means: copy/modify/transfer**, otherwise they will get an error when they try to view the card. 

<a title="View full size image" target="_blank" href="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/ss%20wiki%20-%20object%20editor%20screenshots%20-%20content.png">
<img src="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/ss%20wiki%20-%20object%20editor%20screenshots%20-%20content.png" width="600px" />
</a>

  * Edit the card and activate the **Content** tab. 
  * Look for the textures in your inventory.
  * Copy the textures from your inventory and put them inside the card's content.
  * Rename the textures as **front** and **back**.

#### Rename the textures as **front** and **back**

This last step is very important so lets talk about it a bit more. 

Whenever the card is viewed, either held or rezzed, if a texture exists with the exact name **front**, this texture will be stamped in the front face. If a texture with the exact name **back** is present inside the object, then this texture will be stamped in the back face of the card.

The combinations here are multiple, for example: you could set the back face directly on the object's face and include the front face inside the card's content. This would allow your recipient to extract the texture and use it in other ways. 

# Deliver a notecard

This card can also deliver a notecard to the recipient. To activate this feature all you need to do is to put the notecard in the card's content.
There is no constraint for the name of the notecard but **only one notecard will be delivered**.

If a notecard is present, as soon as the recipient holds or rezzes the card, a message will notify them about it with the instructions to get it, like shown below: 

    This card has a notecard for you.
    Touch and hold for 2 seconds or more
    to take it.

This behavior will be available for as long as the notecard remains inside the card's content. 

# Animated Cards

Since v2.0.0 it is possible to create animated cards. 
The supported animation style is frame-to-frame. There are two options: 4 frames and 16 frames.

To create an animation, start by creating a texture with a 2x2 grid for 4 frames and 4x4 for 16 frames. The frames will show in the order displayed in the images below:

<a title="View full size image" target="_blank" href="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/UltimateCard-animated-card-2x2.png">
<img src="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/UltimateCard-animated-card-2x2.png" width="600px" />
</a>

<a title="View full size image" target="_blank" href="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/UltimateCard-animated-card-4x4.png">
<img src="https://raw.githubusercontent.com/adrianomesl/script_shack_support/refs/heads/main/images/UltimateCard-animated-card-4x4.png" width="600px" />
</a>

## Setting animation speed

Refer to the next section **Optional Settings** for detailed information about settings. The two settings involved in animations are:  

  * `AnimationMode` to specify the grid in use: "2x2" or "4x4".
  * `FrameDelay` to set the speed between frames in seconds. 

# Card Storage Music Box Compatibility

**Ultimate Card** is now compatible with **Card Storage Music Box** (sold separately). This means that when a card is rezzed by the Music Box, it communicates with the box to make it play a specific tune, previously loaded into the card. 

Refer to the **Optional Settings** section for detailed information.

# Optional Settings

With the new features *Card Storage Music Box** compatibility and *Animated Cards* configuration settings were added to the card. These settings are optional because integration with the music box and animated cards are optional features.
If you use any of those things, then you should read this section.

**`TuneID`: `<integer>` - Default `0`**. The ID of a tune from the catalog.

To make the Card Storage Music Box play a specific tune when the card is rezzed, give `TuneID` the ID of the tune you want from the 
<a href="https://scriptshack.net/apps/sl/card-storage-music-box/index.php?q=catalog&v=pretty" target="_blank">Tunes Catalog</a>.
The ID you need to use is the left-most number of each record. Each record has a URL where you can listen the tune directly from the source.

**`AnimationMode`: `none | 2x2 | 4x4` - Default `none`**.

Set the animation mode to 4 frames (2x2) or 16 frames (4x4).

**`FrameDelay`: `<float>``**. Frame delay in seconds.

This is the time each frame will remain in view. The shorter the time the faster the animation. In general, a 2x2 animation will look better with relatively higher delays while a 4x4 animation will feel better with lower delays. 

# What's next?

I do my best to create documentation that's as brief as possible and yet complete and helpful. If this document wasn't helpful, please reach out and let me know. 

TinkerByte.
