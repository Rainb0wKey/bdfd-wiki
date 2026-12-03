# $auditLog
Returns the ID of the latest audit log entry in the current server.

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "View Audit Log"
```

## Syntax
```
$auditLog
```

## Example
```
$nomention
Latest audit log entry ID: $auditLog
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
    Latest audit log entry ID: 1578109722769358940
```
