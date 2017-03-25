= Icecap Protocol: Channel =

== Channel List ==
Lists all defined channels
{{{
1;channel list
}}}

**Optional Parameters**
 * network - The network you want the channellist from (not implemented yet)

=== Channel Join ===
Join a channel.

{{{
1;channel join;network=ircnet;mypresence=mynick;channel=#channel
}}}

== Channel Part ==
Part a channel.
{{{
1;channel part;network=ircnet;mypresence=mynick;channel=#channel
}}}

== Channel Names ==
Gets a list of all users on a channel. A list of connected users is sent on a channel join event, so this is only used when a client reconnects to Icecap and needs the list of users in an already connected channel.
{{{
1;channel names;network=ircnet;mypresence=mynick;channel=#channel
}}}

== Channel Change ==
Change some attribute of the channel.
{{{
1;channel change;network=ircnet;mypresence=mynick;channel=#channel;topic=Ehlo World
}}}

TODO - will this also do channel modes?