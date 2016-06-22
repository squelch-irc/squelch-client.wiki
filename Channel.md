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