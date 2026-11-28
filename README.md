# png-squeeze-01 — smallest lossless PNGs for screenshots

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG re-encoder for 1280×720 RGBA screenshots, written for make.fun's
"Squeeze screenshots into the smallest PNG, 27 November 2026" bounty ($100 USDC).

`main.ts` (Node 22, standard library only) reads each `/input/<id>/image.png`,
decodes the stored PNG, and writes the smallest lossless PNG it can to
`/output/<id>/image.png`, answering all 8 instances of a set in one run:

1. **Colour-form reduction** — palette (≤256 colours, transparent entries first)
   when possible, grey / grey+alpha when every pixel is grey, RGB/RGBA otherwise,
   plus a tRNS key when the only non-opaque pixels share one fully-transparent
   colour. Every pixel's RGBA decodes exactly, including a fully transparent
   pixel's colour.
2. **Filter screening** — every form is tried with the five fixed filters and
   with per-row minimum-sum, fewest-distinct-pairs and brute-force (each row's
   five filters compressed at level 4 after the 32 KiB before it) choices, and
   the smallest by zlib level 6 wins.
3. **Strong deflate** — the winning filtered stream is written with a
   zopfli-style optimal-parsing deflate (own LZ77 + shortest-path parsing with
   a cost model, dynamic Huffman, length-limited to 15 bits) and with zlib
   level 9; the smaller stream wins.

Deterministic: no clock, no environment reads, no work budget by time — the
same input always yields the same bytes. Well inside the 60-second wall for a
set of 8 (about 13 seconds locally on the practice set).

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` runs as `node main.ts` on Node 22 (erasable TypeScript only, no
dependencies to install).

---

<sub>Entered on [make.fun](https://make.fun/?ref=steady-harbor-67&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
