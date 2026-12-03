# $getInviteInfo
Returns information about the provided invite code.

## Syntax
```
$getInviteInfo[Invite;Invite property]
```

### Parameters
- `Invite` `(Type: String || Flag: Required)`: The invite code or full invite URL to get information about.
- `Invite property` `(Type: Enum || Flag: Required)`: The information to get about this invite. Invite properties:

```admonish info title="Available Properties"
- `uses` — How many times this invite has been used.
- `channel` — The ID of the channel that this invite is for.
- `creationDate` — The creation date of this invite.
- `inviter` — The ID of the user who created this invite.
- `isTemporary` — Checks whether this invite grants temporary membership (`true` or `false`).
- `maxUses` — The maximum number of times this invite can be used (`0` if unlimited).
- `maxAge` — The duration (in seconds) before the invite expires (`0` if it never expires).
- `expiresAt` — The expiration timestamp in Unix seconds (empty if the invite never expires).
- `guildID` — The ID of the server this invite belongs to.
- `memberCount` — The approximate total number of members in the server.
```

## Example
```
$nomention
$argsCheck[>1;Please provide a valid invite code!]
$title[Invite Info]
$description[Uses: $getInviteInfo[$message;uses]
Channel: $getInviteInfo[$message;channel]
Date: $getInviteInfo[$message;creationDate]
Inviter: $getInviteInfo[$message;inviter]
Temporary: $getInviteInfo[$message;isTemporary]]
$color[#673ab7]
```

![Example](https://user-images.githubusercontent.com/69215413/122654170-88880280-d117-11eb-9123-947b48354ab6.png)
