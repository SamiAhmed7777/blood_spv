# blood-spv

Simplified Payment Verification in pure Blood: 80-byte header parsing, proof-of-work target math,
header-chain linking, and merkle inclusion proofs.

SPV is the one part of a wallet that needs no private keys and no signature verification, so it can
be pure Blood — no `needs`, no `ffi`. It depends only on `std.crypto.sha256` and the first-party
`uint` package for 256-bit targets. This is the verification layer a light client, a wallet, or a
multi-coin daemon builds on.

## Install

```sh
blood pkg add github:SamiAhmed7777/blood_spv@v0.1.0
```

## API

```blood
blood_spv.parse_header(bytes: [u8]) -> Header fails { Error }   // exactly 80 bytes
blood_spv.serialize(h: Header) -> Vec<u8>                       // back to 80 wire bytes
blood_spv.header_hash(h: Header) -> [u8; 32]                    // SHA-256d, internal byte order
blood_spv.hash_hex(h: Header) -> str                            // reversed, as explorers print it
blood_spv.target_from_bits(bits: u32) -> uint.U256 fails { Error }
blood_spv.check_pow(h: Header) -> bool                          // hash <= target from its own bits
blood_spv.links(prev: Header, next: Header) -> bool             // next.prev_block == hash(prev)
blood_spv.verify_merkle(root: [u8; 32], txid: [u8; 32], siblings: [[u8; 32]], index: u64) -> bool

pub const HEADER_LEN: u64   // 80
pub const HASH_LEN: u64     // 32
pub enum Error { BadLength { len: u64 }, BadBits { bits: u32 } }
pub struct Header { version, prev_block, merkle_root, timestamp, bits, nonce }
```

Byte order matters and is documented on each function: `header_hash` and `verify_merkle` work in
internal (little-endian) order; `hash_hex` reverses for display. Transaction ids from an explorer
are display order and must be reversed before they are passed to `verify_merkle`.

## Tests

```sh
blood test    # 7 passed, 0 failed
blood check   # ok
blood lint    # 0 findings
```

Real Bitcoin mainnet data, not synthetic:

- Genesis header parses and hashes to `000000000019d6689c085ae165831e934ff763ae46a2a6c172b3f1b60a8ce26f`,
  with `version 1`, `time 1231006505`, `bits 0x1d00ffff`, `nonce 2083236893`, and passes `check_pow`.
- Block 1 hashes to `00000000839a8e6886ab5951d76f411475428afc90947ee320161bbf18eb6048` and `links`
  to genesis (and not the other way round).
- Block 170 (`00000000d1145790a8694403d4063f323d499e655c83426834d4ce2f8dd4a2ee`): its merkle root is
  the hash of its two transactions, so leaf 1 verifies against the header root.
- Block 100000 (`000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506`): transaction 2
  verifies with its real two-level merkle branch — and fails at index 0 or 3, which shows the
  proof is bound to its position.
- Tampering: flipping one byte of the top sibling breaks the proof; a different transaction at the
  same position breaks it.
- Malformed input: a 3-byte header fails `.BadLength`; a compact target with the sign bit set or a
  zero mantissa fails `.BadBits`.
- `0x1d00ffff` expands to the difficulty-1 target `00000000ffff0000...`.

## Limits

- Pre-alpha, unaudited, not for production.
- `check_pow` checks the hash against the header's own `bits` field. It does not yet enforce the
  retarget rule, the 2016-block difficulty window, median-time-past, or the chainwork comparison
  that decides which chain wins. Those are the next layer, not this one.
- `verify_merkle` assumes the sibling list already carries Bitcoin's duplicate rule (a lone last
  node paired with itself). It does not build proofs from a transaction list.
- No P2P wire protocol, no block download, no bloom or compact filters yet.

## Related

- [blood-base58](https://github.com/SamiAhmed7777/blood_base58) — address encoding
- [blood-ripemd160](https://github.com/SamiAhmed7777/blood_ripemd160) — `hash160` for address payloads

MIT licensed.
