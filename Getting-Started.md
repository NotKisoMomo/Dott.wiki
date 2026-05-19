# Getting Started

## Luau Installation

Copy the `Dott` folder into your Roblox project:

```
Dott/
  Dott.lua
  Encoder.lua
  Decoder.lua
  Lexer.lua
  Util.lua
  Types.lua
```

```lua
local Dott = require(path.to.Dott)
```

## Python Installation

Drop `dott.py` anywhere in your project:

```python
import dott
```

---

## First Encode

```lua
local encoded = Dott.encode("hello world")
print(encoded)
-- <0805121215><231518120423>&>.&>..
```

Repeated words get pushed once and referenced on every subsequent occurrence:

```lua
local encoded = Dott.encode("hello hello world")
print(encoded)
-- <0805121215><231518120423>&>.&>.&>..
```

`hello` is pushed once, emitted twice via `>.` -- `world` sits one deeper at `>..`.

---

## First Decode

```lua
local decoded = Dott.decode("<0805121215><231518120423>&>.&>.&>..")
print(decoded)
-- "hello hello world"
```

---

## Roundtrip Test

```lua
local ok = Dott.roundtrip("hello hello world")
print(ok) -- true
```

---

## Inspecting the Stream

```lua
local stream = Dott.inspect("<0805121215>&>.")
for _, tok in stream do
    print(tok.kind, tok)
end
```

---

## Network Pattern

```lua
-- Server
remoteEvent:FireClient(player, Dott.encode(payload))

-- Client
remoteEvent.OnClientEvent:Connect(function(data)
    local payload = Dott.decode(data)
end)
```

---

## Python Usage

```python
import dott

encoded = dott.encode("hello hello world")
decoded = dott.decode(encoded)
ok      = dott.roundtrip("hello hello world")

stream  = dott.inspect(encoded)
for tok in stream:
    print(tok)
```
