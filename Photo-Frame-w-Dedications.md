** THIS DOCUMENT IS WORK IN PROGRESS AS OF 5 October 20204 ** The product mentioned in this page has not yet been released. 

**Photo Frame w/Dedications** (PFwD) is a complete remake of my retired product **Photo Frame**. PFwD is the same Photo Frame general concept but it comes completely re-designed and with a few super cool new features.

# Configure Photo Frame

The script requires the presence of a configuration file called `config.ini`. This configuration is divided into the sections: [General], [SlideshowSettings] and [Photos].

## General

**`DisplayFace` `<integer>` - Default `0`**. The face on which the images are displayed. If you use the provided frames, the texture face is `0`.

**`BackFace` `<integer>` - Default `1`**. The back face is where dedications are stamped. The dedication is optional but the script must know which face is the one on the back.

**`GlobalScale` `<decimal>` - Default `1.0`**. This global scale is applied to all photos by default. The scale is useful in cases when you may want the border area of the image to be hidden outside the boundaries of the frame. Unless every single photo in the set requires the same scale, the default value of `1.0` is the one to use.

**`FullBright` `yes | no` - Default `yes`**. If this setting is set to `yes` the face where the photos are displayed is set to full bright; which means that external light has no incidence on it... it will always be clearly visible. 

**`Mode` `slideshow | single` - Default `slideshow`**. If `Mode` is set to `single` then regardless of how many photos are inside the object's content or how many UUIDs are listed under the `[Photos]` section; only the first one will be displayed. 

**`AutoDetectPhotos` `no | yes` - Default `no`**. **Since version 3.0.0** the whole `[Photos]` section became optional. By setting `AutoDetectPhotos` to `yes` the script will search for photos inside the object's inventory. 

**`Orientation` `landscape | portrait` - Default `landscape`**. When `portrait` is set, the displayed image will be rotated 90 degrees.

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
The reason I explained this in such a seemingly weird way is that whether we buy the frame ourselves or someone sends it to us as a gift; we are able to receive a dedication from anyone and stamp it on a rezzed frame.
Since all the frames are copy/modify we can stamp every single dedication we receive on different frames... but each dedication can only be stamped in **ONE** frame.


