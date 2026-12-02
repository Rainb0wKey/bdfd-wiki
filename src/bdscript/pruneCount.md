# $pruneCount
Returns how many inactive members would be kicked if a prune were run.

## Syntax
```
$pruneCount[Days;(Role ID;...)]
```

```admonish warning title="Permissions"
Required permissions that the bot must have for this function to work properly: "Kick Members", "Manage Server"
```

### Parameters
- `Days` `(Type: Integer || Flag: Required)`: The number of days a member must have been inactive to be counted (must be between 1 and 30).
- `Role ID` `(Type: Snowflake || Flag: Optional)`: Also count inactive members who have only the specified role(s). You can provide multiple role IDs separated by `;`.

```admonish info
By default, only members with no roles are counted. You can include members who hold specific roles using the `Role ID` parameter.
```

## Example
```
$nomention
Members to be pruned (inactive for 7 days): $pruneCount[7]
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
    Members to be pruned (inactive for 7 days): 15
```
