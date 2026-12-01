# $pauseInvites
Temporarily disables server invites for a set time. 

## Syntax
```
$pauseInvites[Duration;(Guild ID)]
```

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Manage Server"
```

### Parameters
- `Duration` `(Type: Duration || Flag: Required)`: Sets how long server invites will stay disabled.
```admonish info
To turn invites back on immediately, enter `0` or leave this parameter empty.
```

```admonish tip
The duration must be between 1 second and 24 hours, and supports only `s` (Seconds), `m` (Minutes), `h` (Hours), and `d` (Days) time formats.
```

- `Guild ID` `(Type: Snowflake || Flag: Optional)`: The ID of the server where you want to pause invites. If left empty, the function applies to the current server.


## Example
```
$nomention
$pauseInvites[30m]
I have disabled server invites for 30 minutes!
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
    I have disabled server invites for 30 minutes!
```
