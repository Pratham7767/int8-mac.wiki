# int8-mac

A pipelined signed INT8 multiply-accumulate datapath built from a
radix-4 Booth encoder and a Wallace tree, with pipeline depth as a
parameter so the area/timing tradeoff can be **measured** rather than
asserted.

---

## 1. Overview

| | |
|---|---|
| Operation | `acc += a * b`, signed 8-bit operands, 32-bit accumulator |
| Multiplier | radix-4 Booth encoding + 2-layer Wallace tree + final CPA |
| Pipeline depth | `PIPE_STAGES` = 0, 1, 2 or 3 |
| Latency | `PIPE_STAGES + 1` cycles |
| Language | Verilog |
| Verification | cocotb, 6 test groups, **all 65536 products checked exhaustively at every depth** |
| Lint | clean under `verilator --lint-only -Wall` |

---

## 2. Why Booth, and why Wallace

A naive 8×8 multiplier does two expensive things:

1. it generates **8 partial products**, one per bit of the multiplier;
2. it adds them with a chain of carry-propagate adders, each of which
   has a carry rippling the width of the word.

This design attacks both.

### 2.1 Radix-4 Booth encoding — fewer rows

Booth recoding looks at overlapping 3-bit windows of the multiplier
`b`: `{b[2i+1], b[2i], b[2i-1]}`, with `b[-1] = 0`. Each window selects
one of `{0, +a, -a, +2a, -2a}`, shifted left by `2i`.

| Window | Selected multiple |
|---|---|
| 000, 111 | 0 |
| 001, 010 | +a |
| 011 | +2a |
| 100 | −2a |
| 101, 110 | −a |

For 8-bit signed operands that gives **4 partial products instead of 8**.
`±2a` is just a shift, and `−a` is a two's complement — no multiplier
hardware is needed to form any of the multiples.

### 2.2 Wallace tree — cheaper reduction

A carry-save adder (3:2 compressor) is a row of independent full adders
with **no carry propagation along the word**:

```verilog
assign sum   = x ^ y ^ z;
assign carry = ((x & y) | (y & z) | (x & z)) << 1;
```

Its delay is one full adder regardless of width. Reducing 4 rows to 2
takes two CSA layers:

```
pp0 pp1 pp2 pp3
  \  |  /   |
   CSA      |      layer 1: 4 rows → 3 rows
  /   \     |
s0    c0   pp3
  \    |   /
     CSA         layer 2: 3 rows → 2 rows
    /    \
  sum    carry
```

Tree depth grows **logarithmically** with the number of rows, not
linearly.

### 2.3 One real addition at the end

Exactly one carry-propagate addition remains: `sum + carry`. That is the
slowest single step in the datapath, which is why it gets its own
optional pipeline register.

---

## 3. The pipeline-depth experiment

`PIPE_STAGES` chooses where registers sit in the same datapath:

| Value | Registers after | Latency |
|---|---|---|
| 0 | (none; accumulator only) | 1 cycle |
| 1 | Booth partial products | 2 cycles |
| 2 | Booth, Wallace tree | 3 cycles |
| 3 | Booth, Wallace tree, final adder | 4 cycles |

Measured with Yosys after technology-independent mapping and flattening
(`syn/compare.sh`):

| PIPE_STAGES | latency | cells | registers | logic levels |
|---|---|---|---|---|
| 0 | 1 | 945 | 49 | 43 |
| 1 | 2 | 991 | 95 | 33 |
| 2 | 3 | 1021 | 125 | 28 |
| 3 | 4 | 1039 | 143 | 19 |

**Reading the table:** going from depth 0 to depth 3 costs about **10%
more cells and 3 extra cycles of latency**, and shortens the longest
combinational path by roughly **2.3x**. In a throughput-oriented design
(an accelerator, where operands arrive every cycle) that is a good trade:
latency is paid once, but clock frequency is paid back on every
operation. In a latency-sensitive design it may not be.

### What "logic levels" means, and its limits

`ltp` reports the longest topological path through combinational logic,
in gates. It is a **proxy** for the critical path, not a timing number.
Real timing requires static timing analysis against a liberty file,
where gate delays, fanout and wire load all matter. Logic levels is
tool- and library-independent, which makes it useful for *comparing*
four versions of the same design — which is exactly what is being done
here.

Be upfront about this distinction if asked; claiming "2.3x faster clock"
would be overstating it.

---

## 4. Module map

| File | Role |
|---|---|
| `rtl/booth_pp_gen.v` | radix-4 Booth encoder, produces 4 shifted partial products |
| `rtl/csa.v` | parameterized 3:2 compressor |
| `rtl/wallace_tree.v` | two CSA layers, 4 rows → sum/carry pair |
| `rtl/mac_int8.v` | pipeline registers, final adder, accumulator, valid plumbing |
| `syn/compare.sh` | the Yosys sweep that produces the table above |

`in_valid` and `acc_clear` flow down the pipeline beside the data, so
the accumulator only updates on cycles where a real product arrives and
idle cycles are harmless.

---

## 5. Verification

| Test | What it proves |
|---|---|
| `test_exhaustive_products` | **all 65536** signed 8×8 products are correct |
| `test_random_mac_stream` | 500 accumulated MACs match a Python reference |
| `test_corner_operands` | −128, −127, −1, 0, 1, 127 in every combination |
| `test_valid_gaps` | random idle cycles do not disturb the accumulator |
| `test_accumulator_clear` | `acc_clear` replaces rather than adds |
| `test_latency_matches_pipeline_depth` | latency is exactly `PIPE_STAGES + 1` |

Run the whole suite at **every** depth:

```bash
cd tb && make all-depths
```

### Why exhaustive testing matters here

The operand space is only 2^16 = 65536 pairs, which simulates in a few
seconds. When exhaustive testing is affordable, random testing is
strictly worse: a Booth encoding mistake often shows up for only a
handful of operand patterns, and random stimulus can miss it for a long
time.

**`−128` deserves its own test.** Negating it overflows 8 bits
(`−(−128)` is not representable in 8 bits), and Booth encoding needs
`−a` and `−2a`. This is the classic place a careless implementation
breaks, and `−128 × −128 = 16384` is the specific case that caught a
real bug here.

---

## 6. Bugs found while building this

1. **Stale operands through a function call.** The Booth select function
   read module-level wires instead of taking the multiplicand as an
   argument. A function that reads outer signals does **not** reliably
   contribute to the sensitivity list of an `always @(*)` block, so the
   block computed partial products from whatever operands happened to be
   there previously. Symptom: `−128 × −128` returned 16256 instead of
   16384 — off by exactly one operand step. Fix: pass `a` in as an
   argument so the function is self-contained.

2. **Icarus silently ignored a parameter override.** The Makefile passed
   `-Pmac_int8.PIPE_STAGES=3`, and Icarus elaborated the parameter as
   **0**. Every "depth 3" run was really depth 0, so three of the four
   configurations were never actually tested. Caught by noticing that
   observed latency did not match the requested depth. Fix: override
   with `-DPIPE_STAGES=<n>` and a `` `ifndef `` default in the RTL.

3. **An output that was not aligned with its valid signal.** At depths
   below 3, `product` came straight off the datapath, so by the time
   `out_valid` rose it already reflected the *next* operand pair. Fix:
   register `product` alongside the accumulator so it is meaningful at
   every depth.

Bug 2 is the one worth retelling: a tool quietly doing nothing is far
more dangerous than a tool throwing an error, and the only reason it was
caught was a test that checked a property (latency) rather than just
data.

---

## 7. Known limitations

- The CSA tree is hard-wired for exactly 4 partial products, so it does
  not generalise to wider operands without editing.
- Booth negation returns the two's complement directly from the select
  function. A production design usually pushes the `+1` correction terms
  into the tree as an extra row to avoid paying for incrementers.
- No saturation on the accumulator. 32 bits is enough for 65536 INT8
  MACs before overflow, but a real accelerator wants saturating or
  configurable-width accumulation.
- No `valid`/`ready` backpressure; the consumer must keep up.

---

## 8. Possible next steps

- Generalise the reduction to an N-row Wallace or Dadda tree generator.
- Add a liberty file and run real STA to convert logic levels into ns.
- Replace the plain `*` operator in the companion `systolic-array`
  project's PE with this datapath, so the array's PE timing becomes
  controllable rather than tool-dependent.
- Add saturating accumulation and a configurable accumulator width.
