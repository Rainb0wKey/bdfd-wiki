# $serverData
Retrieves a specific property of a server.

## Syntax
```
$serverData[Guild ID;Property;(Separator)]
```

### Parameters
- `Guild ID` `(Type: Snowflake || Flag: Required)`: The ID of the server you want to get information from. If left empty, the function applies to the current server.
- `Property` `(Type: Enum || Flag: Required)`: The specific server property to retrieve.
```admonish info title="Available Properties"
- explicitContentFilter
- safetyAlertsChannelID
- approxMembers
- invitesPausedUntil
- nsfwLevel
- verificationLevel
- maxStageVideoChannelUsers
- raidDetectedAt
- name
- banner
- systemChannelID
- afkTimeout
- dmsPausedUntil
- ownerID
- preferredLocale
- boostCount
- rulesChannelID
- publicUpdatesChannelID
- dmSpamDetectedAt
- defaultNotifications
- maxVideoChannelUsers
- afkChannelID
- icon
- vanityURL
- mfaLevel
- approxOnline
- description
- premiumTier
- widgetChannelID
- splash
- discoverySplash
- features
- maxMembers
- widgetEnabled
- progressBar
- id
```

- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple values when the selected property returns a list (defaults to `, `).


## Example
```
$nomention
Server Name: $serverData[;name]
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
    Server Name: Bot Designer for Discord Official Server
```
