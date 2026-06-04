# 03 — IPv6 Compression Rules

## Why Compress?

Full IPv6 addresses are **32 hex characters** long — difficult to type, read, and remember. Two standardized rules exist to shorten them while keeping them unambiguous.

---

## Rule 1 — Omit Leading Zeroes

**Any leading zeroes within a hextet can be omitted.**

### How it works:

| Full Hextet | Compressed | Notes |
|-------------|------------|-------|
| `0001` | `1` | 3 leading zeroes dropped |
| `0123` | `123` | 1 leading zero dropped |
| `0db8` | `db8` | 1 leading zero dropped |
| `a088` | `a088` | No leading zeroes — unchanged |
| `0000` | `0` | Becomes a single `0` |
| `ffff` | `ffff` | No change |

### Example:

```
Full:       2001:0db8:acad:a088:0000:0000:7000:0123
Rule 1:     2001:db8:acad:a088:0:0:7000:123
```

> ⚠️ **Note:** You can only omit **leading** zeroes, not trailing zeroes.  
> `0100` → `100` ✅ (leading zero dropped)  
> `0100` → `1` ✗ (trailing zeroes cannot be dropped)

---

## Rule 2 — The Double Colon (`::`)

**Any single, contiguous string of one or more hextets consisting entirely of `0000` can be replaced with a double colon `::`.**

### How it works:

- Find a **contiguous block** of all-zero hextets
- Replace the entire block (including colons) with `::`

### Example:

```
Full:         2001:0db8:acad:a088:0000:0000:7000:0123
Step 1:       Replace :0000:0000: with ::
Result:       2001:0db8:acad:a088::7000:0123
```

---

## ⚠️ Critical Rule: `::` Can Only Be Used ONCE

The double colon can only appear **once** in any IPv6 address.

**Why?** If used twice, the address becomes ambiguous — you can't tell how many zero groups each `::` represents.

```
❌ INVALID:   2001::acad::7000:0123
              (which :: replaces how many groups?)

✅ VALID:     2001::acad:0:0:7000:0123
              (only one ::)
```

---

## Applying Both Rules Together

Rules 1 and 2 can be combined for maximum compression.

```
Full address:   2001:0db8:acad:a088:0000:0000:7000:0123

Step 1 (Rule 2 — double colon for :0000:0000:):
                2001:0db8:acad:a088::7000:0123

Step 2 (Rule 1 — omit leading zeroes):
                2001:db8:acad:a088::7000:123

Final result:   2001:db8:acad:a088::7000:123
```

---

## When There Are Multiple Zero Strings

If an address has **more than one contiguous block of all-zero hextets**, best practice is:

### Best Practice:
- Apply `::` to the **longest** zero string
- Apply Rule 1 (omit leading zeroes) to the **shorter** zero string

### Example:

```
Full:     2001:0db8:0000:0000:0000:1234:0000:5678
          (first zero block: 3 hextets | second zero block: 1 hextet)

Apply :: to longest (3 hextets):
          2001:db8::1234:0:5678

Result:   2001:db8::1234:0:5678
```

---

## When Both Zero Strings Are Equal Length

If both zero strings are the same length, the standard is:
- Apply `::` to the **first** occurrence
- Apply Rule 1 (omit leading zeroes) to the second

> Some sources say this comes down to personal preference — but applying `::` to the first is the most widely accepted practice per RFC 5952.

### Example:

```
Full:     2001:0db8:0000:0000:1238:0000:0000:5678
          (two equal zero blocks of 2 hextets each)

Option 1 (:: on first):
          2001:db8::1238:0:0:5678

Option 2 (:: on second):
          2001:db8:0:0:1238::5678

Preferred: 2001:db8::1238:0:0:5678
```

---

## Expanding a Compressed Address

To reverse a compressed address back to full form:

1. Replace `::` with enough `0000` groups to make the total 8 hextets
2. Add back leading zeroes to any hextet shorter than 4 digits

### Example:

```
Compressed:   2001:db8:acad:a088::7000:123

Count existing hextets: 2001, db8, acad, a088, 7000, 123 = 6 hextets
Missing = 8 - 6 = 2 hextets → :: = :0000:0000:

Expand:       2001:0db8:acad:a088:0000:0000:7000:0123
```

---

## Summary Table

| Rule | Action | Constraint |
|------|--------|------------|
| Rule 1 | Drop leading zeroes per hextet | Only leading zeroes — not trailing |
| Rule 2 | Replace contiguous all-zero hextets with `::` | Only once per address |
| Both + multiple zero blocks | `::` on longest block; Rule 1 on shorter | If equal, `::` on first |

---

> **Previous:** [02 — IPv6 Addressing ←](02-ipv6-addressing.md)  
> **Next:** [Compression Examples →](../examples/compression-examples.md)
