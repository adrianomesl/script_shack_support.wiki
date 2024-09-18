**Photo Frame** is a script that lets you convert any object you own into a photo slide show with a fade-in/fade-out effect.

# Configure Photo Frame

The script requires the presence of a configuration file called `config.ini`. This configuration file has two sections: [General] and [Photos]. Since version 3.0.0 released on September the 17th, 2024 the [Photos] section is optional.

## General

**`DisplayFace` `<integer>` - Default `0`**. The face on which the images are displayed. If you use the provided frames, the texture face is `0`.

**`Orientation` `portrait | landscape` - Default `portrait`**. When `landscape` is set, the displayed image will be rotated 90 degrees. In most the default `portrait` value is the one to use.

**`FullBright` `yes | no` - Default `yes`**. If this setting is set to `yes` the face where the photos are displayed is set to full bright; which means that external light has no incidence on it... it will always be clearly visible. 

**`GlobalScale` `<decimal>` - Default `1.0`**. This global scale is applied to all photos by default. The scale is useful in cases when you may want the border area of the image to be hidden outside the boundaries of the frame. Unless every single photo in the set requires the same scale, the default value of `1.0` is the one to use.

**`DisplayTime` `<integer>` - Default `3`**. This is the amount of time in seconds that each photo is to remain in view before it starts to fade out.

**`TransitionSpeed` `none | slow | medium | fast` - Default `medium`**. The transition speed controls the whole fade-out/fade-in cycle; It's the time elapsed between the moment a photo starts to fade until the next photo is fully in view.
If `TransitionSpeed` is set to `non` there's no fade effect; the next photo appears instantly after the `DisplayTime` of the previous one.

**`AutoDetectPhotos` `no | yes` - Default `no`**. **Since version 3.0.0** the whole `[Photos]` section became optional. By setting `AutoDetectPhotos` to `yes` the script will search for photos inside the object's inventory. 

There are a few things to keep in mind when auto-detect mode is enabled:

  * The photos are displayed in the order they are arranged in the object's inventory. To set a specific order the photos have to be renamed in a way that they become sorted in alphabetical order; For example: by adding numerical or alphanumerical prefixes.

  * There is no way to set a scale per photo. When auto-detect mode is enabled, the global scale is applied to all of them.

## Photos

**This section is optional since version 3.0.0**.

If `AutoDetectPhotos` is set to `no` we have to list the photos under the `[Photos]` section in the configuration file.

In this section we need to list one photo per line respecting the following structure: 

    photo name or UUID , scale

Note that if we use the photo's name here, the image **must** be inside the object's inventory where the script resides. If we are able to extract the UUID of a photo, this is usually a better way because it doesn't matter where the photo is located... you don't even need to own it yourself. 

The `scale` component allows us to set a specific scale to each photo. This comes handy when we want to apply a scale to specific photos.

Also the photos are displayed in the order they are listed.


