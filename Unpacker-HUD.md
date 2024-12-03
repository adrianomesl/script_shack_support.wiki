**Unpacker HUD** is a versatile script designed to power unpacker HUDs for products of any level of complexity. The following scenarios are very well supported by this script: 

## Single folder

All the assets in the package go to a single folder in the target inventory.

## Multiple folders

Multiple buttons in the HUD send the assets to dedicated folders in the target inventory. Ideal for larger projects with a lot of assets that benefit from the organizational advantages of a split folder structure.

## Easy to customize

The HUD can be setup by means of a one-time-use configuration notecard that defines the HUD behaviour and content.
Setting up a HUD is a one-time thing but you can do it as many times as you need by dropping a notecard called `config.ini` in the content.

# Package content
# Unpacker HUD

Unpacker HUD is our own custom unpacking tool shipped with most of Script Shack and Bot Life products.

This HUD is designed to support complex products with hundreds of files distributed across multiple folders, as well as simple packages with just a few files.

Please refer to the Wiki page for the most complete and up-to-date information about this product's capabilities and instructions for use.

## Package content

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