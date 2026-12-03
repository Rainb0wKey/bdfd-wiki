# $findNumbers
Extracts every number found in the given text and joins them together using a separator.

## Syntax
```
$findNumbers[Text;(Separator)]
```

### Parameters
- `Text` `(Type: String || Flag: Required)`: The text to search for numbers.
- `Separator` `(Type: String || Flag: Optional)`: The separator used to join multiple found numbers (defaults to `, `).

## Example
```
$nomention
Found numbers: $findNumbers[$message]
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example I bought 3 apples and 12 bananas for 50 coins
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    Found numbers: 3, 12, 50
```

```admonish question title="What is this?"
How [`$message`](./message.md) works?
```
