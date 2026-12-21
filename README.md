# rattle-crypto

SHA-256, HMAC-SHA256, base64url and constant-time compare, in
[Rattle](https://github.com/anthropics/rattle).

These are the primitives an approval board needs and that Rattle's standard
library does not provide: `hmac` appears nowhere upstream, and SHA-256 exists
only as proven compiler intrinsics, not as a callable API. The Council binds
every approval code and signed dashboard link with HMAC-SHA256.

> **Status: experimental, NOT audited.** Written and checked against published
> test vectors, but it has had no cryptographic review. Don't protect anything
> that matters with it without one.

## API

```rattle
pub fn sha256(data: &[u8]) -> [u8; 32]
pub fn hmac_sha256(key: &[u8], message: &[u8]) -> [u8; 32]   // RFC 2104
pub fn base64url(data: &[u8]) -> Vec<u8>                      // unpadded
pub fn constant_time_eq(a: &[u8], b: &[u8]) -> bool
```

## Correctness

Verified against the published vectors, not just "it compiles":

| Vector | Source | Result |
|---|---|---|
| `sha256("")` → `e3b0c442…b855` | FIPS 180-4 | ✅ |
| `sha256("abc")` → `ba7816bf…15ad` | FIPS 180-4 | ✅ |
| `sha256(448-bit msg)` → `248d6a61…06c1` | FIPS 180-4 | ✅ |
| `hmac(0x0b×20, "Hi There")` → `b0344c61…cff7` | RFC 4231 #1 | ✅ |
| `hmac("Jefe", "what do ya want for nothing?")` → `5bdcc146…3843` | RFC 4231 #2 | ✅ |

Reproduce them:

```bash
bazel run //tests/vectors:vectors
```

## On the dialect

Written in Rattle's Rust dialect, so the compiler still proves memory safety
while overflow and out-of-bounds indexing are defined to panic rather than
demanding a hand proof at every index — the guide's recommended path for
bit-twiddling code. Correctness is pinned by the vectors above rather than by
contracts; tightening the hash core to full Rattle with contracts is the obvious
next step.
