# sjsonnet Performance Patches (`p0-utf8-passthrough`)

Base commit: `a29da84e5c2715515c4df781539409530a4c2c4d` (`databricks/sjsonnet` master)

## Verified Patch Series (`0001`–`0010`)

1. `0001-perf-evaluator-use-nested-match-for-polymorphic-comp.patch` (`d5d6ba8`)
   - Nested match in polymorphic comparison ops to avoid `Tuple2` allocation.
2. `0002-perf-evaluator-eliminate-Tuple2-allocation-in-OP_-fa.patch` (`7ad8254`)
   - Eliminate `Tuple2` allocation in `OP_+` fast path with outlined `slowPlus`.
3. `0003-perf-val-split-cold-fields-out-of-Val.Obj-into-lazil.patch` (`2ae768d`)
   - Split cold fields out of `Val.Obj` into lazily-allocated `Obj.Cold`.
4. `0004-perf-renderer-fast-path-0.0-check-in-RenderUtils.ren.patch` (`8155704`)
   - Fast-path `-0.0` check in `RenderUtils.renderDouble` and `isExactLongDouble`.
5. `0005-perf-stdlib-specialize-std.get-and-eliminate-double-.patch` (`16d5906`)
   - Specialize `std.get` (`Builtin2`/`Builtin3`) and eliminate double lookup via `Val.Obj.valueOrNull`.
   - Native `micro_std_get`: `28.681 → 24.823 ms` (`-13.5%`, `-1,086 MinFlt`, `-4.4 MB RSS`); `12/12` directed tests exact match.
6. `0006-perf-stdlib-cache-the-7-Val.Str-return-values-in-std.patch` (`3d05c68`)
   - Cache the 7 common `Val.Str` return values in `std.type`.
   - Native `micro_std_type_eager`: `25.601 → 24.843 ms` (`-3.0%`); `2/2` directed tests exact match.
7. `0007-perf-native-use-direct-utf8Bytes-encoder-in-Platform.patch` (`c920dc9`)
   - Use direct two-pass `utf8Bytes` encoder in Native `Platform.computeHash` bypassing slow `CharsetEncoder`.
   - Native `jdk17_suite/hash.jsonnet`: `14.541 → 11.428 ms` (`-21.4%`).
8. `0008-perf-parser-add-direct-fast-path-for-non-negative-in.patch` (`f345572`)
   - Add `tryParseIntArray` fast path in `Parser.arr` for non-negative ASCII integer array literals.
   - JVM JMH 1.37 `member.jsonnet`: `0.999 → 0.099 ms/op` (`-90.1%`, `10.1x`).
   - Native: `member.jsonnet` `-49.9%`, `base64_byte_array.jsonnet` `-48.9%`, `setInter.jsonnet` `-27.1%`, `setDiff.jsonnet` `-27.3%`, `setUnion.jsonnet` `-24.5%`.
9. `0009-perf-renderer-single-pass-UTF-8-escaping-in-BaseByte.patch` (`f61a87c`)
   - Single-pass UTF-8 escaping directly into `elemBuilder.arr` in `BaseByteRenderer.appendEscapedStringBytes`, eliminating per-line `subSequence().toString().getBytes(UTF_8)` allocations.
   - Native `cpp_suite/large_string_template.jsonnet`: `8.692 → 7.851 ms` (`-9.7%`, `-504 MinFlt`, `-2.0 MB RSS`); full suite `7.667 ms` (vs R5 `9.387 ms`, `-18.3%`); JVM JMH `2.140 ± 0.990 ms/op`.
10. `0010-perf-native-switch-Platform.utf8Bytes-to-single-pass.patch` (`95ccf94`)
    - Switch Native `Platform.utf8Bytes` to single-pass over `toCharArray` with inline surrogate math (no `Character.*` calls).
    - Native `jdk17_suite/hash.jsonnet`: `10.546 → 9.988 ms` (`-5.3%`, latest full suite `9.715 ms`, `-31.0%` cumulative vs R4 `14.086 ms`).

## Apply

```bash
git checkout -b p0-utf8-passthrough a29da84e5c2715515c4df781539409530a4c2c4d
git am perf-patches/00*.patch
```

## Full 51-Case Native Benchmark (`95ccf94` vs `jrsonnet v0.5.0-pre98`)

- Parity: `51/51` byte-identical (excl. `cpp_suite/bench.07.jsonnet` which hits stack overflow in `jrsonnet`).
- Startup (`-e 1`): `sjsonnet` `3.039 ms` (`1,023 MF`, `10,676 KB`) vs `jrsonnet` `0.473 ms` (`108 MF`, `2,084 KB`).
- Total: `25W / 26L` (improved from `24W / 27L`).
