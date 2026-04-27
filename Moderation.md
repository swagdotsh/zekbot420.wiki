# Moderation Commands
Command | Aliases | Usage | Required Permission | Description
-- | -- | -- | -- | --
,ban | ,byebye | ,ban @user [reason] | Ban Members | Bans a mentioned member.
,unban | ,deban | ,unban <userId or userTag> | Ban Members | Unbans a user by ID or tag from ban list.
,kick | — | ,kick @user [reason] | Kick Members | Kicks a mentioned member from the server.
,timeout | ,mute, ,to, ,time | ,timeout @user <duration> [reason] | Moderate Members | Temporarily times out a member.
,untimeout | ,unmute, ,uto | ,untimeout @user | Moderate Members | Removes timeout from a member.
,warn | ,warning | ,warn @user [reason] | Moderate Members | Adds a warning entry to a user’s warning history.
,warnings | ,warns, ,warnhistory, ,wh | ,warnings [@user or userId] | Moderate Members for viewing others; none for self | Shows warning history (latest entries).
,unwarn | ,removewarn, ,delwarn, ,rmwarn | ,unwarn @user [#id\|recent N] [note] | Moderate Members | Removes a warning by ID or removes recent warnings.
,clear | ,purge | ,clear <amount> | Manage Messages(recommended) | Bulk deletes messages in the current channel.
,clearsnipe | ,cs | ,clearsnipe | Manage Messages(recommended) | Clears stored deleted-message snipe data for the channel.
,rmsetup | ,reactionmutesetup, ,setupreactionmute | ,rmsetup | Manage Roles, Manage Channels | Sets up reaction mute role and channel overwrites.
,reactionmute | ,rmute, ,rm | ,reactionmute @user [reason] | Manage Roles | Applies reaction mute role to a user.
,unreactionmute | ,unrmute, ,unrm | ,unreactionmute @user [reason] | Manage Roles | Removes reaction mute role from a user.

