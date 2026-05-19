# Performance Guide

---

## When Dott Wins

### Repeated words

Every word pushed once and referenced multiple times pays off quickly. A reference costs only the dot notation -- typically 2-5 characters regardless of the original word length.

```
"PlayerAdded PlayerAdded PlayerAdded"
-- "PlayerAdded" = 11 chars, encodes as 22 chars in body
-- first occurrence: push cost (24 chars)
-- second+: >.. or >... (2-4 chars each)
-- break even at 2 occurrences for long words
```

### Structured repetitive data

Roblox payloads with repeated instance names, event names, or player data benefit heavily. Names like `HumanoidRootPart`, `ServerScriptService`, `PlayerAdded` appear constantly and push once stays cheap to reference forever.

### Deep stacks with smart push order

Push most-frequently-referenced tokens last so they stay shallow. A token at depth 1 costs 2 chars to reference (`>.`), depth 5 costs 6 chars (`>.....`). Push order is a compression lever.

---

## When Dott Loses

### Unique text

Every word pushed once and never referenced again pays full push cost with no return. Natural language prose with no repetition encodes at a net loss.

### Short single messages

For a single short string sent once, raw transmission wins. Dott pays off on streams of messages or long payloads with internal repetition.

### Deep stack references

A token pushed early and referenced late costs many dots. If a token drifts to depth 10+, its reference cost (`>..........`) may exceed re-pushing it.

---

## Stack Depth Management

The encoder should be aware of reference cost vs re-push cost:

```
reference cost  = dot_count + slice_overhead
re-push cost    = 2 + body_length + 2   (<  >)
```

When reference cost exceeds re-push cost, re-push is cheaper. The encoder can optionally re-push a token to reset its depth to 1.

---

## Ratio Reference

| Input type | Typical ratio |
|---|---|
| High-repetition word lists | 0.5 -- 0.8x |
| Roblox instance/event names | 0.6 -- 0.85x |
| Mixed content, moderate repetition | 0.9 -- 1.1x |
| Fully unique natural language | 1.3 -- 1.8x |
| Short single strings | 2.0x+ |

Ratio is `encoded_length / input_length`. Below 1.0 means Dott is smaller.

---

## Measuring

```lua
local input   = yourPayload
local encoded = Dott.encode(input)

print(string.format(
    "input: %d  encoded: %d  ratio: %.2fx",
    #input, #encoded, #encoded / #input
))
```

```python
input_str = your_payload
encoded   = dott.encode(input_str)
ratio     = len(encoded) / len(input_str)
print(f"input: {len(input_str)}  encoded: {len(encoded)}  ratio: {ratio:.2f}x")
```
