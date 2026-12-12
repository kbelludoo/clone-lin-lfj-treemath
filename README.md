# clone-lin-lfj-treemath

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `TreeMath`
(uint64-scale leftover of a 3-level 4-child packed tree of bin ids `0..62`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_treemath/`, `make lfj-treemath-proof`).

## What this is

Original LIN (`src/lin_lfj_treemath.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Packed tree and id are function arguments.

## What this is not

- Not mainnet bytes32 / uint256 / uint24 `TreeUint24` parity
- Yul `BitMath.mostSignificantBit`/`leastSignificantBit`, `closestBitRight`/`Left`, mapping `level1`/`level2` are **not executed**
- Encoded leftover, SampleMath leftover, PackedUint128Math leftover and Uniswap v4 TickBitmap are cloned separately
- id 63, `uint24` max, negatives and WAD-scale ids fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `add(0, 5) = 32`; `contains(32, 5) = 1`; `contains(32, 4) = 0`
- `findFirstRight(32, 6) = 5` (strict: from 5 is none=`63`)
- `findFirstLeft(32, 4) = 5` (strict: from 5 is none=`0`)
- parent walk: bins 5 and 20 pack as `1048608`; `findFirstRight(1048608, 20) = 5`
- same-nibble 4|6 packs as `80`
- reconstruction: `remove(add(t, id), id) == t` when freshly added
- parent identity: adding id 5 sets reconstructed level-1 bit 1; removing the last child of that nibble clears it
- `add(0, 62) = 2^62`; id 63 / uint24 / WAD fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/math/TreeMath.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `08569ee8b16a9ec20f999243ed63d96b23189539` SHA-256 `b3536d3fb2b3c3f7ac7ff5f6855a921705631f70ab84dbd03362b8c479db5bd2`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
