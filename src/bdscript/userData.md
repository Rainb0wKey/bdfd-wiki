# $userData
Returns a specific property of a Discord user.

```admonish info
Image properties return a direct URL and will be empty if not set.
```

## Syntax
```
$userData[User ID;Property]
```

### Parameters
- `User ID` `(Type: Snowflake || Flag: Emptiable)`: The ID of the user you want to get information from (defaults to the command author if left empty).
- `Property` `(Type: Enum || Flag: Required)`: The specific user property to retrieve.

```admonish info title="Available Properties"
- `globalName` — The user's global display name.
- `serverTag` — The text of the user's primary server tag (guild tag).
- `serverTagGuildID` — The ID of the server associated with the user's server tag.
- `serverTagBadge` — The image URL of the user's server tag badge.
- `avatarDecoration` — The image URL of the user's avatar decoration.
- `avatarDecorationSKU` — The SKU ID of the user's avatar decoration.
- `nameplate` — The image URL of the user's profile nameplate.
- `nameplateSKU` — The SKU ID of the user's profile nameplate.
- `nameplateLabel` — The label or name of the user's profile nameplate.
- `nameplatePalette` — The color palette of the user's profile nameplate.
- `isSystem` — Checks if the user is an official Discord system account (`true` or `false`).
- `isBot` — Checks if the user is a bot account (`true` or `false`).
- `publicFlags` — The user's public Discord flags bitfield (badges).
```

## Example
```
$nomention
Display name: $userData[$authorID;globalName]
Server tag: $userData[$authorID;serverTag]
Is bot?: $userData[$authorID;isBot]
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
    Display name: RainbowKey
    Server tag: BDFD
    Is bot?: false
```

```admonish question title="What is this?"
How [`$authorID`](./authorID.md) works?
```
