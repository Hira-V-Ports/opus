# libopus for Hira-V

Upstream libopus **1.6.1** (tag `v1.6.1`, https://github.com/xiph/opus), BSD-3-Clause (`COPYING`), as Hira-V's
`opus.lib` carries it: the decoder and the encoder, the multistream and projection layers. Hira-V's own glue
(`software/lib/opus/`, MPL-2.0) and build rules (`software/lib/xiph.mk`, `emu/hosttests/xiph/xiph.mk`) are in the
Hira-V tree, built from upstream's own source lists (`celt_sources.mk`, `silk_sources.mk`, `opus_sources.mk`);
nothing here builds on its own. Documentation: `docs/Xiph-Codecs.md` in the Hira-V tree.

This branch, `hirav`, is upstream's tag with **no source changes**: libopus keeps nothing writable (its tables are
constant; its state is the caller's), so `opus.lib` is pure as it stands. Hira-V builds it with:

| | |
|---|---|
| RV32 (the Tang) | `FIXED_POINT`, `ENABLE_RES24` (24-bit internal resolution, upstream's default for fixed builds), the float API kept (the A25 has an FPU) |
| RV64 (every other machine) | float (upstream's reference build) |
| everywhere | `VAR_ARRAYS`, `HAVE_LRINTF`, `ENABLE_HARDENING` (`celt_fatal` is Hira-V's: `OVERRIDE_celt_fatal`); no DNN (deep PLC, DRED, OSCE), no QEXT, no run-time CPU detection |

No RISC-V vector code exists upstream (1.6.1, nor `main` as of 2026-12-08), so none is enabled.
