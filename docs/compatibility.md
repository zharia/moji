# Compatibility

## Toolchain

Development now pins Mojo `1.2.0` for the v0.2.0 compiler-specific artifact. Precompiled `.mojoc` files are tied to
the exact compiler version that produced them, so both the Pixi environment and
Conda recipe pin the compiler. Compiler upgrades are explicit compatibility
events and require the full locked test suite.

## Grapheme segmentation

All public grapheme operations, including `GraphemeBoundaryIndex`, delegate to
the **Mojo 1.2.0 standard library**. This compiler pin is the segmentation
version contract. The independent terminal-width tables use Unicode 17.0.0;
that does not imply the compiler implements every Unicode 17.0.0 boundary.
Moji applies no locale, editor, or terminal-specific segmentation tailoring.

The mandatory `pixi run --locked test` / `check` gate verifies the vendored
official Unicode **17.0.0 GraphemeBreakTest** and license checksums, then runs
all **766 cases** plus empty text through the public streaming and indexed
grapheme APIs. It checks cluster counts, spans, all exact byte boundaries,
every interior-byte rejection, and every half-open cluster slice. The
version-specific exception file records each accepted divergence from the
official Unicode corpus. The Mojo 1.0.0 profile remains preserved separately
as historical evidence; the Mojo 1.2.0 profile is independently validated and
currently records nine exact standard-library divergences.
No corpus case is skipped. Every exception must match its recorded boundaries;
new mismatches, changed exceptions, unused exceptions, and exceptions that now
match Unicode fail the test.


Compiler upgrades must run this gate on all supported platforms and review
every boundary change. Remove obsolete exceptions after reviewing their
consumer impact; document any newly accepted mismatch individually. Never
replace the corpus expectation wholesale with compiler output. Upgrading the
official corpus also requires its provenance/checksum update and a fresh
exception review. See [data provenance](data-provenance.md#grapheme-conformance-fixture).

## Platforms

| Platform | Status |
| --- | --- |
| macOS ARM64 | CI target |
| Linux x86-64 | CI target |
| Linux ARM64 | CI target |
| Windows/WSL | Not yet supported or tested |
| GPU | Not supported unless explicitly listed in the roadmap |

The `0.x` series is experimental and does not promise source compatibility
between minor releases. Each release names the exact compiler used to build it.
