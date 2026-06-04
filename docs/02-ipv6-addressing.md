# 02 — IPv6 Addressing

## What is IPv6?

**IPv6 (Internet Protocol version 6)** is the most recent version of the Internet Protocol, designed to replace IPv4 and solve the address exhaustion problem.

- IPv4 = 32-bit addresses → ~4.3 billion addresses
- IPv6 = **128-bit addresses** → 340 undecillion addresses (3.4 × 10³⁸)

---

## IPv6 Address Structure

An IPv6 address is **128 bits** long, written as **8 groups of 16 bits**, each group represented as **4 hexadecimal digits**, separated by colons (`:`).

```
Format:   X:X:X:X:X:X:X:X

Example:  2001:0db8:acad:a088:0000:0000:7000:0123
```

### Breakdown:

```
  2001 : 0db8 : acad : a088 : 0000 : 0000 : 7000 : 0123
  ──── : ──── : ──── : ──── : ──── : ──── : ──── : ────
  16b    16b    16b    16b    16b    16b    16b    16b
                      = 128 bits total
```

Each 16-bit group is called a **hextet** (also sometimes called a "group" or "field").

---

## How IPv6 is Represented in Networks

The 16 bits (per hextet) are represented as **hexadecimal** in networking, making the address:
- More compact than binary
- Easier to read and memorize
- Standardized across all networking equipment

### Binary vs Hex Representation

```
Binary hextet:    0010000000000001
Hex hextet:       2001
```

---

## IPv6 Address Length Facts

| Property | Value |
|----------|-------|
| Total bits | 128 |
| Number of hextets | 8 |
| Bits per hextet | 16 |
| Hex digits per hextet | 4 |
| Total hex digits | 32 |
| Written form | `X:X:X:X:X:X:X:X` |

---

## Full Range of a Hextet

A single hextet ranges from:

```
Minimum:  0000  (binary: 0000 0000 0000 0000)
Maximum:  FFFF  (binary: 1111 1111 1111 1111)
```

A full "all-zero" IPv6 address:
```
0000:0000:0000:0000:0000:0000:0000:0000
```

A full "all-ones" IPv6 address:
```
FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF
```

---

## IPv6 Address Types (Brief Overview)

| Type | Description | Example Prefix |
|------|-------------|----------------|
| Global Unicast | Public routable addresses | `2000::/3` |
| Link-Local | Auto-configured, local only | `FE80::/10` |
| Loopback | Like `127.0.0.1` in IPv4 | `::1` |
| Unspecified | Placeholder / not assigned | `::` |
| Multicast | One-to-many delivery | `FF00::/8` |

---

## IPv6 vs IPv4 — Quick Comparison

| Feature | IPv4 | IPv6 |
|---------|------|------|
| Address length | 32 bits | 128 bits |
| Address format | Decimal, dotted | Hex, colon-separated |
| Example | `192.168.1.1` | `2001:db8::1` |
| Total addresses | ~4.3 billion | ~340 undecillion |
| Header size | 20–60 bytes | Fixed 40 bytes |
| NAT required? | Often yes | Not needed |

---

## Important Note on Hexadecimal Values

Hexadecimal values in IPv6 addresses are **NOT case-sensitive**:

```
2001:0DB8:ACAD:A088:0000:0000:7000:0123
      ↕
2001:0db8:acad:a088:0000:0000:7000:0123

Both are identical ✅
```

---

> **Previous:** [01 — Hexadecimal System ←](01-hexadecimal-system.md)  
> **Next:** [03 — IPv6 Compression Rules →](03-ipv6-compression-rules.md)
