# rattle-crypto

SHA-256, HMAC-SHA256, base64 (both alphabets) and constant-time compare for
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
bazel_dep(name = "rattle_crypto", version = "0.2.0")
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
use rattle_crypto::{base64, base64url, constant_time_eq, hmac_sha256, sha256};

let digest = sha256("hello".as_bytes());                       // [u8; 32]
let tag = hmac_sha256(key, message);                           // [u8; 32]
let token = base64url(&tag);                                   // Vec<u8>, unpadded
if constant_time_eq(token.as_slice(), presented) { /* ... */ }  // no early exit

let integrity = base64(&sha256(archive));                      // Vec<u8>, padded: "sha256-<this>"
```

### API

```rattle
pub const BLOCK_LEN: usize = 64;
pub const DIGEST_LEN: usize = 32;

pub fn sha256(data: &[u8]) -> [u8; 32]
pub fn hmac_sha256(key: &[u8], message: &[u8]) -> [u8; 32]   // RFC 2104
pub fn base64url(data: &[u8]) -> Vec<u8>                      // RFC 4648 §5, unpadded
pub fn base64(data: &[u8]) -> Vec<u8>                         // RFC 4648 §4, padded
pub fn constant_time_eq(a: &[u8], b: &[u8]) -> bool
```

`hmac_sha256` follows RFC 2104: a key longer than the 64-byte block is hashed
first, a shorter one is zero-padded. `constant_time_eq` folds the length
difference into the result and reads every byte of the shorter run, so it does
not reveal where two values first differ.

Both base64 functions are here because the two alphabets are not
interchangeable and picking the wrong one fails silently. `base64url` (§5) uses
`-` and `_` and no padding, which is what goes in a URL or a token. `base64`
(§4) uses `+` and `/` and pads to a multiple of four with `=`, which is what
Subresource-Integrity style strings use — `sha256-<base64>`, as in a Bazel
registry's `integrity` field — so a digest can be compared against one.

## Correctness

44 vectors, all checked against published values. The suite is self-checking — it
prints a line per case and **exits non-zero** if any digest differs, so it is a
test rather than a printout:

```bash
bazel run //tests/vectors:vectors     # PASS — every vector matches its published value.
```

| Group | Cases | Source |
|---|---|---|
| SHA-256 known answers | `""`, `"abc"`, 448-bit, 896-bit | FIPS 180-4 |
| SHA-256 **padding boundaries** | `"a"` × 1, 55, 56, 57, 63, 64, 65, 119, 120, 121, 128 | derived |
| HMAC-SHA256 | cases 1, 2, 3, 4, 6, 7 — including 131-byte keys that must be hashed first | RFC 4231 |
| base64url | `""`→`foobar` progression, plus `fb ff bf` → `-_-_` | RFC 4648 §5 |
| base64 (padded) | same progression → `Zg==`/`Zm8=`/`Zm9v`, `fb ff bf` → `+/+/`, and `base64(sha256("abc"))` against a real integrity string | RFC 4648 §4 |
| constant_time_eq | equal, differs at first byte, differs at last byte, prefix, empty vs empty, empty vs non-empty | — |

The padding boundaries matter most: at 56 bytes the 8-byte length no longer fits
in the same block and a second tail block is required. That transition is where
SHA-256 implementations usually break, so each side of it is pinned.

## What is proven, and what is only tested

Rattle can prove things, so it is worth being exact about which is which here.

**Proven by the compiler:**

- **Memory safety** across the whole crate — no out-of-bounds access, no aliasing
  violation. This comes from the Rust dialect and holds by construction.
- **`rotr` is never asked to shift by an invalid amount.** `rotr` computes
  `x << (32 - n)`, which overflows a `u32` when `n` is 0 or above 31. Its contract
  is `requires { (0 < n) × (n < 32) }`, and the compiler discharges that at all ten
  call sites (the SHA-256 rotation constants). The footgun is ruled out at compile
  time, not by inspection.

**Tested, not proven:**

- **The digest itself.** That `sha256` computes SHA-256 is established by the
  vectors above, not by a proof against a specification. A proof of the
  compression function is a far larger undertaking (see HACL* for the scale).
- **`constant_time_eq`'s correctness.** The intended contract is
  `result ≡ true` exactly when the two sequences are equal. It is written and
  tested, but proving it needs a hand-written loop invariant — `auto` cannot
  discharge it, and we tried. Contributions welcome.
- **Timing behaviour.** `constant_time_eq` is written without an early exit and
  folds the length difference into the result, but no timing analysis has been
  done and the compiler does not prove constant-time execution.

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
