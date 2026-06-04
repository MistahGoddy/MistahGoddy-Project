# 📋 IPv6 & Hexadecimal — Quick Cheat Sheet

> Print this. Stick it on your wall. Screenshot it. Whatever works.

---

## Hexadecimal At a Glance

```
Base-16 system
Digits: 0 1 2 3 4 5 6 7 8 9 A B C D E F

4 binary bits  = 1 hex digit
16 binary bits = 4 hex digits = 1 hextet
```

---

## IPv6 Address Facts

```
Total bits:         128
Hextets:            8
Bits per hextet:    16
Hex digits per hextet: 4
Total hex digits:   32
Format:             X:X:X:X:X:X:X:X
Case sensitive?     NO
```

---

## Compression Rules

### Rule 1 — Drop Leading Zeroes
```
0001  →  1
0db8  →  db8
0123  →  123
0000  →  0
a088  →  a088  (no change — no leading zeroes)
```

### Rule 2 — Double Colon (::)
```
Replace ONE contiguous block of all-zero hextets with ::
Can only use :: ONCE per address
```

---

## Combined Example

```
Full:     2001:0db8:acad:a088:0000:0000:7000:0123
          └───────────────────────┘
                 apply ::

After ::  2001:0db8:acad:a088::7000:0123

After R1  2001:db8:acad:a088::7000:123

✅ Final: 2001:db8:acad:a088::7000:123
```

---

## Multiple Zero Blocks

```
Situation                  Action
─────────────────────────  ────────────────────────────────
One zero block             Apply :: to it
Two blocks (unequal)       :: on longest, Rule 1 on shorter
Two blocks (equal length)  :: on first, Rule 1 on second
```

---

## Well-Known Compressed Addresses

| Name | Compressed | Full |
|------|-----------|------|
| Loopback | `::1` | `0000:…:0001` |
| Unspecified | `::` | `0000:…:0000` |
| Link-Local prefix | `fe80::` | `fe80:0000:…` |

---

## Expanding :: Back to Full

```
1. Count existing hextets on both sides of ::
2. Missing hextets = 8 - count
3. Replace :: with that many :0000: groups
4. Pad all hextets to 4 digits with leading zeroes
```

---

## Binary → Hex Quick Reference

```
0000=0  0001=1  0010=2  0011=3
0100=4  0101=5  0110=6  0111=7
1000=8  1001=9  1010=A  1011=B
1100=C  1101=D  1110=E  1111=F
```

---

> **Full Notes:** Start from [docs/01-hexadecimal-system.md](../docs/01-hexadecimal-system.md)  
> **Practice:** [examples/practice-questions.md](../examples/practice-questions.md)
