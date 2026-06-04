# Compression Examples — Worked Step by Step

All examples below apply the two IPv6 compression rules:
- **Rule 1:** Omit leading zeroes in any hextet
- **Rule 2:** Replace one contiguous all-zero hextet block with `::`

---

## Example 1 — Basic Compression

```
Full:     2001:0db8:acad:a088:0000:0000:7000:0123

Step 1 — Apply Rule 2 (double colon on :0000:0000:):
          2001:0db8:acad:a088::7000:0123

Step 2 — Apply Rule 1 (drop leading zeroes):
          2001:db8:acad:a088::7000:123

✅ Result: 2001:db8:acad:a088::7000:123
```

---

## Example 2 — Long Zero Block

```
Full:     2001:0db8:0000:0000:0000:1234:0000:5678

Zero blocks:
  - Block A: :0000:0000:0000: (3 hextets) ← longest
  - Block B: :0000:          (1 hextet)

Apply :: to Block A (longest):
          2001:db8::1234:0000:5678

Apply Rule 1 to Block B remainder:
          2001:db8::1234:0:5678

✅ Result: 2001:db8::1234:0:5678
```

---

## Example 3 — Equal Length Zero Blocks

```
Full:     2001:0db8:0000:0000:1238:0000:0000:5678

Zero blocks:
  - Block A: :0000:0000: (2 hextets) at positions 3–4
  - Block B: :0000:0000: (2 hextets) at positions 6–7

Both equal length → Apply :: to FIRST block (Block A):
          2001:db8::1238:0000:0000:5678

Apply Rule 1:
          2001:db8::1238:0:0:5678

✅ Result: 2001:db8::1238:0:0:5678
```

---

## Example 4 — Loopback Address

```
Full:     0000:0000:0000:0000:0000:0000:0000:0001

All hextets are zero except the last:
Apply :: to the entire zero block:
          ::0001

Apply Rule 1:
          ::1

✅ Result: ::1   (This is the IPv6 loopback address)
```

---

## Example 5 — Unspecified Address

```
Full:     0000:0000:0000:0000:0000:0000:0000:0000

All hextets are zero:
Apply :: to entire address:

✅ Result: ::    (This is the IPv6 unspecified address)
```

---

## Example 6 — No Compression Possible

```
Full:     2001:0db8:acad:a088:1234:5678:abcd:ef01

No zero hextets → Rule 2 does not apply
Apply Rule 1 only (drop leading zeroes where present):
  - 0db8 → db8
  - Others have no leading zeroes

✅ Result: 2001:db8:acad:a088:1234:5678:abcd:ef01
```

---

## Example 7 — Expanding a Compressed Address

```
Compressed:  fe80::1

Count hextets: fe80, 1 = 2 hextets
Missing hextets = 8 - 2 = 6

:: = :0000:0000:0000:0000:0000:0000:

Expand and pad:
fe80:0000:0000:0000:0000:0000:0000:0001

✅ Full form: fe80:0000:0000:0000:0000:0000:0000:0001
```

---

## Quick Reference

| Compressed | Full |
|------------|------|
| `::1` | `0000:0000:0000:0000:0000:0000:0000:0001` |
| `::` | `0000:0000:0000:0000:0000:0000:0000:0000` |
| `fe80::1` | `fe80:0000:0000:0000:0000:0000:0000:0001` |
| `2001:db8::1` | `2001:0db8:0000:0000:0000:0000:0000:0001` |
| `2001:db8:acad:a088::7000:123` | `2001:0db8:acad:a088:0000:0000:7000:0123` |

---

> **Next:** [Practice Questions →](practice-questions.md)
