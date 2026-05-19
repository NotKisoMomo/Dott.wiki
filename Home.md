# Dott Wiki

Dott is a stack-based dot-navigated serialization format. Tokens are pushed onto a persistent stack and retrieved by dot depth. Everything encodes as fixed two-digit numeric codes.

---

## Pages

### Foundations
- [Getting Started](Getting-Started)
- [Notation Guide](Notation-Guide)
- [Encoding Table](Encoding-Table)

### Core Mechanics
- [Stack Navigation](Stack-Navigation)
- [Slicing](Slicing)

### Reference
- [Internals](Internals)
- [Performance Guide](Performance-Guide)
- [API Reference](API-Reference)

---

## Core Idea

```
push tokens onto a stack with <>
navigate the stack with dots
slice results with - -- and i/x
everything is two digit codes
```

The stack never pops -- every pushed token stays addressable forever by dot depth. The deeper a token is the more dots to reach it -- a natural penalty for older entries that also makes the format self-documenting.
