# $randomInt
Returns a random whole number between `Min` and `Max` (both included).

```admonish info
This function always returns whole numbers (integers), even if [`$enableDecimals[]`](./enableDecimals.md) is used. To generate numbers with decimals, use [`$random[]`](./randomComplex.md) or [`$random`](./random.md) instead.
```

```admonish tip
Unlike [`$random[]`](./randomComplex.md), this function **can** return the `Max` value itself.
```

```admonish info
Every function call generates a new number automatically, so [`$optOff[]`](./optOff.md) is not required.
```

## Syntax
```
$randomInt[Min;Max]
```

### Parameters
- `Min` `(Type: Integer || Flag: Required)`: The minimum possible whole number to generate.
- `Max` `(Type: Integer || Flag: Required)`: The maximum possible whole number to generate.

## Example
```
$nomention
Your lucky number: $randomInt[1;10]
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
    Your lucky number: 10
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
    Your lucky number: 8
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
    Your lucky number: 1
```
