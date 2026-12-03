# $searchMembers
Returns the IDs of members **on the current server** whose username or nickname **starts** with the given query.

## Syntax
```
$searchMembers[Query;(Limit;Separator)]
```

### Parameters
- `Query` `(Type: String || Flag: Required)`: The text to search for at the beginning of a member's username or nickname.
- `Limit` `(Type: Integer || Flag: Optional)`: The maximum number of member IDs to return (defaults to `10`).

```admonish info
The `Limit` must be between `1` and `1000`.
```

- `Separator` `(Type: String || Flag: Optional)`: The separator used to divide multiple returned member IDs (defaults to `, `).

## Example
```
$nomention
Matching member IDs: $searchMembers[$message]
```

```discord yaml
- user_id: 390515191819010058
  username: RainbowKuba
  color: "#E67E22"
  content: |
    Hello! My user id is 390515191819010058
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example Rainbow
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Matching member IDs: 803569638084313098, 390515191819010058
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example RainbowKey
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Matching member IDs: 803569638084313098
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example LolXdsixsevenhahaahaBDFDDDD
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Matching member IDs:
```

```admonish question title="What is this?"
How [`$message`](./message.md) works?
```
