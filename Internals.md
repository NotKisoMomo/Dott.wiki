# Internals

---

## Encoder Architecture

The encoder runs in two passes.

### Pass 1 -- Frequency Scan

Split input into words. Count occurrences of each word across the full input. Words appearing 2+ times are candidates for stack registration.

### Pass 2 -- Emit

Walk the word list. For each word:

1. Already on stack -- emit `>.` at current depth, no push needed
2. Meets frequency threshold, not on stack -- push with `<body>`, record stack depth
3. Single occurrence -- encode inline without pushing

Stack depth tracking is critical. Every push increments depth for all previously pushed tokens. The encoder maintains a depth map:

```lua
{
    stack: { string },          -- ordered list of pushed tokens
    depthOf: { [string]: number }, -- word -> current dot depth
    globalChars: { [string]: number }, -- char -> global index
    globalCount: number,
}
```

When a word is pushed, all existing entries in `depthOf` increment by 1.

### Character Encoding

Each character in a word maps to its two-digit code from the encoding table. Uppercase characters emit `^` prefix (single) or wrap in `^...^` block if consecutive uppercase chars exceed 1.

---

## Decoder Architecture

The decoder maintains:

```lua
{
    stack: { string },         -- token stack, grows on every push
    globalChars: { string },   -- char encounter list
    globalCount: number,
}
```

### Push `<body>`

Read two digits at a time. Each pair maps to a character via the decoding table. `00` (uppercase modifier) reads the next two digits and uppercases the result. Append resulting string to stack.

### Emit `>.`

Count dots to get depth. Index into stack from top: `stack[#stack - depth + 1]`. Apply any slice expression to the result before appending to output.

### Slice Resolution

Applied after the base token string is retrieved:

- `-N` -- `string.sub(token, 1, -N - 1)`
- `--N` -- `string.sub(token, N + 1)`
- `iAxB` -- `string.sub(token, A, B)` with strict/inclusive adjustments

### Global Char Table

Every character emitted to output -- whether from a push decode or a direct emit -- is appended to `globalChars` on first encounter. `!N` indexes directly into this table.

---

## Lexer

The lexer produces a flat typed token stream from raw Dott notation. It never builds the stack or char table -- that is the decoder's job.

Token kinds:

```
push          -- { kind, body: string }
emit          -- { kind, depth: number, slice: SliceExpr? }
whitespace    -- { kind, variant: "s"|"t"|"n"|"r" }
globalref     -- { kind, index: number }
```

SliceExpr kinds:

```
charindex     -- { kind, index: number }
subtractend   -- { kind, n: number }
subtractstart -- { kind, n: number }
range         -- { kind, from: number?, fromEq: bool, to: number?, toEq: bool }
```
