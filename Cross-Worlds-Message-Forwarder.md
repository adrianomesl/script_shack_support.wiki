Cross Worlds Message Forwarder (CWMF) is a handy tool that allows us to forward an email message sent from RL to a private message sent in SL to one or more recipients.

## Configuration

### [General]

**TimerTick** float - Default: 60

This value determines how often will the script check for emails in the queue.
By default it will check once every 60 seconds.

**ValidSenders** string - Default: (empty)

We can add a layer of security by restricting the email address from which the script will process messages.

### [Contacts]

This script is meant to be used to send messages to people we already know so we have to create a list with the people to whom we will want to send off line messages. 
Each line under this section must have the following general format: 

**Alias** (string) = **Avatar UUID** (key)

The **alias** is what we will use to target the corresponding avatar when we send the email, more about this follows. 

## Sending messages

Once our message forwarder is rezzed an configured, including a contacts list; We can start sending offline messages by sending emails to the in-world object where our script is running.

### Object's email address

When the script enters the `running` state its email address is said to the owner. At any time, while the script is in `running` state, we can touch the object to get the email address again.

**Please, be aware that an object's ID changes every time we rez it. Make sure to use the right email address when you send emails to it**.

### The email

In our message we need to specify the recipients and the message. These messages are going to stay in our email history so we also want to have a way to easily identify them for future reference if needed.

An email message must be formatted as follows: 

#### To

The email recipient is going to be the in-world object where the script is running. The object will say its email address when it changes to the running state but we can make it say it again by touching it.

#### Subject

The subject of the email is where the most interesting things happen: we must respect the following format:

    Some text@list,of,aliases

The subject is composed of two parts separated by an ampersand. The fist part is a text that describes the message. This text should be something that would help us identify the message in the future. This part is discarded by the message forwarder. 

The part after the ampersand is a comma separated list of aliases. If you remember from the `[Contacts]` section above, we define an alias for every single contact in our list; That is the alias we use here.

Here's the included configuration file:

    [General]

    # How often to check for messages, in seconds
    TimerTick = 60

    # Comma separated list of authorized email addresses
    ValidSenders = 

    [Contacts]
    # Use aliases to identify each contact and map them to in-world avatar UUID

    adrianome = 7f4a16a7-ee86-4dc7-b9b7-38196574f6de

    me = MY_OWN_AVATAR_UUID
    mica = MICA_AVATAR_UUID
    jan = JAN_AVATAR_UUID


Based on this contacts list, if I wanted to send a message to *AdrianOme* the email subject would look something like this: 

  A test message @adrianome

Again, the part before the ampersand (in this case: *A test message*) is there only so we can identify the purposes of these messages when we look at them in our sent box... **this text is discarded by the script**.

#### Body

The body of the email is the message we want to send.

**The problem of line breaks**
For the moment, the line breaks are not going to be respected so we implemented a workaround to be able to add them to our messages.
Wherever we want to add a line break we need to inject the sequence `\n`. For example:

    Hey\n
    \n
    I just wanted to let you know that I won't be able to make it online today.\n
    See you tomorrow.

These `\n` sequences will be replaced by actual line brakes and displayed properly to the recipient.

## Add-on

### Introduction

As it is customary at **Script Shack {sng}**, the package includes a ready-to-use gadget that we can rez, configure and start using quick. This gadget is purposefully simple: it's just a box.

A gadget that is used to receive and forward messages however allows for some cook things added to it such as light indicators and other decorative components. These things however would require some scripting to work. If this logic was embedded in the main script it would limit its customization options.

For this reason I decided to allow customization via an add-on that can be linked to the box and provide all the extra cool stuff. 
To allow the add-on to react to meaningful events a one-way communication occurs from the main script to all the linked children (the add-ons). Each children can have its own script that capture the messages and reacts accordingly.

### Working add-on

To make things more interesting, the package also includes a working fully-featured add-on that includes a decorative antenna and a set of light indicators.
The add-on script is full-perms so it can also be used as reference to create our own custom add-on.


