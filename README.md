# GHC Patches for Haiku

These are unmerged patches for GHC, that allow building a full GHC toolchain.

Also, `./configure` requires the `--disable-ld-override` at present, as GHC
prefers a different linker than `GNU ld`, and LLVM's `ld.lld` doesn't work
with the same sets of flags as Haiku's GNU binutils does. This is likely due
to the commit 493aaad that treats `fPIE` as `fPIC` instead; however, Haiku is
by definition PIE. So the binutils patches might need a closer look.
