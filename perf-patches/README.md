# sjsonnet Performance Patches (`p0-utf8-passthrough`)

Base commit: `a29da84e5c2715515c4df781539409530a4c2c4d` (`databricks/sjsonnet` master)

## Verified Patch Series (`0001`–`0008`)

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
   - Native `jdk17_suite/hash.jsonnet`: `14.541 → 11.428 ms` (`-21.4%`, latest full suite `9.914 ms` vs R4 `14.086 ms`, `-29.6%`).
8. `0008-perf-parser-add-direct-fast-path-for-non-negative-in.patch` (`f345572`)
   - Add `tryParseIntArray` fast path in `Parser.arr` for non-negative ASCII integer array literals.
   - JVM JMH 1.37 `member.jsonnet`: `0.999 → 0.099 ms/op` (`-90.1%`, `10.1x`).
   - Native: `member.jsonnet` `-49.9%` (`6.651 → 3.332 ms`), `base64_byte_array.jsonnet` `-48.9%` (`7.037 → 3.596 ms`), `setInter.jsonnet` `-27.1%` (`4.746 → 3.458 ms`), `setDiff.jsonnet` `-27.3%` (`4.930 → 3.584 ms`), `setUnion.jsonnet` `-24.5%` (`5.547 → 4.187 ms`).

## Apply

```bash
git checkout -b p0-utf8-passthrough a29da84e5c2715515c4df781539409530a4c2c4d
git am perf-patches/000*.patch
```

## Full 51-Case Native Benchmark (`f345572` vs `jrsonnet v0.5.0-pre98`)

- Parity: `51/51` byte-identical (excl. `cpp_suite/bench.07.jsonnet` which hits stack overflow in `jrsonnet`).
- Startup (`-e 1`): `sjsonnet` `3.074 ms` (`1,023 MF`, `10,708 KB`) vs `jrsonnet` `0.450 ms` (`108 MF`, `2,084 KB`).
- Total: `24W / 27L` (only `2` real runtime losses left: `jdk17_suite/hash.jsonnet` and `cpp_suite/large_string_template.jsonnet`; all other 25 losses are startup-floor dominated).
