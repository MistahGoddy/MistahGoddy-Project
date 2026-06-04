# 01 — Hexadecimal Number System

## What is Hexadecimal?

**Hexadecimal** is a **base-16 number system** used widely in computing and networking.

- The base system uses **16 symbols**:
  - Digits: `0 1 2 3 4 5 6 7 8 9`
  - Letters: `A B C D E F`
- Full digit set: `0 1 2 3 4 5 6 7 8 9 A B C D E F`

---

## Why Hexadecimal in Networking?

Binary (base-2) is how computers actually work — but long binary strings are hard to read. Hexadecimal solves this:

- **4 binary bits = 1 hex digit**
- **8 binary bits (1 byte) = 2 hex digits**
- **16 binary bits = 4 hex digits (1 hextet)**

This makes large addresses like IPv6 far more compact and human-readable.

---

## Binary → Hexadecimal Conversion Table

| Binary | Hex | Binary | Hex |
|--------|-----|--------|-----|
| `0000` | `0` | `1000` | `8` |
| `0001` | `1` | `1001` | `9` |
| `0010` | `2` | `1010` | `A` |
| `0011` | `3` | `1011` | `B` |
| `0100` | `4` | `1100` | `C` |
| `0101` | `5` | `1101` | `D` |
| `0110` | `6` | `1110` | `E` |
| `0111` | `7` | `1111` | `F` |

---

## Hexadecimal in IPv6 Addresses

IPv6 uses **hexadecimal exclusively** to represent addresses. Each address is made up of **8 groups of 4 hex digits** (called hextets), separated by colons.

Example:
```
2001:0db8:acad:a088:0000:0000:7000:0123
```

Each group (`2001`, `0db8`, etc.) = **4 hex digits** = **16 bits** = 1 hextet.

---

## Case Sensitivity

Hexadecimal values in IPv6 are **NOT case-sensitive**:

```
FFFF == ffff == FfFf   ✅ All valid and equal
```

Both uppercase and lowercase are accepted in practice.

---

## The Hextet Format

An IPv6 address follows the format:

```
X:X:X:X:X:X:X:X
```

Where each `X` is a **hextet** (16-bit / 4 hex digit segment).

```
Full address:
0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000 : 0000
                                                        = 128 bits total
                                                        = 32 hex digits
                                                        = 8 hextets
```

---

## Key Facts Summary

| Property | Value |
|----------|-------|
| Base | 16 |
| Digits used | `0–9`, `A–F` |
| Bits per hex digit | 4 |
| Bits per hextet | 16 |
| Hextets per IPv6 address | 8 |
| Total bits in IPv6 | 128 |
| Total hex digits in IPv6 | 32 |
| Case sensitive? | No |

---

> **Next:** [02 — IPv6 Addressing →](02-ipv6-addressing.md)
