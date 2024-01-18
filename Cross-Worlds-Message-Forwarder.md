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

