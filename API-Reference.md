# API Reference

---

## Luau API

### `Dott.encode`
```lua
Dott.encode(input: string): string
```
Encodes a plain string into Dott notation. Words appearing 2+ times are auto-pushed onto the stack. Returns the encoded string.

### `Dott.decode`
```lua
Dott.decode(encoded: string): string
```
Decodes Dott notation back to plain text. Errors on malformed input.

### `Dott.inspect`
```lua
Dott.inspect(encoded: string): { Types.DottToken }
```
Returns the raw lexer token stream without decoding. For debugging and tooling.

### `Dott.roundtrip`
```lua
Dott.roundtrip(input: string): boolean
```
Encodes then decodes and returns whether the result matches the original. For tests.

---

## Python API

### `dott.encode`
```python
dott.encode(input: str) -> str
```

### `dott.decode`
```python
dott.decode(encoded: str) -> str
```

### `dott.inspect`
```python
dott.inspect(encoded: str) -> list[dict]
```

### `dott.roundtrip`
```python
dott.roundtrip(input: str) -> bool
```

---

## Types (Luau)

### `DottToken`

```lua
export type DottToken =
    { kind: "push";      body: string }
  | { kind: "emit";      depth: number; slice: SliceExpr? }
  | { kind: "whitespace"; variant: "s" | "t" | "n" | "r" }
  | { kind: "globalref"; index: number }
```

### `SliceExpr`

```lua
export type SliceExpr =
    { kind: "charindex";      index: number }
  | { kind: "subtractend";    n: number }
  | { kind: "subtractstart";  n: number }
  | { kind: "range";          from: number?; fromEq: boolean; to: number?; toEq: boolean }
```

### `EncodeState`

```lua
export type EncodeState = {
    stack: { string };
    depthOf: { [string]: number };
    globalChars: { [string]: number };
    globalCount: number;
}
```

### `DecodeState`

```lua
export type DecodeState = {
    stack: { string };
    globalChars: { string };
    globalCount: number;
}
```

---

## Error Conditions

| Condition | Error |
|---|---|
| Emit depth exceeds stack size | depth N exceeds stack size |
| Char index out of bounds | index N out of bounds for token |
| Subtract exceeds token length | subtract N exceeds token length |
| Range bounds invalid | invalid range bounds |
| Global ref index not yet populated | global index N undefined |
| Malformed two-digit code | unexpected code at pos N |
| Unterminated push body | unterminated push at pos N |
