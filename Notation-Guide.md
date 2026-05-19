# Notation Guide

---

## Token Push

```
<body>
```

Pushes a token onto the stack. Body is a sequence of two-digit codes read left to right, two digits at a time.

```
<0805121215>      -- "hello"
<^080512 1215>    -- "Hello" (^ uppercases H)
<^08051212^15>    -- "HELLo" (block uppercase first 4)
```

---

## Token Emit

```
>.
>..
>...
```

Emits the token at the given dot depth. Dot count = depth from top of stack.

```
>.        -- top
>..       -- 1 below top
>...      -- 2 below top
```

---

## Char Emit

```
>.<n>
>..<n>
```

Emits single char at index `n` from the token at that depth.

```
>.1       -- first char of top token
>..3      -- third char of one-back token
```

---

## Slicing

```
>.-<n>          -- drop n from end
>.--<n>         -- drop n from start
>.i<a>x<b>     -- strict range  (> a and < b)
>.i<a>ex<b>e   -- inclusive range  (>= a and <= b)
>.ix<b>e       -- start to <= b
>.i<a>ex       -- >= a to end
```

---

## Uppercase

```
^<code>           -- single char uppercase
^<code><code>^    -- block uppercase
```

```
^08               -- H
^080512^          -- HEL
```

---

## Repeat Emit

```
&<expr><count>          -- repeat emit expression N times
&<expr><count>p<len>    -- repeat emit N times, parser lookahead = len chars
```

`&` prefixes any emit expression and repeats it. The number immediately after the expression is the repeat count. Without `p`, the parser captures exactly 2 characters of the emit expression -- meaning it sees `>.` only.

`p<len>` extends the parser lookahead to `len` characters, allowing it to capture longer emit expressions including dots, slices, and operators.

```
&>.2            -- emit >. twice           (lookahead=2, captures >.)
&>.2p3          -- emit >.. twice          (lookahead=3, captures >..)
&>.2p4          -- emit >... twice         (lookahead=4, captures >...)
&>.-12p5        -- emit >.-1 twice         (lookahead=5, captures >.-1)
&>.i2ex4e2p10   -- emit >.i2ex4e twice     (lookahead=10, captures full range expr)
```

The lookahead length directly maps to how many characters of the emit expression are consumed -- dot count falls out naturally from that length.

---

## Whitespace

```
&<ws>     -- whitespace variant (only when not followed by > which would be repeat emit)
&s        -- space (explicit)
&t        -- tab
&n        -- newline
&r        -- carriage return
```

Bare `&` with no following `>` or emit expression is always whitespace. `&` followed by `>` is always a repeat emit.

---

## Global Char Index

```
!<n>      -- char at global encounter index n
```

---

## Full Grammar

```
message     = token*
token       = push | emit | whitespace | globalref

push        = "<" body ">"
body        = code*
code        = [0-9]{2}
            | "^" [0-9]{2}
            | "^" ([0-9]{2})+ "^"

emit        = ">" dots slice?
repeat      = "&" ">" dots slice? [0-9]+ ("p" [0-9]+)?
dots        = "."+
slice       = charindex | subtractend | subtractstart | range
charindex   = [0-9]+
subtractend = "-" [0-9]+
subtractstart = "--" [0-9]+
range       = "i" bound "x" bound
bound       = [0-9]* "e"?

whitespace  = "&" ("s" | "t" | "n" | "r")
            | "&"   -- bare & = space, only when not followed by ">"
globalref   = "!" [0-9]+
```

---

## Full Example

"Hell Hello Mr Claude I'm Kiso"

```
<^080512 1215>      -- push "Hello"
<^13182315>         -- push "Mr"
<^031201210405>     -- push "Claude"
<^09461309>         -- push "I'm"
<^11091915>         -- push "Kiso"

>.                  -- "Kiso"
&
>..                 -- "I'm"
&
>...                -- "Claude"
&
>....               -- "Mr"
&
>.....-1            -- "Hello" minus last char = "Hell"
&
>.....              -- "Hello"
```

Result: `Kiso I'm Claude Mr Hell Hello` -- adjust push order to match desired output order.
