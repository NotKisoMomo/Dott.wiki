# Encoding Table

All characters encode as fixed two-digit decimal codes. The parser always reads exactly two digits -- no delimiters needed between codes inside a token body.

---

## Modifier

| Code | Meaning |
|---|---|
| `00` | Uppercase modifier -- next code is uppercase |

`00` is not a character -- it modifies the code that follows it. Use `^` notation as shorthand: `^08` expands to `0008` internally.

---

## Letters (01-26)

| Code | Char | Code | Char | Code | Char |
|---|---|---|---|---|---|
| 01 | a | 10 | j | 19 | s |
| 02 | b | 11 | k | 20 | t |
| 03 | c | 12 | l | 21 | u |
| 04 | d | 13 | m | 22 | v |
| 05 | e | 14 | n | 23 | w |
| 06 | f | 15 | o | 24 | x |
| 07 | g | 16 | p | 25 | y |
| 08 | h | 17 | q | 26 | z |
| 09 | i | 18 | r | | |

---

## Digits (27-36)

| Code | Char |
|---|---|
| 27 | 0 |
| 28 | 1 |
| 29 | 2 |
| 30 | 3 |
| 31 | 4 |
| 32 | 5 |
| 33 | 6 |
| 34 | 7 |
| 35 | 8 |
| 36 | 9 |

---

## Special Characters (37-70)

| Code | Char | Code | Char |
|---|---|---|---|
| 37 | space | 54 | / |
| 38 | ! | 55 | \ |
| 39 | ? | 56 | @ |
| 40 | . | 57 | # |
| 41 | , | 58 | % |
| 42 | : | 59 | & |
| 43 | ; | 60 | * |
| 44 | - | 61 | + |
| 45 | _ | 62 | = |
| 46 | ' | 63 | < |
| 47 | " | 64 | > |
| 48 | ( | 65 | ^ |
| 49 | ) | 66 | ~ |
| 50 | [ | 67 | ` |
| 51 | ] | 68 | \| |
| 52 | { | 69 | \n |
| 53 | } | 70 | \t |

---

## Whitespace Shorthand

Instead of using code `37` for space, Dott provides `&` shorthand tokens for all whitespace variants:

| Token | Meaning |
|---|---|
| `&` | Space (same as code 37) |
| `&t` | Tab (same as code 70) |
| `&n` | Newline (same as code 69) |
| `&r` | Carriage return |

The encoder emits `&` for human-authored notation and `37` in optimized output.

---

## Uppercase

| Notation | Meaning |
|---|---|
| `^08` | Single uppercase -- H |
| `^080512^` | Uppercase block -- HEL |

Single `^` before a two-digit code uppercases that one character. `^...^` wrapping multiple codes uppercases the entire block. The closing `^` is required only for blocks.
