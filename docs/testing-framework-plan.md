# Testing Framework Plan

Status: the stream-based regression baseline is complete and its blocking gate is closed. All nine CI workflows passed at `1d9f2104e65c291020367958b21807215284c19d` on 2026-11-06, including the full native platform matrix. The [remote qualification record](../.github/CI.md#baseline-gate-closed) links the runs and distinguishes native tests, cross-build checks, and optional jobs. The buffer refactor is unblocked; codec implementation still depends on its buffer prerequisites. The baseline includes 96 hand-constructed fixtures, 38 external basic encodings, 24 external full-block/tail bodies, all initial declared edge obligations, direct MC68000/Z80 matrices, moduled DMA/interrupt checks, option/header/output-failure regressions, and installed static/shared consumers. The [baseline review](../tests/references/baseline.md) records qualifications. Open documentation, maintenance, exhaustive-parameter, and checked-memory/constexpr tasks below remain separately scoped follow-ups.

> [!IMPORTANT]
> The regression prerequisite for [`buffer-refactor-plan.md`](buffer-refactor-plan.md) and [`codec-implementation-plan.md`](codec-implementation-plan.md) is satisfied. Perform the buffer refactor under this suite, then use the same framework for test-driven implementation of new codecs. Checked-memory safety and constexpr inverse tests must land with the buffer facilities they exercise.

The dependency order is:

1. establish the testing framework and capture current codec behaviour;
2. perform the buffer refactor under the regression suite;
3. improve existing codecs and add new codecs using test-driven development.

Research, format documentation, fixture collection, and other non-mutating design work in the two dependent plans may continue before this plan is complete. Documentation deliverables and their validation are tracked in [`documentation-plan.md`](documentation-plan.md).

## Goals

1. Detect behavioural regressions while existing codecs are refactored.
2. Provide a concise TDD workflow for every new codec.
3. Test C++ encoders and decoders independently as well as by round-tripping.
4. Exercise every declared legal format edge/token type in both encoding and decoding, with exhaustive parameter combinations tracked separately.
5. Assemble and execute the shipped MC68000 and Z80 decoder sources as part of automated tests.
6. Qualify each assembly decoder's provenance and validation strength, then use it to cross-check C++ encoders without assuming that field use or a separate implementation language alone makes it an independent oracle.
7. Keep fixtures deterministic, redistributable, and traceable to their source.
8. Integrate all test layers with CMake, CTest, local development, and CI.

## Current Baseline

The project now has Catch2 v3 utility and codec targets registered with CTest. The shared-header review expands the endian baseline to bit buffers, callable references, stream/range utilities, spans, decoder wrappers, LZSS helpers, and CLI helpers. Existing and new `static_assert`s remain compiled. The current normal suite has 44 utility cases, 81 codec/fixture cases, and one installed-package case on the qualified 128-bit-capable configurations. Assembly adds eight groups, stress adds one case, and the optional binary comparison adds one case. The following checkpoints retain their historical counts. See [the test workflow](../tests/README.md), [the low-level review](low-level-review.md), [pinned master-binary comparisons](../tests/references/README.md), and [external codec qualification](../tests/references/external.md).

The declared edge audit covers 50 encoder forms, 51 decoder forms, and 44 selected boundary obligations. The reviewed direct assembly audit records 4,340 checks across 52 images; the module audit records 1,168 cases across eight queue images, 3,000 level-6 interrupts, and 1,510 logical DMA transfers. These are retained corpus audit counts, not CTest entry counts or measurements of every CI job. The normal 126 entries plus eight assembly groups total 134; optional stress and binary comparison each add one. Configurations without 128-bit support may discover fewer utility cases.

### Historical C++ checkpoints

The following paragraphs preserve results and limitations at each earlier checkpoint. Their counts and pending items are historical; current status is summarized above.

The first implementation checkpoint contains 17 unit cases, including exhaustive 16-bit byte swapping and a deterministic 64-bit corpus. These pass with GCC 16.2, Clang 23.1, and MSVC 19.44 in C++20 mode; GCC also passes in C++23 mode and with 128-bit support disabled after loading its platform headers. Full GCC and MSVC library/tool builds pass, and a separate `BUILD_TESTING=OFF` configuration builds without Catch2. These checks establish the endian utility baseline, not codec compatibility or the assembly oracle gate.

A second checkpoint adds seven LZSS codec round-trip cases, hand-authored ComperX vectors, and Enigma boundary/reference checks. Default CLI comparisons against both published Windows binaries and frozen current master cover 160 cases per reference and compare both encodings and all self/cross-decodes. They exposed pre-test ComperX/Rocket failures and Enigma size regressions; the repaired branch matches both references byte-for-byte on that corpus. These references share mdcomp lineage and do not replace independent format/assembly oracles. The MSVC CI job imports the hash-pinned published snapshot and runs the comparison; other builds can opt in through `MDCOMP_REFERENCE_BIN_DIR`.

A third checkpoint adds a shared stream adapter, deterministic basic/padding contracts for all ten codecs, 86 hand-constructed decoder vectors, and module-boundary/maximum-header checks for all eight moduled APIs. Fixtures exercise embedded sources and existing output prefixes. These exposed empty Nemesis encoding, LZKN1's legal 34-byte match, Rocket's seeded-history transition/output origin, and missing Rocket module history; the resulting fixes are covered. Saxman sized/headerless paths and both Nemesis encoder modes have explicit cases. Failure artifacts record the seed, input, encoding, decoded output, and diagnostics; automatic shrinking is still pending.

External qualification now includes the primary original KENS 1.4 RC3 distribution, the SourceForge 1.4.22/1.5 alpha archive, KENSSharp, and kirjavascript's RLE. The alpha's rewritten codecs and KENSSharp share flamewing/mdcomp ancestry; original KENS remains a separate reference. Twenty encodings that passed all self/cross-checks are retained as reference-generated fixtures. Reference failures are recorded rather than blessed, including original KENS encoder/decoder discrepancies and KENSSharp's reversed Saxman size calculation. The RLE header adaptation is explicit; its assembly decoder has not yet been executed. This checkpoint does not complete the assembly or 100% format-edge gate.

The expanded checkpoint passes all 109 offline CTest cases with GCC 16.2, Clang 23.1, and MSVC 19.44. GCC and MSVC also pass the optional 160-case frozen-master audit, for 110 CTest entries each. External-reference disagreements remain visible in the separate qualification report; they are not converted into passing oracle checks.

A format-based follow-up adds pinned Accurate Kosinski, Okumura-derived Saxman, ClownLZSS, and both ClownNemesis modes. Bounded test-only interpreters reproduce two published examples and 38 applicable hand-constructed fixtures. The audit establishes a mdcomp Saxman boundary defect (now fixed), reference framing and encoder defects, and the distinction between Okumura ring copying and Sega whole-token zero filling. Direct fixtures also expose ClownLZSS differences that its encoder-generated corpus misses; noncanonical full-window aliases are explicitly qualified against the rebasing/68k target rather than the original Z80 routine. See [format-based verdicts](../tests/references/format-verdicts.md). The current 111 offline tests pass with all three compilers, and GCC/MSVC retain passing frozen-master comparisons; saved coverage is now 88 hand-constructed and 38 external encodings. Assembly execution and complete format-edge coverage remain pending.

### Working codec inventory

The baselined C++ codec set is:

- Comper and moduled Comper;
- ComperX and moduled ComperX;
- Enigma;
- Kosinski and moduled Kosinski;
- Kosinski Plus and moduled Kosinski Plus;
- LZKN1 and moduled LZKN1;
- Nemesis;
- Rocket and moduled Rocket;
- Saxman and moduled Saxman;
- SnKRLE and moduled SnKRLE.

The current `artc42` target is a stub and belongs to the new work in the codec implementation plan. It must use the TDD path, not be treated as a working baseline codec.

## Test Architecture

### Test runner and build integration

Use CTest as the project-level orchestrator and [Catch2 v3](https://github.com/catchorg/Catch2) as the initial C++ test framework. Catch2 provides native CMake targets and `catch_discover_tests`, while CTest supplies filtering, labels, timeouts, parallel execution, and a common CI entry point.

Add a standard `BUILD_TESTING` path using `include(CTest)`. Test-only dependencies must not be required when `BUILD_TESTING=OFF`, must not appear in installed mdcomp package metadata, and should be supplied through a dedicated test feature in the existing vcpkg workflow. The emulator cores are C, so the test build must also enable C as a project language without changing mdcomp's public C++ API.

Initial CTest labels:

- `unit`: low-level cursor, bitstream, arithmetic, and helper tests;
- `codec`: C++ codec contract and fixture tests;
- `asm-68000`: MC68000 assembly-decoder tests;
- `asm-z80`: Z80 assembly-decoder tests;
- `moduled`: C++ and assembly moduled-format tests;
- `slow`: exhaustive, large-corpus, or long randomized tests.

Checklist:

- [x] Add `include(CTest)` and make all runtime tests conditional on `BUILD_TESTING`.
- [x] Add Catch2 v3 through a test-only vcpkg manifest feature.
- [x] Enable the C language when testing is enabled, ready for test-only emulator targets.
- [x] Create `tests/` with separate support, unit, codec, assembly, and fixture directories.
- [x] Add shared Catch2 utility and codec executables with test-only dependencies.
- [x] Register test cases with CTest using `catch_discover_tests`.
- [x] Apply deterministic per-test timeouts and CTest labels.
- [x] Ensure tests run and write generated files only below the build directory.
- [x] Preserve and continue compiling the existing `static_assert`s.
- [x] Add a documented `cmake --build` plus `ctest` local workflow.
- [ ] Provide reusable compile/run hooks for the tested C++, C, and CLI examples required by [`documentation-plan.md`](documentation-plan.md).

### Common codec contract

Create a test-only codec descriptor that adapts each public codec API to a common operation set:

```cpp
struct codec_test_api {
    std::string_view name;
    encode_fn encode;
    decode_fn decode;
    std::optional<encode_fn> moduled_encode;
    std::optional<decode_fn> moduled_decode;
    codec_edge_manifest edges;
};
```

This descriptor is test infrastructure, not a new public codec API. It should initially wrap the stream interfaces and later wrap the memory-buffer interfaces from the buffer refactor. Running equivalent contract cases through both APIs during migration will prove that the compatibility adapters preserve behaviour.

Checklist:

- [x] Define a common test-only adapter for basic encode and decode operations.
- [x] Add optional moduled encode and decode operations.
- [x] Normalize successful results and diagnostics for assertions.
- [x] Allow a fixture to express codec options, padding, expected consumed input, and expected produced output.
- [x] Run the same contract suite against every applicable codec.
- [ ] During the buffer refactor, run equivalent stream and buffer operations over the same fixtures.
- [x] Add an installed-package smoke test with isolated static/shared consumers for all ten codecs, without Catch2; verify loaded DLLs on Windows.

## C++ Codec Tests

### Round-trip tests

For every working encoder/decoder pair, verify:

```text
decode(encode(uncompressed)) == uncompressed
```

Round-tripping is necessary but not sufficient: a matching encoder and decoder can share the same misunderstanding of a format. Round-trip cases therefore complement, rather than replace, independent known-answer tests.

Each codec should include:

- empty input if the format permits it;
- minimum legal input and alignment;
- literal- or raw-only data;
- highly repetitive data;
- data forcing minimum and maximum match lengths and distances where relevant;
- descriptor-field and bit-buffer boundaries;
- terminator and final-padding boundaries;
- inputs immediately below, at, and above a module boundary;
- a deterministic pseudo-random corpus with recorded seeds.

Checklist:

- [x] Add basic round-trip cases for every working C++ codec.
- [x] Add moduled round-trip cases for every codec exposing moduled APIs.
- [x] Audit the current library option surface: Saxman framing, all eight module APIs and representative positive/non-power-of-two padding, zero/overflow rejection, and both automatically selected Nemesis modes. Exhaustive legal-parameter combinations remain separate.
- [x] Record deterministic random seeds and print the seed on failure.
- [x] Save reproduction artifacts below the build directory when a generated case fails, including its seed, input, encoding, output, and diagnostics.
- [ ] Automatically shrink generated failures to minimal reproductions.
- [x] Bound generated corpora and individual CTest execution; emulator and reference processes also have internal execution/output budgets. General structured malformed-input contracts await checked cursors.

### Known-answer decoding

For every decoder, store known compressed input and its independently known decompressed form, then verify:

```text
decode(known_compressed) == known_uncompressed
```

Known-answer vectors should come from published examples, legally redistributable reference tools, original assembly decoders, or carefully hand-constructed streams. A vector generated only by the C++ encoder under test is not independent and must not be labelled a known-answer vector. Reference-generated vectors with shared mdcomp ancestry may be used as stable regression fixtures, but their lineage must be recorded and they must not be presented as independent confirmation of the shared algorithm.

Checklist:

- [x] Add at least one independent known-answer vector for every decoder.
- [x] Add hand-constructed vectors for token forms not selected naturally by the current encoder.
- [x] Record provenance, license, format variant, and any transformation for every fixture.
- [x] Verify exact decompressed length and bytes.
- [x] Verify compressed input consumption for unambiguous stream fixtures, explicit Saxman bounds, and emulator semantic/read-ahead limits; broader consumption contracts await checked cursors.
- [ ] Add truncated and malformed variants once structured errors are available.
- [x] Do not require byte-for-byte encoded output except for a separately documented compatibility or accurate-encoding mode.

### Reference encoders and current-branch audit

Use deterministic synthetic decompressed inputs with pinned reference encoders to create a known-good compressed corpus without relying on ROM-derived data. Initial reference encoders are:

- [KENSSharp](https://segaretro.org/KENSSharp), using a pinned release or commit from its stable C# implementation;
- the encoder described by the [accurate Kosinski compressor](https://forums.sonicretro.org/threads/accurate-kosinski-compressor.40558/) research, for reference-accurate Kosinski and moduled Kosinski output; and
- the recovered original encoder from the [Saxman compressor source-code discussion](https://forums.sonicretro.org/threads/i-found-the-saxman-compressor-source-code.39261/#post-959463), subject to provenance and redistribution review.

KENSSharp is based on an earlier mdcomp master-branch codebase, before the current branch's extensive C++20 and structural refactors. It is therefore a useful stable cross-version oracle, but not an algorithmically independent implementation. Label its fixtures `reference-generated` and record their shared lineage. A KENSSharp vector can independently exercise the current decoder without invoking the current encoder, but agreement between the two does not by itself prove that their inherited format interpretation is correct.

For each generated fixture, retain:

- the synthetic input bytes or deterministic generator and seed;
- the input's intended edge and boundary obligations;
- reference tool name, source URL, exact release or commit, and license;
- complete command line, codec variant, options, module size, and padding;
- compressed and decompressed sizes and cryptographic hashes;
- whether byte-for-byte compatibility or only valid format output is claimed;
- the independent decoder or assembly routine used for cross-validation.

Prefer committing a small reviewed corpus and its generation metadata rather than making normal tests download or execute every reference encoder. Generation should remain reproducible through an opt-in maintenance target or documented script. Reference encoders do not replace hand-authored streams for legal decoder-only, dominated, ignored-control, or non-canonical token forms that they never emit.

Before treating the current branch as the pre-refactor correctness baseline, audit every current encoder against this corpus:

1. Generate synthetic raw cases covering every encoder edge, minimum and maximum parameters, descriptor boundaries, terminators, input granularity, module boundaries, and deterministic random seeds.
2. Encode them with each applicable pinned reference encoder and the current branch.
3. Decode every reference and current-branch output with each matching shipped assembly decoder, recording its provenance and verification classification, and compare exact output bytes. A provisional routine is an additional subject under test, not sole evidence that the encoder is correct.
4. Decode the reference outputs with the current C++ decoder and verify exact output, input consumption, headers, logical size, and padding.
5. Inspect both outputs against the edge manifest; do not infer format coverage only from a successful round trip.
6. Require byte equality only for a documented accurate or compatibility mode. For shortest-output modes, compare validity, encoded size, declared cost model, and deterministic tie-breaking as applicable.
7. Investigate every discrepancy before changing a fixture or blessing current behaviour. Record confirmed current-branch bugs as explicit baseline failures with minimal reproductions.

The current branch is considered audited only after all supported encoder variants either pass these checks or have a documented, isolated known failure. The audit establishes confidence in the baseline; it must not silently convert a shared KENSSharp/mdcomp bug into expected behaviour.

Checklist:

- [x] Pin KENSSharp, original KENS, Accurate Kosinski, the qualified Okumura-derived Saxman source, Clownacy codecs, and kirjavascript RLE; record licenses and lineage without calling the Saxman adaptation recovered Sega source.
- [x] Define deterministic source recipes and independent observed edge obligations for every working encoder.
- [x] Review external basic/full-block/tail bodies and canonical test-owned module containers; no independent external module-container encoder is claimed.
- [x] Record generator commands, options, versions, lineage, transformations, and hashes in fixture/reference manifests.
- [x] Cross-decode qualified generated streams with applicable C++ and shipped assembly decoders.
- [x] Audit all ten encoders and the current public library option surface against applicable reference fixtures, wire models, and assembly paths; retain unavailable external ComperX/LZKN1 and exhaustive-parameter qualifications.
- [x] Compare exact bytes only where reference-accurate behaviour is promised.
- [x] Keep observed reference failures isolated from accepted fixtures, with format-based verdicts and small reproductions for resolved discrepancies; historical reference crashes/timeouts retain explicit limitations.
- [x] Publish audit matrices, declared obligations, provenance, and known limitations in the test documentation.

### Format-edge coverage

"100% codec coverage" in this plan means coverage of every obligation in the declared semantic format-edge manifest, rather than compiler line coverage or every legal parameter combination. Each codec manifest inventories encoder edge types, decoder token forms, and selected semantic boundaries; newly identified forms require new obligations and fixtures.

Track encoding and decoding separately:

- **encoder coverage** proves that some input makes the encoder select and emit each edge type it is designed to produce;
- **decoder coverage** proves that the decoder accepts each legal edge type, including dominated or non-canonical forms that an optimal encoder may never choose;
- **boundary coverage** exercises minimum and maximum parameters, descriptor reloads, terminators, padding, headers, and format variants.

Use a test-only token observer or inspector to classify the compressed stream produced or consumed. Do not infer edge coverage only from decompressed output, and do not expose instrumentation through the installed public ABI.

Checklist:

- [x] Inventory the initial wire forms for every existing codec in `tests/fixtures/edges.json`.
- [x] Define stable test-only wire-form identifiers.
- [x] Add separate per-codec encoder, decoder, and semantic-boundary obligations.
- [x] Add shared test-owned readers and descriptor observers.
- [x] Add independent Enigma, Nemesis, and SnKRLE wire interpreters.
- [x] Verify every claimed encoder form in actual emitted bytes.
- [x] Use hand-authored decoder-only forms, including the Kosinski discard control.
- [x] Fail with codec/mode/form context for an uncovered obligation.
- [x] Require manifests and initial failing fixtures in the test contribution workflow.
- [x] Add optional diagnostic compiler line/branch coverage without replacing format-edge coverage or imposing a percentage threshold.

### Constexpr LZSS adaptor inverse tests

After the buffer refactor replaces the LZSS stream wrappers with span-backed memory and descriptor cursors, reuse those allocation-free paths in constant-evaluated adaptor tests. This is a migration-stage addition to the test suite, not a prerequisite for capturing the current stream-based regression baseline.

A test helper should:

1. construct a valid encoder-supported edge and an explicit starting decompressed position;
2. call `Adaptor::encode_edge` through a fixed-capacity output and descriptor cursor, then finalize it;
3. construct the matching input cursor over exactly the produced bytes;
4. call `Adaptor::decode_edge` into a fixed-capacity constexpr-compatible edge collector initialized with the same decompressed position; and
5. call `Adaptor::output_edge` for the original and decoded edges using separate fixed output cursors with identical initialized history; and
6. compare the produced bytes and output position, as well as the decoded semantic edge, decompressed-size change, continuation or termination result, and exact compressed input consumption with the encoded case.

Semantic edge equality compares type, symbol or inline data, distance, and length as applicable. It does not compare incidental storage ownership or the compressed-stream position currently stored on decoded nodes. Rocket, Saxman, and any other position-dependent formats must be checked at representative wrap boundaries as well as at ordinary positions. Dictionary cases must seed both fixed output buffers with identical deterministic history, including cases whose match overlaps newly produced output. Format-defined zero-fill forms should compare their produced bytes rather than a sentinel distance used only by the encoder's graph.

Require direct `static_assert` checks for every encoder-supported edge form and its minimum and maximum legal parameter values. Use the same helper in parameterized Catch2 tests for broader deterministic position and value coverage. A compile-time assertion should prove `decode_edge(encode_edge(edge))` semantic equivalence; it must not claim that all accepted byte sequences round-trip byte-for-byte. Decoder-only, non-canonical, compatibility, and ignored-control encodings still require independent known-answer decoder tests.

Checklist:

- [ ] Add a fixed-storage constexpr edge-codec harness after the memory cursor migration.
- [ ] Define per-adaptor semantic edge comparison, including `output_edge` bytes, output-size, and termination behaviour.
- [ ] Add `static_assert` inverse checks for every encoder-supported LZSS edge form at minimum and maximum parameter values.
- [ ] Cover literal, fixed-history dictionary, overlapping dictionary, packed literal, zero-fill, and terminator output behaviour as applicable.
- [ ] Exercise position-dependent encodings before, at, and after their wrap boundaries.
- [ ] Reuse the helper in runtime parameterized tests for a broader deterministic corpus.
- [ ] Keep decoder-only and non-canonical forms in the independent decode suite.

### Safety and negative tests

The buffer refactor needs tests that distinguish a correct error from silent truncation, out-of-bounds access, or partial writes.

Checklist:

- [ ] Add malformed descriptor, truncated parameter, invalid distance, invalid length, missing terminator, and impossible-size cases as applicable.
- [ ] Surround fixed output buffers with canaries and verify they remain unchanged.
- [ ] Verify insufficient fixed buffers fail before the first output write.
- [ ] Verify exact-size fixed buffers succeed without touching adjacent bytes.
- [ ] Verify borrowed-buffer alignment failures report the requested and actual alignment.
- [ ] Verify owned and mapped destinations resize to the exact prepared size.
- [ ] Verify failed prepare operations do not mutate the destination.
- [x] Run the available C++ and emulator contracts under Linux ASan/UBSan.

## Assembly Decoder Tests

The current audit totals are summarized in [Current Baseline](#current-baseline). The direct and moduled milestones below are complete for the declared configuration matrix; deployment history and real-hardware behavior remain qualified separately.

### Historical assembly checkpoints

The following checkpoints retain their original counts and then-open work; later milestones supersede those pending items.

The moduled checkpoint executes all four shipped queues under byte/word DMA address conventions: 1,112 recorded cases, 2,392 actual level-6 CPU exceptions, and 1,406 completed transfers. The [hardware contract and fixes](../tests/asm/moduled-hardware.md) describe the test boundary and newly exposed build/resume/empty-archive defects. Full suites pass with 119 entries on GCC/Clang and 120 on MSVC including frozen-master comparisons. VDP contention and real-hardware behavior remain unclaimed.

The optimization follow-up expands execution to 48 images and 3,807 recorded decoder/case checks: 477 existing known-answer checks, 2,220 additional hand-authored tail checks, 243 external encodings, 818 C++ encoder interoperability checks, and 49 containment checks. The matrix covers unroll levels 0..3, LUT/extreme-unroll choices, Saxman even/odd source and byte-header paths, and ComperX RTS/register-return paths. All fourteen original default images remain byte-identical. The new vectors cover small unroll residues and larger counter boundaries; they are additional to the 88 saved fixture manifest entries. Saxman's legitimate discarded stack-byte read required a narrowly declared scratch word in the harness, validated with two poison patterns; no decoder data defect was exposed by this matrix. See [the matrix and qualifications](../tests/asm/README.md#optimization-configuration-matrix). Deployment research, complete semantic edge inventories, headerless assembly entry coverage, and the moduled hardware shim remain open.

The first executable checkpoint is implemented in [tests/asm](../tests/asm/README.md): pinned ASL builds only M68K/Z80 backends; bounded Musashi and superzazu/z80 harnesses execute ten shipped direct decoders and four optional original-derived Sega routines. The initial audit recorded 446 passing decoder/case checks: 133 known-answer checks, 65 saved external encodings, 233 C++ encoder interoperability checks, and 15 containment checks. Calibration gates bootstrap checks, which gate encoder interoperability. GCC 16.2, Clang 23.1, and MSVC 19.44 pass locally on Windows. With the timing/CLI follow-up, the full suite has 117 CTest entries, or 118 with the optional frozen-master comparison. Fixture TSVs now include formatted timing and modeled 68000 bus transfers; `mdcomp-asm-run` executes supplied files and alternative ASL images with text/JSON timing. Bus counts are explicitly qualified as logical Musashi transfers, not hardware-accurate prefetch/dummy cycles. CI is configured for Linux, macOS, MinGW, and MSVC; remote results remain to be observed.

This checkpoint fixes the duplicate ComperX entry label, Saxman's final-byte accounting, both Z80 Kosinski variants' two-byte short copies, and Rocket's position, seeded-history, and unsigned-length handling. Original Z80 Saxman's initial full-window alias is explicitly rejected as a portable zero-fill fixture because it reads unwritten output. Per-image hashes, configuration, provenance, read-ahead allowances, and observed coverage are retained; deployment history remains unknown. Alternative assembler configurations, complete format-edge coverage, and the moduled queue/DMA/interrupt shim remain outstanding, so the refactor gate stays blocked.

### Oracle qualification and bootstrap

The shipped assembly decoders do not all have the same provenance or maturity. Some are highly optimized, hand-crafted routines written by mdcomp's author. Some of those have years of field use without known bug reports; others have not been used externally. Field experience is useful evidence, but absence of reports is not proof, and a hand-crafted assembly decoder may share format assumptions with the C++ implementation even when it shares no code.

Record these dimensions independently for every routine:

- **provenance:** recovered/original, reference-derived, independently hand-crafted, or sharing authorship/design lineage with the C++ codec;
- **deployment:** no known use, limited/unknown use, or sustained use in named projects and versions;
- **verification:** unverified, independently sourced known-answer verified, cross-implementation verified, emulator verified, and real-hardware verified;
- **configuration:** assembler options, lookup-table mode, loop-unroll level, alignment mode, and any other materially distinct build variant tested.

Do not collapse these into a single confidence score. Preserve the evidence so a test or fixture can state exactly what corroborates it.

The maintainer's historical initial assessment is retained below. The [per-file inventory](../tests/references/assembly-inventory.json) and recorded bootstrap/configuration audits now supply the test evidence; initial confidence is not a current verification classification.

| Routine group | Initial confidence | Required treatment |
| --- | --- | --- |
| MC68000 Comper and ComperX | Almost certainly correct | Run the complete suite and record optimization and field-use evidence |
| MC68000 Kosinski and Kosinski Plus | Almost certainly correct | Run direct and moduled suites and compare reference-accurate Kosinski streams |
| MC68000 Saxman | Almost certainly correct | Cross-check the recovered original encoder and boundary/trailing-data cases |
| Enigma and Nemesis | Correct; minor edits of original routines | Diff the edits from their originals and test both unchanged and modified behavior |
| Common moduled framework | Known working | Validate its queue, interrupt/resume, final-module, and DMA contracts in the hardware shim |
| All remaining routines | More suspicious | Keep provisional until the full bootstrap suite passes |

The shipped repository inventory does not contain a Nemesis assembly source. The optional importer now supplies the hash-pinned Sonic 1 original-derived Nemesis routine as an out-of-tree reference, and its RAM entry passes the emulator suite. This does not add a shipped mdcomp Nemesis assembly implementation.

Before an assembly routine is used as the sole differential oracle for current C++ encoder output, bootstrap it with compressed vectors not generated by that current encoder. Use hand-authored token streams, published data, pinned reference encoders, recovered original encoders, or the other architecture where genuinely independent. A shared-lineage KENSSharp vector and a same-author assembly decoder still provide valuable triangulation, but neither alone proves the inherited interpretation.

For a hand-crafted routine with little or no field use:

1. test one hand-authored vector for every decoder token form;
2. test minimum and maximum lengths, distances, counts, headers, and terminators;
3. exercise descriptor reloads, overlap, wraparound, alignment, and read-ahead boundaries;
4. compare against every applicable pinned reference encoder or independent decoder;
5. run guard-region, instruction-budget, and malformed-input cases in the emulator;
6. run representative cases on real hardware when practical; and
7. only then mark the routine qualified for encoder differential testing.

Highly optimized routines require tests around the invariants introduced by their optimizations, including loop-unroll tails, lookup-table and non-table paths, source alignment, deliberate read-ahead, stack-based exits, and interrupt/resume points where applicable.

Checklist:

- [x] Add per-source provenance, attribution/design lineage, explicit deployment/real-hardware status, and per-image verification/configuration metadata for every direct assembly routine.
- [ ] Identify hand-crafted routines and record which have sustained field use and which have little or none.
- [ ] Record named downstream uses and known bug reports where available.
- [x] Replace the grouped assessment with per-file attribution/provenance evidence, explicit unknown deployment status, and a documented imported Nemesis source.
- [x] Bootstrap every provisional routine in the declared matrix with non-current-encoder vectors before using it for differential checks.
- [x] Add optimization-boundary cases for every enabled assembly configuration in the declared direct-decoder matrix (unroll levels 0..3, LUT/extreme choices, Saxman even/odd sources, and ComperX return modes).
- [x] Keep field-use evidence distinct from independently verified test evidence in reports and fixture manifests.

### Toolchain submodule

Add [flamewing/asl-releases](https://github.com/flamewing/asl-releases) as a pinned git submodule. It is the maintained ASL variant intended for these sources, supports both target architectures, uses CMake, and is licensed under GPL-2.0. Treat it as a separately executed build tool, not as a library linked into mdcomp.

The assembly sources are decoders, so the test build assembles decoder harnesses into binaries. A test then appends or loads the C++-generated compressed payload at the harness's exported payload location.

Checklist:

- [x] Add `asl-releases` below a documented third-party/submodule directory.
- [x] Pin an exact reviewed commit rather than following the default branch.
- [x] Build the required ASL host tools without installing them globally.
- [x] Determine the minimal ASL targets needed, including binary conversion such as `p2bin` if required.
- [x] Keep generated object, listing, symbol, and binary files in the build directory.
- [x] Audit source-specific include paths and stage a build-tree include layout where a decoder expects paths such as `_inc/`, without rewriting the distributed source for each test.
- [x] Make missing/uninitialized submodules produce an actionable CMake error.
- [x] Document `git submodule update --init --recursive`.
- [x] Record GPL-2.0 tool provenance without changing the license of mdcomp's own 0BSD assembly sources or their generated test payloads.

### MC68000 emulator

Use [kstenerud/Musashi](https://github.com/kstenerud/Musashi) as the initial MC68000 candidate. It is a mature portable C emulator with explicit 8-, 16-, and 32-bit memory callbacks and an execution API, and its permissive license is compatible with a test harness.

Before pinning it, complete a small integration spike that builds only the MC68000 core, supplies a project-owned `m68kconf.h`, executes a trivial ASL program, and returns through the proposed sentinel mechanism.

Checklist:

- [x] Add Musashi as a pinned git submodule after the integration spike passes.
- [x] Generate or build Musashi's opcode source as a CMake dependency.
- [x] Configure only the MC68000 features required by the decoder sources.
- [x] Implement big-endian, bounds-checked memory callbacks.
- [x] Support byte, word, and long accesses with explicit alignment checks.
- [x] Expose register initialization and inspection to the harness.
- [x] Stop on a sentinel return address, invalid access, exception, or instruction/cycle budget.
- [x] Report PC, registers, and recent memory accesses on failure.
- [x] Validate the emulator harness with a tiny hand-written copy routine before running a codec decoder.

### Z80 emulator

Use [superzazu/z80](https://github.com/superzazu/z80) as the initial Z80 candidate. It is a small C99 core under the MIT license, exposes memory and port callbacks plus single-instruction stepping, and reports passing both `zexdoc` and `zexall`. Its small API fits a deterministic 64 KiB decoder test machine without full-system emulation.

Before pinning it, complete an integration spike that builds the core with the project's warning settings, executes a trivial ASL Z80 program, and validates the sentinel and instruction-budget mechanisms.

Checklist:

- [x] Add `superzazu/z80` as a pinned git submodule after the integration spike passes.
- [x] Wrap its C99 source in a warning-isolated CMake target.
- [x] Implement a bounds-checked 64 KiB memory image.
- [x] Provide deterministic memory and inert port callbacks.
- [x] Expose register initialization and inspection to the harness.
- [x] Stop on a sentinel return address, invalid access, halt, or instruction/cycle budget.
- [x] Report PC, registers, and recent memory accesses on failure.
- [x] Validate the emulator harness with a tiny hand-written copy routine before running a codec decoder.

### Architecture-neutral decoder harness

Define one logical harness API over both emulator backends:

```cpp
struct asm_decoder_case {
    architecture cpu;
    binary_image decoder;
    address entry;
    address payload;
    register_setup registers;
    byte_span compressed;
    mutable_byte_span output;
    execution_budget budget;
};
```

Each assembly wrapper should:

1. select the correct processor and origin for ASL;
2. include the unmodified decoder source;
3. expose stable entry, payload, and completion symbols;
4. arrange a return to a sentinel address;
5. reserve or identify non-overlapping stack and output regions.

The runtime harness loads the assembled decoder image, attaches the compressed payload at the exported payload location, initializes the decoder's documented source/destination registers, executes it, and compares the exact output bytes. Keeping payload attachment at runtime avoids reassembling the decoder for every generated round-trip case.

Checklist:

- [x] Define architecture-neutral image, register, memory, result, and diagnostic types.
- [x] Generate per-decoder ASL wrappers without modifying the distributed assembly sources.
- [x] Export or parse entry, payload, completion, and other required symbol addresses.
- [x] Append or load each compressed payload at the declared payload address.
- [x] Poison output memory and add guard regions before execution.
- [x] Initialize every register on which a decoder's calling convention relies.
- [x] Detect reads beyond the attached compressed payload where the format promises an exact bound.
- [x] Detect writes outside the declared output region.
- [x] Enforce deterministic instruction or cycle budgets.
- [x] Compare exact output length and bytes.
- [x] Produce a compact failure dump containing the fixture, architecture, decoder, PC, registers, and access violation.

### Assembly test modes

For every assembly decoder:

1. **C++ encode plus assembly decode**

   ```text
   asm_decode(cpp_encode(uncompressed)) == uncompressed
   ```

2. **Known-answer assembly decode**

   ```text
   asm_decode(known_compressed) == known_uncompressed
   ```

The second mode must include vectors not generated by the current C++ encoder. Where both MC68000 and Z80 decoders exist, run the same compatible compressed fixture through both.

Passing mode 1 proves interoperability between the current encoder and assembly decoder, but they can still share a format mistake. Passing mode 2 qualifies the assembly routine only to the strength of the known-answer vector's provenance. Report both results together with the routine's deployment and verification metadata.

Initial direct-decoder inventory:

| Codec | MC68000 | Z80 |
| --- | --- | --- |
| Comper | `Comper.asm` | — |
| ComperX | `ComperX.asm` | — |
| Enigma | `Enigma.asm` | — |
| Nemesis | Not present in the current tree; locate or document as out of tree | — |
| Kosinski | `Kosinski.asm` | `Kosinski.a80` |
| Kosinski Plus | `KosinskiPlus.asm` | `KosinskiPlus.a80` |
| Rocket | `Rocket.asm` | — |
| Saxman | `Saxman.asm` | — |
| SnKRLE | `SNKRLE.asm` | — |

The MC68000 moduled queue sources access Mega Drive hardware state and are more than pure decoder routines. Test direct decoders first, then add a minimal hardware shim for the queue variants rather than pretending a CPU-only harness is sufficient.

Checklist:

- [x] Classify every direct decoder's provenance, authorship/design lineage, validation evidence, and explicitly unknown exact-revision field-use history.
- [x] Locate the original-derived Nemesis routine or document why it remains outside the shipped assembly inventory.
- [x] Bootstrap decoders with little or no field use before using their results to audit C++ encoders.
- [x] Add C++ encode plus assembly decode tests for every direct MC68000 decoder.
- [x] Add independent known-answer tests for every direct MC68000 decoder.
- [x] Add both test modes for the Kosinski Z80 decoder.
- [x] Add both test modes for the Kosinski Plus Z80 decoder.
- [x] Run shared Kosinski fixtures through both architectures.
- [x] Inventory the memory-mapped hardware used by the moduled queue sources.
- [x] Implement only the minimal Mega Drive hardware shim needed by those sources.
- [x] Add moduled Comper, ComperX, Kosinski, and Kosinski Plus assembly tests.

## Fixtures and Coverage Manifests

Keep small redistributable fixtures in the repository. Keep generated, large-corpus, and failure-reproduction data in the build tree.

Suggested layout:

```text
tests/
  asm/
    m68000/
    z80/
    wrappers/
  codecs/
  fixtures/
    <codec>/
      README.md
      *.compressed
      *.raw
  support/
```

Each codec's fixture descriptor should record:

- fixture name and format variant;
- compressed and uncompressed file paths;
- source and license;
- generator tool, version, command, options, and hashes where applicable;
- whether the compressed form is independent of mdcomp, shares mdcomp lineage, or was produced by the current implementation;
- whether it is independently specified, hand-authored, reference-generated, or a current-branch regression artifact;
- which assembly decoders consume it and each routine's verification classification;
- encoder edge types observed;
- decoder edge types present;
- boundary obligations covered;
- applicable C++, MC68000, Z80, and moduled test modes.

Checklist:

- [x] Use JSON manifests and generated C++/CMake checks without a heavyweight runtime parser.
- [x] Document provenance and limitations in the shared fixture directory README and per-fixture metadata.
- [ ] Reject fixtures whose redistribution terms are unknown.
- [x] Use synthetic and hand-authored data, without ROM assets.
- [x] Preserve deterministic source recipes/raw expectations for every retained reference-generated fixture.
- [x] Validate fixture checksums so accidental edits are obvious.
- [x] Report missing declared encoder/decoder/boundary obligations by codec.
- [x] Keep fixtures small enough for normal source control and fast CI.

## TDD Workflow for New Codecs

Before production code for a new codec is accepted:

1. write a normative token/edge manifest;
2. add independent decoder vectors for every understood token form;
3. add a failing decoder test;
4. implement the smallest decoder change that passes;
5. add encoder round-trip inputs and expected edge obligations;
6. add a failing encoder test;
7. implement encoding until the round-trip and edge obligations pass;
8. add assembly differential tests when a compatible assembly decoder exists;
9. add malformed-input and exact-buffer tests through the managed-buffer API.

Checklist:

- [x] Add the concrete test-first workflow to `tests/CONTRIBUTING.md`.
- [x] Link the codec implementation plan to fixture and edge-manifest gates.
- [x] Provide an adapter example and fixture skeleton in the contribution workflow.
- [x] Require variant-specific manifest obligations.
- [x] Require a regression fixture or generated case for each fix.

## CI and Reproducibility

Checklist:

- [x] Run C++ tests across the native compiler/platform CI matrix; all jobs pass at the qualified commit.
- [x] Run assembly tests on Linux, Windows, macOS, FreeBSD, and OmniOS; all native jobs pass at the qualified commit.
- [x] Run the Linux Clang/Ninja ASan/UBSan job for C++ codecs and emulator harness/cores; the remote job passes at the qualified commit.
- [x] Add an optional manual compiler line/branch coverage job, with a locally verified nonempty report.
- [x] Add a scheduled/manual deterministic randomized sweep; exhaustive legal-parameter sweeps remain future expansion.
- [x] Cache compiler outputs in Linux CI, including the pinned ASL host build; source retrieval remains the existing pinned submodule/import workflow. Remote cache hits still need observation.
- [x] Print configure-time dependency commit IDs in assembly-test diagnostics, fault artifacts, and runner output; source archives report unknown.
- [x] Make pseudo-random tests deterministic and reproducible by seed.
- [x] Bound emulator tests through CTest timeouts and internal instruction/cycle/output budgets.
- [x] Document focused codec, fixture, and architecture commands in the contribution workflow.

## Milestone Checklist

### 0. Framework skeleton

- [x] Add CTest and Catch2.
- [x] Create the common C++ codec test adapter.
- [x] Add one round-trip and one known-answer smoke test.
- [x] Establish fixture provenance conventions.
- [x] Establish reference-tool pinning and shared-lineage classifications.

### 1. Existing C++ regression baseline

- [x] Add round-trip tests for every working basic codec.
- [x] Add round-trip tests for every working moduled codec.
- [x] Add at least one independent known-answer vector per decoder.
- [x] Generate the qualified synthetic reference corpus and audit every working encoder and current public library option, with the qualifications in the baseline review.
- [x] Complete the initial wire-form and semantic-boundary manifests; exhaustive legal-parameter matrices remain a separate follow-up.
- [x] Reach 100% of the initial manifest’s declared encoder, decoder, and boundary obligations (50/51/44).

### 1a. Buffer-migration constexpr checks

- [ ] Add the fixed-storage LZSS adaptor inverse harness once checked memory cursors are available.
- [ ] Make all encoder-supported adaptor edge forms pass their compile-time semantic inverse and `output_edge` equivalence assertions.
- [ ] Run the broader runtime form, parameter, and position matrix through CTest.

### 2. Assembly toolchain and emulator spikes

- [x] Integrate and pin `asl-releases`.
- [x] Validate Musashi and pin its submodule commit.
- [x] Validate `superzazu/z80` and pin its submodule commit.
- [x] Assemble and execute one trivial program on each emulator.

### 3. Direct assembly decoders

- [x] Add reusable MC68000 and Z80 harnesses.
- [x] Record the direct-source provenance, explicit deployment status, verification, and configuration inventory. Named downstream deployment evidence remains unknown and is not inferred from emulator tests.
- [x] Bootstrap every provisional or previously unused direct routine in the declared configuration matrix with non-current-encoder vectors.
- [x] Add C++-encode/assembly-decode tests.
- [x] Add independent known-answer assembly tests.
- [x] Cover every direct decoder in the inventory (defaults and the declared direct optimization matrix).

### 4. Moduled assembly decoders

- [x] Document the required Mega Drive hardware interactions.
- [x] Add the minimal deterministic hardware shim.
- [x] Test every shipped moduled assembly decoder (the two DMA address ABIs and representative interrupt/FIFO/module boundaries).

### 5. Blocking gate

- [x] Run the full local baseline suite on the current pre-refactor code across GCC, Clang, MSVC, and Linux ASan/UBSan.
- [x] Complete the initial reference/option/wire audit with explicit unavailable-oracle and non-exhaustive-parameter qualifications.
- [x] Record known reference failures and remaining limitations explicitly; do not silently bless them.
- [x] Enable the suite in CI and observe passing native jobs across the configured matrix.
- [x] Observe passing remote CI jobs, including both macOS architectures, at `1d9f210`; see the [qualification record](../.github/CI.md#baseline-gate-closed).
- [x] Confirm the fixes for earlier platform failures with successful remote runs; retain the failure history as diagnostic evidence.
- [x] Mark the buffer refactor unblocked.
- [x] Satisfy the testing-framework prerequisite for codec implementation; its remaining buffer prerequisites are tracked in the codec and buffer plans.

## Completion Criteria

The initial stream-based prerequisite is complete: the following criteria are satisfied for the declared corpus and configuration matrix. Open migration and maintenance tasks are tracked separately below and in their owning plans.

- every working existing C++ codec has round-trip and independent known-answer coverage;
- every current encoder has been audited against deterministic synthetic reference fixtures and applicable assembly decoders;
- every declared encoder and decoder edge type is exercised;
- legacy output-capacity and representable-header regressions exist; checked-memory fixed-buffer and structured malformed-input tests must accompany the buffer refactor;
- every shipped direct MC68000 and Z80 decoder has recorded provenance and validation evidence and runs under an emulator in both required test modes;
- every previously unused or provisional assembly routine is bootstrapped with vectors not generated by the current C++ encoder before it is used as an oracle;
- moduled assembly decoders either pass under the minimal hardware shim or have a separately approved, explicit deferral;
- the suite runs through CTest in CI with deterministic inputs and bounded execution;
- fixture and third-party dependency provenance is documented.

## Queued upstream reports

- [ ] File the MSVC 19.44 x64 `/O2` miscompilation with Microsoft later. Use the [28-line standalone reproducer, instruction-level diagnosis, compiler matrix, and tested workaround](../tests/references/musashi-msvc/README.md). Recheck it with the newest available MSVC before filing, preserve the failing 19.44 evidence, and distinguish this compiler defect from Musashi's separate portability concerns. Keep the generator-only `/Od` workaround until a compiler fix or reviewed upstream workaround is adopted. The earlier attempt to notify Musashi was rejected by the GitHub integration with HTTP 403; no report has been posted by this session.

## Follow-up scope and settled choices

Catch2 v3 and CTest are the implemented framework. Test dependencies live under `tests/third_party`; JSON manifests and separate test-owned wire interpreters provide semantic coverage. Native CI jobs run assembly tests on each applicable push, while stress is scheduled/manual and compiler coverage is manual. Compiler coverage remains diagnostic, with no percentage threshold replacing semantic obligations.

Open work is scoped as follows:

- **Buffer migration:** stream/buffer equivalence, checked-memory malformed-input and fixed-buffer safety, prepare/commit and alignment contracts, owned/mapped resizing, and constexpr LZSS inverse checks. These must be implemented with the corresponding buffer facilities.
- **Documentation:** reusable C++, C, and CLI example compile/run hooks, coordinated with the documentation plan.
- **Framework maintenance:** automatic failure shrinking and automated rejection of fixtures with unknown redistribution terms. Existing fixture provenance and hash checks remain required.
- **Further qualification:** exhaustive legal-parameter sweeps, named downstream deployment evidence, and real-hardware checks. These are outside the completed initial declared baseline.
- **Upstream reporting:** the queued MSVC compiler report above remains open.

## Historical follow-ups

The following checkpoints preserve the original test counts and pending work at the time. Their gate statements are superseded by the [remote qualification record](../.github/CI.md#baseline-gate-closed).

### Headerless Saxman checkpoint

The headerless Saxman follow-up now qualifies `SaxDec2` with LUT on/off and even/odd source addresses. D6 receives an explicitly optional unsigned 16-bit body length, so zero remains a valid body rather than an unspecified argument. Known-answer, external, encoder, containment, and CLI checks pass on GCC, Clang, and MSVC; the direct audit now records 4,067 checks across 52 images. Complete semantic edge inventories and deployment research remain open.

### Wire-observer checkpoint

The separate test-owned C++ interpreters now reconstruct all ten basic formats from emitted wire bytes. All 50 declared encoder forms, 50 decoder forms, and 43 selected boundary obligations pass, with validated witness names in TSV reports and the committed [edge audit](../tests/references/edge-audit.json). Six new hand-constructed fixtures bring the manifest to 94 entries and the direct assembly audit to 4,124 checks across 52 images. These observers exposed LZSS discarding supplemental matches and LZKN1 packed literals using the wrong source origin and window-limited lengths; all are fixed with regression coverage. Fresh frozen-master and published-binary matrices each pass 160 cases; eight LZKN1 encodings become smaller. The offline suite now has 115 cases, or 123 with assembly, and 124 with the optional binary comparison. Exhaustive parameter combinations, remaining public-option/reference-module audits, and structured malformed-input contracts remain open.

### Module wire and reference-body follow-up

Independent wire observers now validate all eight current module encoders across empty, exact, partial, and multiple-module sizes and padding alignments 1, 3, 16, and 32. Every module is decoded from fresh observer state, and inter-module padding is checked relative to the payload origin. Saved external basic encodings also qualify short-final-module C++ paths; applicable Comper/Kosinski/Plus bodies add 32 assembly queue checks. This is explicitly test-owned module framing, not independent external module encoding. The module audit now records 1,144 cases, 2,392 interrupts, and 1,438 transfers. All 125 tests pass with GCC, Clang, and Linux ASan/UBSan; MSVC passes 126 including its binary comparison.

The per-source [assembly inventory](../tests/references/assembly-inventory.json) now distinguishes header attribution, maintainer evidence, edited original-derived routines, and imported game-disassembly provenance. Audit generation rejects an unclassified staged source. Exact shipped-revision deployment histories remain unknown; this inventory records that limitation rather than asserting no field use or borrowing game deployment claims for optimized replacements. Dependency commit IDs are now included in test startup, machine fault diagnostics, and runner JSON/human output.

The installed-package check exposed and fixed missing installed CMake exports and transitive Boost header metadata. The package configuration now works from both the build tree and an installation. Fresh installed consumers pass with all four local configurations; the full totals are 126 tests, or 127 with the optional published-binary comparison.

The optional stress sweep adds 2,560 deterministic encode/decode/independent-observer comparisons across four seeds and all ten codecs. It passes on GCC, Clang, MSVC, and Linux ASan/UBSan and is enabled for scheduled/manual Clang/Ninja CI. CI now rejects empty test selections and caches compilation through ccache, including the pinned ASL host tools. The [contribution workflow](../tests/CONTRIBUTING.md) records TDD gates and focused commands. Exhaustive parameter sweeps, optional compiler line/branch coverage, complete external full-module generation, and remote CI observation remain explicit follow-ups.

### Full reference-module checkpoint

The external module corpus now retains 24 qualified 4,096-byte/full and 64-byte/tail bodies across six reference-codec families, with executable/source pins, recipes, transformations, and hashes. C++ tests check 48 canonical two-full-module-plus-tail archive combinations, and applicable bodies add 212 direct assembly checks and 24 queue executions with/without periodic interrupts. Audits now record 4,336 direct checks and 1,168 moduled checks, with 3,000 IRQs and 1,510 transfers. The current 128-case baseline plus the optional stress case passes locally; MSVC adds the passing 160-case binary comparison. The padding option audit also fixed encode/decode disagreement for unrepresentable values. ClownLZSS long repeated full-block encodes exceeded the declared reference budget; these timeouts are retained without treating them as format defects. Original KENS limitations remain visible. No independent external encoder is claimed for ComperX or LZKN1.

The accepted ComperX `0x80` one-word/end form exposed another C++ decoder defect: it copied the word but continued into trailing input. Separate ordinary and RLE fixtures pass under both assembly return conventions; C++ decoding now terminates at the same bound. This raises the hand-authored set to 96 fixtures and the edge obligations to 50 encoder, 51 decoder, and 44 selected boundary forms. The direct audit records 4,340 checks; decoder-only aliases remain separate from encoder selection.

### Local baseline review

The [reviewed baseline](../tests/references/baseline.md) records the final local compiler matrix, encoder/oracle coverage, source and fixture qualifications, known external failures, and deferred dependencies. All 134 cases pass on GCC, Clang, and Linux ASan/UBSan; MSVC passes 135 with its published-binary comparison. A fresh frozen-master comparison passes 160 cases with no size regressions. Header-limit/output-capacity tests fixed unrepresentable wire fields, silent partial transfers, and Enigma source-position/odd-word handling. Installed static/shared consumers exposed and fixed MSVC DLL export, import-library installation, and filename-collision defects. Optional compiler coverage is now configured and locally measured. Remote CI confirmation remains required before lifting the refactor gate; buffer-dependent tests are explicitly migration-stage work.

### CI and release modernization

The [CI/release configuration](../.github/CI.md) now follows ASL's platform and publishing model. Native CI adds ARM64 Linux, Intel/Apple Silicon macOS, 32-bit MinGW/UCRT64, current/VS2022 MSVC Debug/Release, FreeBSD, and OmniOS. Android is a cross-build check; Emscripten builds static libraries and runs all ten CLI codecs through Node. Snapshot and stable-release workflows share eight required native package targets and optional Android, with artifact provenance, complete-set/checksum gates, owned draft recovery/cleanup, and pinned actions. README badges cover the workflows and package documentation. Local qualification includes the 134-case Windows baseline, WebAssembly CLI round trips, Linux/Windows package smoke checks, offline release/package tests, and actionlint/ShellCheck. Newly configured remote targets and publication remain unobserved; the baseline gate stays blocked pending their qualification.
