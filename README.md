# compiler-rt-builtins (source package)

The routines a compiler emits calls to — division, comparison, the `__aeabi_*`
helpers — **compiled with the consuming program's own flags**.

```toml
[dependencies]
llvm.compiler-rt-builtins = "23.1.3"
```

mcpp reports `compiler-runtime compiler-rt (compiler-rt-builtins@23.1.3, graph)`.

The version is upstream's: every file under `builtins/` is byte-identical to
`compiler-rt/lib/builtins` at `llvmorg-23.1.3`. A fourth segment is the
packaging revision when one is needed, written out in full because a bare
requirement in mcpp is an exact pin rather than a caret.

## Why it is a separate package from the C library

picolibc's `printf` formats floats through ryu, which calls routines no C
library defines — and on rv64 a 128-bit shift the instruction set has no
instruction for. A C library carrying its own copy would be wrong for anyone
supplying their own builtins. The dependency edge says the same thing and can be
overridden.

## compiler-rt does not recognise a `thumb*` triple

Configuring upstream's CMake with `thumbv6m-none-eabi` produces a build tree
with **no builtins target at all**: cmake succeeds, ninja reports "no work to
do", and the failure surfaces much later as a missing file. Only
`armv6m-none-eabi` works, and it then names the archive after *that* spelling.

A source package has neither problem: there is no archive to name and no triple
to translate.

## One list for all seven profiles, and it is the smallest one

Upstream picks per CPU, and the sets are nested rather than equal — 25 files on
armv6-m, 54 on armv7-m, 72 on armv7e-m, 90 on armv8-m.main. The extra ones are
Thumb-2 and VFP assembly, and assembling them on a smaller core fails outright:

```
umodsi3.S:35: error: conditional execution not supported in Thumb1
save_vfp_d8_d15_regs.S:29: error: instruction requires: fp registers
```

So the list is the **intersection**, and the routines it leaves out are supplied
by the generic C — those assembly files are optimisations, not the only
implementation. Measured: every file in the list assembles on `thumbv7m` as well
as on `thumbv6m`.

That is a cost, stated: a Cortex-M33 gets the portable division routine rather
than its own. Seven profiles that all work was preferred to four that are faster.

## Licence

Apache-2.0 WITH LLVM-exception, as compiler-rt. See `LICENSE.compiler-rt`.

## The iOS rows

The official LLVM macOS payload builds `libclang_rt.osx.a` and no `ios` or
`iossim` archive (measured on llvm 22.1.8), and clang's Darwin driver links the
archive only when the file exists. A program that reaches an availability check
(`__builtin_available`, or a system header that uses it) then fails at link
with `__isPlatformVersionAtLeast` undefined, and nothing said so earlier. The
routine is in `os_version_check.c`, a Darwin translation unit. From 22.1.8.5 this
package carries upstream's Darwin selection under `cfg(os = "ios")`, and an
iOS application declares it beside its C++ standard library package:

```toml
[target.'cfg(os = "ios")'.dependencies]
llvm.compiler-rt-builtins = "22.1.8.5"
llvm.libcxx               = "22.1.8.1"
```

mcpp reports `compiler-runtime compiler-rt (compiler-rt-builtins@22.1.8.5, graph)`
on those rows, and prints a degradation naming this package when the payload
has no archive for the platform and the graph declares none.

## The ok-image rows (22.1.8.6)

For `x86_64-openkal` and `aarch64-openkal` (openkal SPEC clause 12) the
package also builds the 128-bit routines, and on x86_64 the 80-bit ones: an ok
image carries its own C library (openkal-musl), whose `printf` reaches the
128-bit `long double` routines on AArch64. Every other row builds exactly the
set it built before; the exclusions moved from the base set into a
`cfg(not(os = "openkal"))` block, because a negative glob applies to the merged
set and a positive in a later block could not have re-added a file.
