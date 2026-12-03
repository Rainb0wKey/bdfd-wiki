# $bitwise
Performs bitwise operations on 64-bit whole numbers (integers).

```admonish info
Bitwise operations work directly on the binary representation (`0`s and `1`s) of whole numbers. Decimal numbers are not supported.
```

## Syntax
```
$bitwise[Operation;A;(B)]
```

### Parameters
- `Operation` `(Type: Enum || Flag: Required)`: The bitwise operation to perform.

```admonish info title="Available Operations"
- `and` (**Bitwise AND**) — Compares each bit of `A` and `B`, returning `1` only if both bits are `1` (e.g., `$bitwise[and;6;4]` -> `4`).
- `or` (**Bitwise OR**) — Compares each bit of `A` and `B`, returning `1` if at least one bit is `1` (e.g., `$bitwise[or;2;4]` -> `6`).
- `xor` (**Bitwise XOR**) — Compares each bit of `A` and `B`, returning `1` only if the bits are different (e.g., `$bitwise[xor;6;4]` -> `2`).
- `not` (**Bitwise NOT**) — Inverts all 64 bits of `A` (turns every `0` into `1` and every `1` into `0`). Does not use parameter `B`.
- `andNot` (**Bitwise AND NOT**) — Clears the bits in `A` that are set to `1` in `B` (e.g., `$bitwise[andNot;6;4]` -> `2`).
- `shl` (**Shift Left**) — Shifts the bits of `A` to the left by `B` positions (`A << B`), multiplying `A` by \(2^B\) (e.g., `$bitwise[shl;5;3]` -> `40`).
- `shr` (**Shift Right**) — Shifts the bits of `A` to the right by `B` positions (`A >> B`), dividing `A` by \(2^B\) without remainder (e.g., `$bitwise[shr;20;2]` -> `5`).
```
- `A` `(Type: Integer || Flag: Required)`: The first 64-bit integer value.
- `B` `(Type: Integer || Flag: Optional)`: The second 64-bit integer value.

```admonish warning
- When using `not`, leave `B` empty — it is not used.
- For all other operations (`and`, `or`, `xor`, `andNot`, `shl`, `shr`), `B` is required.
- When using `shl` or `shr`, the shift amount `B` must be between `0` and `63`.
```

## Example
Performing basic bitwise operations and checking whether a number is even or odd:

```
$nomention
AND (6 & 4): $bitwise[and;6;4]
OR (2 | 4): $bitwise[or;2;4]
XOR (6 ^ 4): $bitwise[xor;6;4]
Shift Left (5 << 3): $bitwise[shl;5;3]
Shift Right (20 >> 2): $bitwise[shr;20;2]
Parity of 14: $if[$bitwise[and;14;1]==0] Even $else Odd $endif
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
    AND (6 & 4): 4
    OR (2 | 4): 6
    XOR (6 ^ 4): 2
    Shift Left (5 << 3): 40
    Shift Right (20 >> 2): 5
    Parity of 14: Even
```

```admonish question title="What is this?"
How [`$if[]`](./if.md), [`$else`](./else.md) and [`$endif`](./endif.md) work?
```
