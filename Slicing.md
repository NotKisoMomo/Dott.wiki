# Slicing

Dott provides three slicing mechanisms that apply to any emit expression. All slicing is non-destructive -- the token on the stack is never modified.

---

## Subtract from End

```
>.-1      -- top token, remove last 1 char
>.-2      -- top token, remove last 2 chars
>...-3    -- 2 back, remove last 3 chars
```

Given top = "Hello":
```
>.-1      -- "Hell"
>.-2      -- "Hel"
>.-4      -- "H"
```

---

## Subtract from Start

Double dash subtracts from the front:

```
>.--1     -- top token, remove first 1 char
>.--2     -- top token, remove first 2 chars
```

Given top = "Hello":
```
>.--1     -- "ello"
>.--2     -- "llo"
>.--4     -- "o"
```

---

## Range Slicing with Inequality

```
>.i<a>x<b>       -- chars where index > a and < b  (strict)
>.i<a>ex<b>e     -- chars where index >= a and <= b (inclusive)
```

The `e` suffix on either bound makes it inclusive (`>=` or `<=`). Without `e` the bound is strict (`>` or `<`).

Given top = "Hello" (H=1 e=2 l=3 l=4 o=5):

| Expression | Indices | Result |
|---|---|---|
| `>.i1x5` | > 1 and < 5 | "ell" (2,3,4) |
| `>.i1ex5e` | >= 1 and <= 5 | "Hello" (1,2,3,4,5) |
| `>.i2ex4e` | >= 2 and <= 4 | "ell" (2,3,4) |
| `>.i1ex3e` | >= 1 and <= 3 | "Hel" (1,2,3) |
| `>.i3ex3e` | >= 3 and <= 3 | "l" (3) |

---

## Open Bounds

Either bound can be omitted:

```
>.ix4e      -- from start to index <= 4  (first 4 chars)
>.i2ex      -- from index >= 2 to end
```

---

## Combining with Depth

All slicing composes with any dot depth:

```
>...i2ex4e    -- 2 back, chars >= 2 and <= 4
>.....-1      -- 5 back, drop last char
>..--2        -- 1 back, drop first 2 chars
```

---

## Subtract vs Range

| Use case | Syntax |
|---|---|
| Drop N chars from end | `>.-N` |
| Drop N chars from start | `>.--N` |
| Extract a middle section | `>.i<a>ex<b>e` |
| Single char | `>.<n>` |
| From start to index N | `>.ix<N>e` |
| From index N to end | `>.i<N>ex` |
