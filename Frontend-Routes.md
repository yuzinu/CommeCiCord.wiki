+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/channels/@me` 
  + `FriendIndex`
    + `FriendIndexItem`
  + `DirectMessageIndex`
    + `DirectMessageIndexItem`
+ `/channels/@me/:directMessageId`
  + `DirectMessageIndex`
    + `DirectMessageIndexItem`
  + `MessageIndex`
    + `MessageIndexItem`
    + `MessageForm`
+ `/channels/:serverId/:channelId`
  + `ServerIndex`
    + `ServerIndexItem`
  + `ChannelIndex`
    + `ChannelIndexItem`
    + `MessageIndex`
      + `MessageIndexItem`
      + `MessageForm`
  + `MemberIndex`
    + `MemberIndexItem`