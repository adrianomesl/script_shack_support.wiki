Cross Worlds Message Forwarder (CWMF) is a handy tool that allows us to forward an email message sent from RL to a private message sent in SL to one or more recipients.

## Configuration

### [General]

**TimerTick** float - Default: 60
This value determines how often will the script check for emails in the queue.
By default it will check once ever 60 seconds.

**ValidSenders** string - Default: (empty)
We can add a layer of security by restricting the email address from which the script will process messages.

### [Contacts]

This script is meant to be used to send messages to people we already know so we have to create a list with the people to whom we will want to send off line messages. 
Each line under this section must have the following general format: 

**Alias** (string) = **Avatar UUID** (key)

The **alias** is what we will use to target the corresponding avatar when we send the email, more about this follows. 

## Sending messages

Once our message forwarder is rezzed an configured, including a contacts list; We can start sending offline messages by sending emails to the in-world object where our script is running.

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

## Add on

