# $memberData
Returns a specific property of a member on the current server.

```admonish info
Timestamps are returned in Unix seconds and will be empty if not set.
```

## Syntax
```
$memberData[User ID;Property]
```

### Parameters
- `User ID` `(Type: Snowflake || Flag: Emptiable)`: The ID of the member you want to get information from (defaults to the command author if left empty).
- `Property` `(Type: Enum || Flag: Required)`: The specific member property to retrieve.

```admonish info title="Available Properties"
- `joinedAt` — The timestamp when the member joined the server.
- `boostingSince` — The timestamp when the member started boosting the server.
- `pending` — Checks if the member has not yet passed the server's membership screening (`true` or `false`).
- `flags` — The member's server flags bitfield.
- `didRejoin` — Checks if the member previously left and rejoined the server (`true` or `false`).
- `completedOnboarding` — Checks if the member has completed the server's onboarding (`true` or `false`).
- `startedOnboarding` — Checks if the member has started the server's onboarding (`true` or `false`).
- `bypassesVerification` — Checks if the member bypasses the server's verification requirements (`true` or `false`).
- `timeoutUntil` — The timestamp when the member's timeout expires.
- `nickname` — The member's server-specific nickname.
- `avatar` — The URL of the member's server-specific avatar.
- `banner` — The URL of the member's server-specific banner.
```

## Example
```
$nomention
Nickname: $memberData[$authorID;nickname]
Joined at: $memberData[$authorID;joinedAt]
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
    Nickname: RainbowKey
    Joined at: 1632944619
```

```admonish question title="What is this?"
How [`$authorID`](./authorID.md) works?
```

