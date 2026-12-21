# rattle-crypto

SHA-256, HMAC-SHA256, base64url and constant-time compare for
[Rattle](https://github.com/anthropics/rattle), with no dependencies beyond `std`.

Rattle's standard library provides none of these. `hmac` appears nowhere
upstream, and SHA-256 exists only as proven compiler intrinsics rather than a
callable API — so any Rattle program that signs a token, derives a key,
authenticates a message or compares a secret has to write them itself. This crate
is that, written once and checked against the published vectors.

> **Status: experimental, NOT audited.** It matches the published test vectors,
> but it has had no cryptographic review and no side-channel analysis beyond the
> constant-time comparison below. Don't protect anything that matters with it
> until someone qualified has looked at it.

## Install

Rattle has no package registry yet, so depend on it the way Bazel modules do.
In your `MODULE.bazel`:

```starlark
bazel_dep(name = "rattle_crypto", version = "0.1.0")
git_override(
    module_name = "rattle_crypto",
    remote = "https://github.com/papaonlegs/rattle-crypto.git",
    commit = "<pin a commit>",
)
```

Then in the `BUILD.bazel` of the crate that uses it:

```starlark
load("@rattle//bazel:rules.bzl", "rattle_library")

rattle_library(
    name = "my_crate",
    deps = [
        "@rattle//library/std",
        "@rattle_crypto//:rattle_crypto",
    ],
)
```

Vendoring the `src/` directory into your own crate works just as well, and is
the simpler option while the ecosystem settles.

## Use

```rattle
use rattle_crypto::{base64url, constant_time_eq, hmac_sha256, sha256};

let digest = sha256("hello".as_bytes());                       // [u8; 32]
let tag = hmac_sha256(key, message);                           // [u8; 32]
let token = base64url(&tag);                                   // Vec<u8>, unpadded
if constant_time_eq(token.as_slice(), presented) { /* ... */ }  // no early exit
```

### API

```rattle
pub const BLOCK_LEN: usize = 64;
pub const DIGEST_LEN: usize = 32;

pub fn sha256(data: &[u8]) -> [u8; 32]
pub fn hmac_sha256(key: &[u8], message: &[u8]) -> [u8; 32]   // RFC 2104
pub fn base64url(data: &[u8]) -> Vec<u8>                      // RFC 4648 §5, unpadded
pub fn constant_time_eq(a: &[u8], b: &[u8]) -> bool
```

`hmac_sha256` follows RFC 2104: a key longer than the 64-byte block is hashed
first, a shorter one is zero-padded. `constant_time_eq` folds the length
difference into the result and reads every byte of the shorter run, so it does
not reveal where two values first differ.

## Correctness

Verified against the published vectors, not merely compiled:

| Vector | Source | |
|---|---|---|
| `sha256("")` → `e3b0c442…b855` | FIPS 180-4 | ✅ |
| `sha256("abc")` → `ba7816bf…15ad` | FIPS 180-4 | ✅ |
| `sha256(448-bit message)` → `248d6a61…06c1` | FIPS 180-4 | ✅ |
| `hmac(0x0b×20, "Hi There")` → `b0344c61…cff7` | RFC 4231 #1 | ✅ |
| `hmac("Jefe", "what do ya want for nothing?")` → `5bdcc146…3843` | RFC 4231 #2 | ✅ |

Reproduce them yourself:

```bash
bazel run //tests/vectors:vectors
```

## On the dialect

Written in Rattle's Rust dialect, so the compiler still proves memory safety
while overflow and out-of-bounds indexing are defined to panic rather than
demanding a hand proof at every index — the approach the Rattle guide recommends
for bit-twiddling code. Correctness here is pinned by the vectors above rather
than by contracts. Tightening the compression function to full Rattle with
contracts (so the digest is proven, not just tested) is the obvious next step and
contributions are welcome.

## Licence

MIT.
