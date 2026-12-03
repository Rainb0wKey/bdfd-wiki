# $calculate
Calculates a math expression.

## Syntax
```
$calculate[Expression]
```

### Parameters
- `Expression` `(Type: String || Flag: Required)`: The math expression to solve.

### Signs
- `+` - Addition.
- `-` - Subtraction.
- `/` - Division.
- `*` - Multiplication.
- `%` - Modulo.
- `**` - Power.
- `()` - Parentheses you can put equations in.
- `floor(x)` — Rounds a number down to the nearest whole number (e.g., `floor(4.9)` -> `4`).
- `ceil(x)` — Rounds a number up to the nearest whole number (e.g., `ceil(4.1)` -> `5`).
- `round(x)` — Rounds a number to the nearest whole number (e.g., `round(4.5)` -> `5`).
- `abs(x)` — Returns the absolute (positive) value of a number (e.g., `abs(-7)` -> `7`).
- `sqrt(x)` — Returns the square root of a number (e.g., `sqrt(16)` -> `4`).
- `pow(x, y)` — Raises `x` to the power of `y` (e.g., `pow(2, 3)` -> `8`).
- `min(x, y, ...)` — Returns the smallest value among the given numbers (e.g., `min(5, 2, 9)` -> `2`).
- `max(x, y, ...)` — Returns the largest value among the given numbers (e.g., `max(5, 2, 9)` -> `9`).

## Example
```
$nomention
$enableDecimals[yes]
$calculate[$message] 🧠
```

```discord yaml
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example 10+5.9-9
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    6.9 🧠
- user_id: 803569638084313098
  username: RainbowKey
  color: "#E67E22"
  content: |
    !example min(5, 6, 8) + max(6, 7, 4)
- user_id: 1009018156494368798
  username: BDFD Support
  color: "#378afa"
  bot: true
  verified: true
  content: |
    12 🧠
```

```admonish question title="What is this?"
How [`$enableDecimals[]`](./enableDecimals.md) and [`$message`](./message.md) works?
```
