Parcel Music Changer is a system that allows a parcel owner to let anyone set their parcel's music stream in a secure and controlled way.

The system is composed of two parts: a **server** which is under the parcel owner's exclusive control and one or more **tuners**. The tuners are objects that allow users to select a stream station from a list of authorized stations that the parcel owner configured in the server.

## Configuration

Both components require configuration. The server is where the bulk of it is necessary. The tuner only needs to know the channel to use to communicate with the server.

### [General]

**Channel** integer - Default: 1010 **MUST CHANGE!**

The server and all the tuners need to use the same channel number for the communication to occur.
**This is the only setting that is also required in the tuner's configuration file**.

**FallbackStreamIndex** integer - Default: 1

This setting is the index of the stream that should be used as fallback. The value 1 refers to the first entry under the section [MusicStreams] (see below).
If `FallbackStreamIndex` is set to zero, then no fallback occurs; hence whatever station is playing will remain.

**ResetParcelMusicURLTimeout** integer - Default: 360

When a user other than the parcel owner changes the station a timer is set to the value of this setting. Once elapsed the parcel music stream is set back to whatever `FallbackStreamIndex` is pointing.

This setting is meant to automatically reset the music stream on a parcel where a tuner is set to public access, meaning that anyone in SL can change it.


### [GrantList]

### [MusicStreams]
