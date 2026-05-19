# Stack Navigation

The stack is the core of Dott. Every `<>` push adds a token. Every `>.` expression retrieves from it by depth. The stack never pops -- all tokens stay addressable for the lifetime of the message.

---

## Pushing

```
<0805121215>      -- push "hello"
<231518120423>    -- push "world"
<^13182315>       -- push "Mr"
```

Tokens are pushed in encounter order. The most recently pushed token is always at depth 1.

---

## Retrieving by Depth

Dot count equals stack depth from the top:

```
>.        -- depth 1 -- top of stack
>..       -- depth 2 -- one below top
>...      -- depth 3 -- two below top
>....     -- depth 4
```

Given the pushes above (hello, world, Mr):

```
>.        -- "Mr"     (top)
>..       -- "world"  (one back)
>...      -- "hello"  (two back)
```

---

## Single Char Retrieval

Append a number after the dots to retrieve a single character at that index (1-based):

```
>.2       -- char at index 2 of top token
>..3      -- char at index 3 of one-back token
```

Given top = "world":
```
>.1       -- w
>.2       -- o
>.3       -- r
>.4       -- l
>.5       -- d
```

---

## Depth Never Resets

The stack grows monotonically across the entire message. A token pushed at the start is still accessible at the end -- it just requires more dots.

This means early pushes are expensive to reference later. The encoder should push tokens in reverse order of use frequency -- most-used tokens pushed last so they stay shallow.

---

## Global Char Index

Independent of the stack, Dott maintains a global char table built from first-encounter order during decoding. Reference it with `!<n>`:

```
!1        -- first char encountered
!5        -- fifth char encountered
!14       -- fourteenth char encountered
```

This is separate from stack depth -- it indexes individual characters, not whole tokens.

---

## Stack vs Global Index

| | Stack `>.` | Global `!n` |
|---|---|---|
| Unit | Whole token (word/phrase) | Single character |
| Address | Dot depth | Encounter order index |
| Use case | Repeated words | Repeated individual chars |
