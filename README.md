# D Latch (gated / transparent)

A **D latch** stores **one bit** and fixes the SR latch's biggest flaw: it has just **one data
input D** (so there's no "forbidden" state) plus an **enable E**.

- When **E = 1** the latch is **transparent**: `Q` simply follows `D`.
- When **E = 0** the latch **holds**: `Q` keeps whatever it last had, ignoring `D`.

So it "captures and remembers" a bit. It is the building block of the flip-flop and of registers.

### Symbol

<img src="images/symbol.png" width="320">

### Truth table

| `E` | `D` | `Q` (next) | meaning |
|:---:|:---:|:----------:|:--------|
| 0 | × | `Q` (unchanged) | **hold** |
| 1 | 0 | 0 | follow D |
| 1 | 1 | 1 | follow D |

(× = don't care.)

---

## How it is built

> The standard **4-NAND gated D latch**.

<img src="images/circuit.png" width="800">

```
N1 = NAND(D, E)
N2 = NAND(N1, E)
N3 = NAND(N1, N4) = Q          ┐ N3 and N4 cross-coupled
N4 = NAND(N2, N3) = Q-bar      ┘ = a NAND SR latch (the memory)
```

- **N3 + N4** are a cross-coupled NAND **SR latch** — the part that actually remembers.
- **N1 + N2** are the **steering** gates. When `E = 1` they convert `D` into a clean set/reset
  for the latch (so it can't ever get the "both inputs active" forbidden state). When `E = 0`
  they output `1,1`, which tells the latch to **hold**.

Why no forbidden state: because the set and reset signals come from the *same* `D` (one is `D`,
the other is `D̄`), they are always opposite — so unlike the bare SR latch, you can never
accidentally drive both at once.

---

## Building it on a breadboard

This has **no parts of its own** — it's **four finished NAND-gate boards** wired as above:

<img src="images/wiring.png" width="900">

| Board | Inputs | Output |
|:------|:-------|:-------|
| **N1** | `D`, `E` | feeds N2 and N3 |
| **N2** | N1's output, `E` | feeds N4 |
| **N3** | N1's output, N4's output | **Q** |
| **N4** | N2's output, N3's output | **Q̄** |

All four boards share the **same +5 V and GND**. Use an SPDT switch for `D` and one for `E`.

Quick test:
- Set `E = 1`, toggle `D` → `Q` follows it (output LED matches `D`).
- Set `E = 0`, then toggle `D` → `Q` **doesn't change** — it's holding the last value. That's
  the bit being stored.

---

## Components

A D latch is four NAND gates, each already built from transistors in this project:

| Block | Folder | Transistors |
|:------|:-------|:-----------:|
| NAND ×4 | [`nand-gate`](https://github.com/mrmhmdalmalki/nand-gate) | 4 × (2 × 2N3904 + 2 × 2N3906) |

**Total: 8 × 2N3904 + 8 × 2N3906**, plus each board's resistors and LEDs.

---

## Standards and references

- *Gated D latch*, Wikipedia ([wikipedia.org](https://en.wikipedia.org/wiki/Flip-flop_(electronics)#Gated_D_latch)).
- M. M. Mano, *Digital Design*, Pearson (latches and flip-flops).
- T. L. Floyd, *Digital Fundamentals*, Pearson.
- Gate symbols: IEEE Std 91-1984 ([standards.ieee.org](https://standards.ieee.org/ieee/91_91a/241/)).

---

## Regenerating the diagrams

```bash
pdflatex circuit.tex
pdflatex symbol.tex
pdflatex wiring.tex
pdftoppm -png -r 400 circuit.pdf images/circuit
pdftoppm -png -r 400 symbol.pdf  images/symbol
pdftoppm -png -r 400 wiring.pdf  images/wiring
```
