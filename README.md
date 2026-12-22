# rattle-crypto

SHA-256, HMAC-SHA256, base64 (both alphabets) and constant-time compare for
[Rattle](https://github.com/anthropics/rattle), with no dependencies beyond `std`.

Rattle's standard library provides none of these. `hmac` appears nowhere
upstream, and SHA-256 exists only as proven compiler intrinsics rather than a
callable API — so any Rattle program that signs a token, derives a key,
authenticates a message or compares a secret has to write them itself. This crate
is that, written once and checked against the published vectors.

Written in **plain Rattle** — not the Rust dialect — and marked `#![total]` and
`#![never_panics]`, so the compiler proves that every function terminates and
that none of them can panic: no overflow, no index out of range, no shift past
the word. See [what is proven](#what-is-proven-and-what-is-only-tested) for the
exact claim and its limits.

> **Status: experimental, NOT audited.** The proofs say it cannot go wrong; the
> vectors say it computes the right answer. Neither is a cryptographic review,
> and there has been no side-channel analysis beyond the constant-time comparison
> below. Don't protect anything that matters with it until someone qualified has
> looked at it.

## Install

Rattle has no package registry yet, so depend on it the way Bazel modules do.
In your `MODULE.bazel`:

```starlark
bazel_dep(name = "rattle_crypto", version = "0.3.1")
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

The harness is plain Rattle too (since 0.3.1). The vectors are computed by
`#[total]` functions, so the build proves that computing them can't panic or
hang, and only the `main` that prints them is `#[unconfined] #[partial]`. It
judges each vector with plain `==`, not with this crate's `constant_time_eq`:
the 0.3.0 harness used `constant_time_eq` for that, and a `constant_time_eq`
that always returned `true` passed every case. These planted bugs were each
caught (exit 1) and then reverted:

| Planted bug | Cases that fail |
|---|---|
| padding boundary `rest + 9 > 64` → `rest + 8 > 64` | `448-bit`, `a*56`, `a*120` |
| `constant_time_eq` always returns `true` | differs at last byte, differs at first byte, prefix, empty vs non-empty |
| `constant_time_eq` ignores the bytes and compares only lengths | differs at last byte, differs at first byte |

## What is proven, and what is only tested

Rattle can prove things, so it is worth being exact about which is which.

This crate is **plain Rattle, not the Rust dialect**, and it carries two
crate-level marks:

```rattle
#![total]
#![never_panics]
#![targets("x86_64-linux")]
```

A Rattle build fails unless every proof obligation is discharged, so those marks
are checked, not asserted.
> **On the two marks.** Rattle's reference defines `#[total]` as "it doesn't
> panic, and it ends", so `#![total]` already subsumes `#![never_panics]`: there
> is one guarantee here, not two that add up. `#![never_panics]` is kept as
> explicit documentation of intent, and because it is the narrower claim a reader
> is most likely to be checking for.

**Proven by the compiler:**

- **Every function terminates.** Each loop supplies a measure that strictly
  decreases, in `proofs/Invariants.antt`.
- **Nothing here can panic.** That means, concretely: no integer overflow, no
  index out of range, no shift past the width of the word, no division by zero.
  In the Rust dialect each of those is *defined* to panic; here each one is a goal
  that had to be discharged before the build would pass.
- **Memory safety**, as everywhere in Rattle.

Two of those were real, not formalities. The message-schedule loop reads
`w[i-2]`, `w[i-7]`, `w[i-15]` and `w[i-16]`, and a `usize` subtraction that
underflows is a panic — so the loop invariant has to state `16 ≤ i`, not merely
`i ≤ 64`. And `as u8` is a *checked* cast in plain Rattle, so serialising the
state needs `((v >> 16) & 0xff) as u8`; without the mask there is a goal
`(value / 2^16) < 2^8` that does not hold.

The proofs are load-bearing, and that is checkable: delete the one precondition
on `compress` (`requires { 64 ≤ length block.now }`) and the build fails with four
`in_bounds` goals rather than compiling into a crate that reads past a short
block.

**Not covered by `#![never_panics]`:**

- **Heap exhaustion.** `hmac_sha256`, `base64` and `base64url` build a `Vec`, and
  an allocation failure aborts. Rattle's contracts do not cover the heap's abort
  unless the code uses the `try_` methods under a `limit`. So "cannot panic" is
  the precise claim; "cannot fail" is not.
- **Stack overflow**, which no Rattle contract rules out.

**Tested, not proven:**

- **The digest itself.** That `sha256` computes SHA-256 is established by the 44
  vectors above, not by a proof against a specification of the compression
  function. That is a far larger undertaking — see HACL* for the scale — and the
  natural next step for this crate.
- **Timing behaviour.** `constant_time_eq` is written without an early exit and
  folds the length difference into the result, but no timing analysis has been
  done and the compiler does not prove constant-time execution.

### No preconditions on the public API

Every exported function is total for every input, with nothing for a caller to
discharge. That is deliberate: a `requires` clause on a library's entry points
pushes a proof obligation onto everyone who uses it. The one internal
precondition, on the private `compress`, never reaches a caller.

The bit count in `sha256` is formed with `wrapping_mul`, which matters only for a
message of 2^61 bytes or more — and FIPS 180-4 does not define SHA-256 beyond
2^64 bits, which is exactly that length. The wrap begins where the specification
stops, and no such slice can exist on this target regardless.

### An earlier contract, now deleted

Version 0.2.0 hand-rolled a rotate with a precondition:

```rattle
fn rotr(x: u32, n: u32) -> u32 requires { (0 < n) × (n < 32) }
{ (x >> n) | (x << (32 - n)) }
```

In the Rust dialect that is the right move — `x << (32 - n)` would otherwise
panic at run time, and the contract moves the check to compile time. In plain
Rattle it is the wrong one: `u32::rotate_right` has no `requires` at all and
carries a stronger clause than the hand-rolled version could,
`ensures { result ≡ specs.bits.rotate_right bits self amount }`. The function was
deleted rather than proved.

## Licence

MIT.
