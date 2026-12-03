# $checkChannelPerms
Returns `true` if `@everyone` has all of the provided permissions in the specified channel; otherwise, returns `false`.

```admonish tip
This function is useful for checking whether a channel is hidden (by checking `readmessages`) or locked (by checking `sendmessages`).
```

## Syntax
```
$checkChannelPerms[Channel ID;Permissions;...]
```

### Parameters
- `Channel ID` `(Type: Snowflake || Flag: Required)`: The ID of the channel to check permissions in.
- `Permissions` `(Type: Permission || Flag: Required)`: One or more permissions to check for `@everyone` (separated by `;`).

## Example
```
$nomention
Can everyone view and send messages here? $checkChannelPerms[$channelID;readmessages;sendmessages]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Can everyone view and send messages here? true
```

```admonish question title="What is this?"
How [`$channelID`](./channelID.md) works?
```
