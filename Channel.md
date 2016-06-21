In order to track channel info like what channels the client is currently in, the users in those channels, the status of those users (like op/voice), you need to use the channel plugin. You can enable it like so:

```coffeescript
require 'squelch-client'
client = new Client opts
client.use(require('squelch-client/plugins/channel')())
```

Doing so will enable the following methods:

# Client
The channel plugin will enable the following to the Client.

## Methods

### channels()
Returns an Array of [Channel](#channel) objects of all channels the client is in.

### getChannel(name)
Returns the [Channel](#channel) object if the client is in that channel.

### isInChannel(name, [nick])
Returns true if `nick` is in the channel `name`. Nick defaults to the client's nick.

### mode(chan)
Returns an Array of modes for a channel.

# Channel
An object containing some information about an IRC channel, and also some convenience methods.

## Methods

### name(), toString()
Returns the name of this channel.

### client()
Returns the client this channel is associated with.

### topic()
Returns the topic of this channel.

### topic(topic)
Sets the topic of this channel.

### topicSetter()
Returns the hostmask of the person who set the topic.

### topicTime()
Returns when the topic was set.

### users()
Returns a list of all users in this channel.

### ops()
Returns a list of all users in this channel that are ops.

### voices()
Returns a list of all users in this channel that are voices.

### normalUsers()
Returns a list of all users in this channel that have no special status.

### contains(nick)
Returns true if `nick` is in the channel.

### getStatus(nick)
Returns the status symbol of `nick` in the channel (`@` for op, `+` for voice, empty string for normal, undefined if user isn't in the channel).

## Convenience Methods
The following are convenience methods that apply only to this channel. See [[Client]] for full documentation.

### part([reason], [cb])
### kick(user, [reason])
### mode()
### mode(modeStr)
### ban(hostmask)
### unban(hostmask)
### op(user)
### deop(user)
### voice(user)
### devoice(user)
### msg(msg)