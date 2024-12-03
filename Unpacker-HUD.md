**Unpacker HUD** is a versatile script designed to power unpacker HUDs for products of any level of complexity. The following scenarios are very well supported by this script: 

## Single folder

All the assets in the package go to a single folder in the target inventory.

## Multiple folders

Multiple buttons in the HUD send the assets to dedicated folders in the target inventory. Ideal for larger projects with a lot of assets that benefit from the organizational advantages of a split folder structure.

## Easy to customize

The HUD can be setup by means of a one-time-use configuration notecard that defines the HUD behaviour and content.
Setting up a HUD is a one-time thing but you can do it as many times as you need by dropping a notecard called `config.ini` in the content.

# Package content

The package contains for boxes inside. Each of the boxes must be rezzed to extract their content.

The boxes identified with the **script inside** seal contain your copy/transfer scripts. Save these scripts somewhere in your inventory; You will need them when you create your on unpackers.

### SS{sng} - Unpacker HUD: Main script inside (rez to open)

This is the script that goes into your HUD's root object. There is a sample `config.ini` file inside the package as well. Please, study it to see how to setup information buttons in your own HUD.

### SS{sng} - Unpacker HUD: Unpacker script inside (rez to open)

This is the actual **unpacker script**. Each button in your HUD that is meant to give inventory to your recipients must have this script inside.

### SS{sng} - Sample HUD Single folder (rez to open)

Contains a sample of Script Shack {sng}'s own unpacker HUD to show how it works. Includes a config.ini file which you can use to play around and learn.

### SS{sng} - Sample HUD Multiple folders (rez to open)

Contains a sample of Bot Life's own unpacker HUD to show how multiple folder unpackers work. Includes a config.ini file which you can use to play around and learn.

# COPY/TRANSFER Terms

You are not allowed to resell any of the scripts included in the package. If you choose to resell any of the scripts included in this package, you forfeit your right to support and may be reported to Linden Lab for breach of license.

You are required to **disable the transfer permission** before you distribute the unpacker with your products inside.

# Configuration

As mentioned above, only the `main` script needs to be configured. The script will detect when you drop a file called `config.ini` inside the content of the object that contains the main script and initiate the configuration process.

After all the settings have been processed, the `config.ini` file will be destroyed since it's no longer needed. If you need to change any settings, you have to drop a new configuration file to trigger the setup again.

## [General]

The settings `SoundId` and `SoundVolume` refer to the sound click sound that plays every time a button in the HUD is pressed.

**SoundId** string - Default: *no sound*

This is the UUID of any sound or the name of a sound that must exist inside the HUD's root content.

**SoundVolume** float (0.0 to 1.0) - Default: 0

This is self explanatory but keep in mind that everyone around the HUD user will hear this sound.

**AutoDetach** integer - Default: 0 (do not detach)

Any value grater than 0 will cause the HUD to auto-detach form the wearer after the inventory has been delivered. A value of 0 means that the HUD will **not** detach automatically. 
**This setting will be ignored in multiple-folder HUDs**. 

There are a few caveats that you need to be aware of if you want to use this feature:

  * There is no way to know if an inventory transfer failed or not. So every transfer request is assumed to have succeeded. 

  * There is not way to know if the recipient accepted the transfer or not. So the HUD will be detached even if the recipient declined the transfer.

I personally prefer to disable this and always include a **[close]** button in the HUD.

## [Info:*]

Information sections allow you to define text content to be displayed in a system dialog when a button in the HUD is pressed. You can add as many information buttons to your HUD as you need. Some use cases for these are:

  * Show your Marketplace store URL.
  * Social media links.
  * Brief contextual help.

The general format for this feature is the following:

    [Info:SomeName]

    This is the content that will be displayed in the dialog when the button
    with name "Info:SomeName" is pressed.

    You can include URLs here that will become clickable.

The script will look for a button having the name **Info:SomeName**. When this button is pressed, a dialog box opens with whatever text follows.

### Using the placeholder

This feature also allows you to put a placeholder in the text to be replaced with information at run time. Here's an example: 

    [Info:Marketplace]

    Visit our Markeplace store:

    {?}

As you see above, this info section is meant to show a link to the Marketplace store. The **{?}** symbol is the placeholder which will be replaced at run time with whatever the button has inside the **description field**.

**You can use only one placeholder**.

The purpose of this is to make it easier for you to change information that may change without the need to re-configure the script.

# Button types

The main script can identify a series of button types that determines their behaviour. The type of a button is given through the object's name field.

Here's a list of available types: 

## close

Any button having the word `close` in the name field will detach the HUD when pressed.

## package

A button named package is meant to contain deliverables in a single folder HUD.

## folder

This button type is similar to `package` but it is meant to contain deliverables in a multiple folders HUD.

## info:*

We already discussed the information buttons: The name of information buttons must be exactly the same declared in the configuration notecard 
**without** the enclosing **[** and **]**

# Caption

A single folder HUD can show the name of the product on a caption. The caption requires an object in the HUD to hold it having the name **caption**.
Study the **SS{sng} - Sample HUD Single folder (rez to open)** to know more; The caption holder in this HUD is the yellow prim.

The caption text will always be center-aligned with the holder prim's center point; Keep this in mind when you design your HUD.

## Caption's text

The text shown as caption comes from the one **package** button. This is the reason why a single folder HUD carries a single button called **package**. **Whatever text is inside the package button's description will be shown by the caption**.

# Folder names

When a HUD user presses an unpacker button, the button's content is copied to their inventory under a folder. You can control the name of this folder by setting it in the unpacker buttons' description field.

We'll learn more about this under **Prepare a HUD for distribution**.

# Prepare a HUD for distribution

An unpacker HUD is composed of a linkset with a main prim (the linkset root), and as many child prims as button's you need. 
In the case of a single folder HUD the linkset can also have an additional child for the caption.

## Single folder HUD

A single folder HUD is a HUD that has only one unpacker button containing all the deliverables. This kind of HUD **may** (not required) include a caption to show the product's name.

If you choose to have a caption then the one unpacker button's name must be **package**. If you don't intend to put a caption then the unpacker button can be called **folder**.

![Single folder unpacker button](https://github.com/adrianomesl/script_shack_support/blob/main/products/unpacker%20hud/single%20package%20guide%2002.png)

## Multiple folders HUD

A multiple folders HUD is a HUD that has multiple unpacking buttons, each of which has deliverables inside. 

Although technically you can use the caption in a multiple folders HUD, doing so could confuse your customers because there can only be one caption. I recommend to put descriptive names on the buttons themselves, as shown in the included sample HUD (the included multiple folders HUD is the one used by Bot Life to ship the NEXA robot avatar).

Each of the buttons containing deliverables must have the name **folder**. The description field must be the intended folder name that will be created in the recipient's inventory.

# What's next?

I rely on customers' feedback to improve this documentation. Please, if the information here is not helpful to you, **let me know!** so I can make it better.

Script Shack {sng}'s customers are entitled to join the support group; Make sure you ask TinkerByte to send you an invitation.
