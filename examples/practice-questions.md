# Practice Questions — IPv6 Compression

Test yourself! Try each question before looking at the answer.

---

## Section A — Compress These Addresses

### Q1
```
Full: 2001:0db8:0000:0000:0000:0000:0000:0001
```
<details>
<summary>💡 Show Answer</summary>

```
Step 1 (Rule 2): 2001:0db8::0001
Step 2 (Rule 1): 2001:db8::1

✅ Answer: 2001:db8::1
```
</details>

---

### Q2
```
Full: fe80:0000:0000:0000:0000:0000:0000:0001
```
<details>
<summary>💡 Show Answer</summary>

```
Step 1 (Rule 2): fe80::0001
Step 2 (Rule 1): fe80::1

✅ Answer: fe80::1
```
</details>

---

### Q3
```
Full: 2001:0db8:0000:0000:1234:0000:0000:5678
```
<details>
<summary>💡 Show Answer</summary>

```
Zero blocks:
  - Block A: :0000:0000: (positions 3–4) — 2 hextets
  - Block B: :0000:0000: (positions 6–7) — 2 hextets

Equal length → :: on FIRST block (A):
  2001:0db8::1234:0000:0000:5678

Rule 1 on Block B:
  2001:db8::1234:0:0:5678

✅ Answer: 2001:db8::1234:0:0:5678
```
</details>

---

### Q4
```
Full: 0000:0000:0000:0000:0000:0000:0000:0001
```
<details>
<summary>💡 Show Answer</summary>

```
Step 1 (Rule 2): ::0001
Step 2 (Rule 1): ::1

✅ Answer: ::1   (IPv6 Loopback)
```
</details>

---

### Q5
```
Full: 2001:0db8:acad:a088:0000:0000:7000:0123
```
<details>
<summary>💡 Show Answer</summary>

```
Step 1 (Rule 2): 2001:0db8:acad:a088::7000:0123
Step 2 (Rule 1): 2001:db8:acad:a088::7000:123

✅ Answer: 2001:db8:acad:a088::7000:123
```
</details>

---

## Section B — Expand These Addresses

### Q6
```
Compressed: 2001:db8::1
```
<details>
<summary>💡 Show Answer</summary>

```
Hextets present: 2001, db8, 1 = 3 hextets
Missing = 8 - 3 = 5 → :: = 5 × :0000:

Expand + pad:
2001:0db8:0000:0000:0000:0000:0000:0001

✅ Answer: 2001:0db8:0000:0000:0000:0000:0000:0001
```
</details>

---

### Q7
```
Compressed: ::ffff:192.0.2.1
```
<details>
<summary>💡 Show Answer</summary>

```
This is an IPv4-mapped IPv6 address.
The last 32 bits represent an IPv4 address.

Full form:
0000:0000:0000:0000:0000:ffff:c000:0201

✅ Answer: 0000:0000:0000:0000:0000:ffff:c000:0201
```
</details>

---

### Q8
```
Compressed: fe80::a1b2:c3d4:e5f6:0001
```
<details>
<summary>💡 Show Answer</summary>

```
Hextets present: fe80, a1b2, c3d4, e5f6, 0001 = 5
Missing = 8 - 5 = 3 → :: = 3 × :0000:

Expand + pad:
fe80:0000:0000:0000:a1b2:c3d4:e5f6:0001

✅ Answer: fe80:0000:0000:0000:a1b2:c3d4:e5f6:0001
```
</details>

---

## Section C — True or False

| # | Statement | Answer |
|---|-----------|--------|
| 1 | `::` can be used twice in one IPv6 address | ❌ False — only once |
| 2 | IPv6 hex values are case-sensitive | ❌ False — NOT case-sensitive |
| 3 | `0db8` and `db8` represent the same hextet value | ✅ True |
| 4 | IPv6 addresses are 128 bits long | ✅ True |
| 5 | `0100` compressed with Rule 1 becomes `1` | ❌ False — becomes `100` (only leading zeroes drop) |
| 6 | If two zero blocks are equal, apply `::` to the first | ✅ True (per RFC 5952 best practice) |
| 7 | A hextet can have a maximum value of `FFFF` | ✅ True |

---

## Section D — Quick Fire

**Q: How many bits is one hextet?**  
> 16 bits

**Q: How many hextets in a full IPv6 address?**  
> 8

**Q: What is the IPv6 loopback address in compressed form?**  
> `::1`

**Q: What is the IPv6 unspecified address?**  
> `::`

**Q: Can hexadecimal letters be lowercase in an IPv6 address?**  
> Yes — hex in IPv6 is NOT case-sensitive

---

> **Back to Examples:** [← Compression Examples](compression-examples.md)  
> **Cheat Sheet:** [← Notes Summary](../assets/notes-summary.md)
