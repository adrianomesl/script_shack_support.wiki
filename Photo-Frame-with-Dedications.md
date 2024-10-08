**Photo Frame w/Dedications** (PFwD) is a complete remake of the deprecated **Photo Frame**. PFwD is the same Photo Frame general concept but it comes completely re-designed and with a few super cool new features.

One recurring comment about this product is that it's complex. This is partially true. PFwD is a highly versatile script designed to turn any object into a photo frame so it's not limited to the provided frames.
This versatility comes with a certain complexity when it comes to setting it up. As you'll see as you keep reading, there are many settings at our disposal. But the fact is that PFwD is not complex at all and I will prove this to you by providing a **Quick setup guide** that will let you get going in no time.

The script requires the presence of a configuration file called `config.ini`. This configuration is divided into sections: [General], [SlideshowSettings] and [Photos]. A working configuration file is included in the package and in most cases the only part you will want to change is the [Photos] section... which is where you list the photos... but there's even another way to do things that lets you ignore the section altogether. 


# Quick setup guide

I added this section to make your life much easier if you are going to use the script with any of the provided frames. In the vast majority of situations, all you'll need is to follow this quick setup guide:

### You don't want to bother with UUIDs and time consuming settings?

  1. **Set `AutoDetectPhotos` to `yes`**.

  2. Drop the photos in the frame content. The slideshow will go in alphabetical order.

### Do you want to show only one photo instead of a slide show?

**Set `Mode` to `single`**.

If there are more than one photos, regardless of the value of `AutoDetectPhotos`, **only the first one in the list will be displayed**.

# Configure Photo Frame

## General

**`DisplayFace` `<integer>` - Default `0`**. The face on which the images are displayed. If you use the provided frames, the texture face is `0`.

**`BackFace` `<integer>` - Default `1`**. The back face is where dedications are stamped. The dedication is optional but the script must know which face is the one on the back.

**`GlobalScale` `<decimal>` - Default `1.0`**. This global scale is applied to all photos by default. The scale is useful in cases when you may want the border area of the image to be hidden outside the boundaries of the frame. Unless every single photo in the set requires the same scale, the default value of `1.0` is the one to use.

**`FullBright` `yes | no` - Default `yes`**. If this setting is set to `yes` the face where the photos are displayed is set to full bright; which means that external light has no incidence on it... it will always be clearly visible. 

**`Mode` `slideshow | single` - Default `slideshow`**. If `Mode` is set to `single` then regardless of how many photos are inside the object's content or how many UUIDs are listed under the `[Photos]` section; only the first one will be displayed. 

**`AutoDetectPhotos` `no | yes` - Default `no`**. The whole `[Photos]` section is optional. By setting `AutoDetectPhotos` to `yes` the script will search for photos inside the object's inventory. 

**`Orientation` `landscape | portrait` - Default `landscape`**. When `portrait` is set, the displayed image will be rotated 90 degrees.

**`DedicationIsPublic` `no | yes` - Default `no`**. We'll talk about dedications later in this document but for now it suffice to say that setting this property to `yes` will allow anyone touching the frame to see the dedication message, sender and date.

## Slideshow Settings

The settings under this section are only relevant if the `Mode` is set to `slideshow`. 

**`DisplayTime` `<integer>` - Default `3`**. This is the amount of time in seconds that each photo remains in view before it starts to fade out.

**`TransitionSpeed` `none | slow | medium | fast` - Default `medium`**. The transition speed controls the whole fade-out/fade-in cycle; It's the time elapsed between the moment a photo starts to fade until the next photo is fully in view.
If `TransitionSpeed` is set to `none` there's no fade effect; the next photo appears instantly after the `DisplayTime` of the previous one.

There are a few things to keep in mind when auto-detect mode is enabled:

  * The photos are displayed in the order they are arranged in the object's inventory. To set a specific order the photos have to be renamed in a way that they become sorted in alphabetical order; For example: by adding numerical or alphanumerical prefixes.

  * There is no way to set a scale per photo. When auto-detect mode is enabled, the global scale is applied to all of them.

**`BufferFace` `<integer>` - Default `-1`**. When the frame is set to `slideshow` it may occur that when a new image is displayed it starts blurry before it becomes crisp. Using a buffer face may help to mitigate this by pre-loading the photo before it goes into the display face.
All the frames provided in the package have a buffer face. Consult the included guide to know which is the right value for each frame.

## Photos (optional section)

If `AutoDetectPhotos` is set to `no` we have to list the photos under the `[Photos]` section in the configuration file.

In this section we need to list one photo per line respecting the following structure: 

    photo name or UUID , scale

Note that if we use the photo's name here, the image **MUST** be inside the object's inventory where the script resides. If we are able to extract the UUID of a photo, this is usually a better way because it doesn't matter where the photo is located... you don't even need to own it yourself. 

The `scale` component allows us to set a specific scale to each photo. This comes handy when we want to apply a scale to specific photos.
If the scale is missing it defaults to a fallback to the `GlobalScale` indicated under the `[General]` section. If `GlobalScale` is missing then the fallback scale of `1.0` is applied.

The photos are displayed in the order they are listed.

# Stamping a dedication

Dedications is a new feature aimed to allow people to have a cool nice gesture towards us... and us towards them. 
The reason I explained this in such a seemingly weird way is that whether we buy the frame ourselves or someone sends it to us as a gift; we are able to receive dedications from anyone and stamp them on rezzed frames.
Since all the frames are copy/modify we can stamp every single dedication we receive on different frames... but each dedication can only be stamped in **ONE** frame.

Dedications are delivered using the **Photo Frame Dedication Applier BOT** which is available for free in the Marketplace store. I'm not going to explain here how to use the BOT, this page is about the frame so let's talk about that.

When a frame is rezzed and running, that is: it's showing a slide show or a single photo; the owner can touch it. If the frame is virgin (a dedication has not been stamped) touching it will put it in listening mode. If an applier BOT is around, the connection will be established and the dedication will end up in the frame.

If the frame already has a dedication stamped, touching the frame will say in nearby chat: message, sender and date. 
Depending on the value given to `DedicationIsPublic` under `[General]`; this action can be performed by anyone or only the owner. 

# Responses to reviews

I thought that it would help to create a sort of fake-ish F.A.Q inspired in different feedback I've received.

**This takes a fair amount of work to set up. You must past each photo's UUID into a notecard, and then append some numbers after them**

As explained above using the UUIDs is optional. You can use the image names as long as you put the images inside the object's content.

The number mentioned here is the per-photo scale; which is optional. Now version 2 had a bug that threw an error if the scale was not specified. The fix to this bug along with the `AutoDetectPhotos` setting was released in version 3.0.0 on September the 17th 2024.

**This frame is too complex**

Since all you need to do to make this work is tune up a couple of settings as explained in the **Quick setup guide** above; I understand that by "complex" they mean that there's a lot to read. It's true, the configuration file may look intimidating because it has a lot of text in it, but most of it is help text; if you remove every commented line in the file, it comes down to eleven settings.

**I don't like that the frame looks touchable when I hover my mouse**

This complaint kind of made a lot of sense so I disabled the touch action. So following this update, every time you need to touch the frame you have to do this: 

  1. Right click on the frame to pull the contextual menu.

  2. Click on the `Touch` option.

There are three situations in which you need to touch the frame: 

  1. To wake the script up every time the script resets. 

  2. To sync with a **Photo Frame Dedication Applier BOT**.

  3. To make the frame speak in chat the dedication message, sender name and date.

