# sjsonnet Performance Patches (`p0-utf8-passthrough`)

Base commit: `a29da84e5c2715515c4df781539409530a4c2c4d`
HEAD: `53399e6`

## Patch Series

| # | Commit | Subject |
|---|---|---|
| 0001 | `d5d6ba8` | perf(evaluator): use nested match for polymorphic comparison ops to avoid Tuple2 allocation |
| 0002 | `7ad8254` | perf(evaluator): eliminate Tuple2 allocation in OP_+ fast path with outlined slowPlus |
| 0003 | `2ae768d` | perf(val): split cold fields out of Val.Obj into lazily-allocated Obj.Cold |
| 0004 | `8155704` | perf(renderer): fast-path -0.0 check in RenderUtils.renderDouble and isExactLongDouble |
| 0005 | `16d5906` | perf(stdlib): specialize std.get and eliminate double lookup via Val.Obj.valueOrNull |
| 0006 | `3d05c68` | perf(stdlib): cache the 7 Val.Str return values in std.type |
| 0007 | `c920dc9` | perf(native): use direct utf8Bytes encoder in Platform.computeHash |
| 0008 | `f345572` | perf(parser): add direct fast path for non-negative integer array literals |
| 0009 | `f61a87c` | perf(renderer): single-pass UTF-8 escaping in BaseByteRenderer.appendEscapedStringBytes |
| 0010 | `95ccf94` | perf(native): switch Platform.utf8Bytes to single-pass with inline surrogate math |
| 0011 | `9dcb167` | perf(format): specialize 2/3-arg positional format via PartialApplyFmt2/3 |
| 0012 | `02f8a39` | perf(evaluator): relax TwoForCompArr to non-immediate bodies using extendSimple |
| 0013 | `c6076d1` | perf(val): add bounded ConcatView depth and O(1) ConcatView.reversed |
| 0014 | `a1bc947` | perf(evaluator): share inline object key arrays via MemberList._cachedInlineKeys |
| 0016 | `53399e6` | `0016-lazy-gzip-only.patch`: net diff `a1bc947..53399e6`. Keeps `scala-native-crypto::0.4.0` (`java.security.MessageDigest`) for cross-platform hash support (both `PureCrypto` and `LazyCrypto` reverted). Keeps `LazyGzip.scala` (Linux-only `dlfcn.dlopen("libz.so.1", RTLD_LAZY)`); consider Linux-gating or reverting to `GZIPOutputStream` if cross-platform packaging is needed. |

## Apply

```bash
git am perf-patches/0001-*.patch perf-patches/0002-*.patch perf-patches/0003-*.patch \
  perf-patches/0004-*.patch perf-patches/0005-*.patch perf-patches/0006-*.patch \
  perf-patches/0007-*.patch perf-patches/0008-*.patch perf-patches/0009-*.patch \
  perf-patches/0010-*.patch perf-patches/0011-*.patch perf-patches/0012-*.patch \
  perf-patches/0013-*.patch perf-patches/0014-*.patch
git apply perf-patches/0016-lazy-gzip-only.patch
```

## Notes

- `sjsonnet.native.3_3_9.compile` passes cleanly at `53399e6`.
- Local `scala-native 0.5.14-SNAPSHOT` (`ReleaseFast`, `LTO.None`, `immix`, `LLVM_BIN=/usr/lib/llvm-16/bin`) hits an `ArrayIndexOutOfBoundsException` at `scala.scalanative.interflow.Eval.eval(Eval.scala:313)` when linking `scala-native-crypto` together with `LazyGzip.scala`.
- Previous `a1bc947` (`scala-native-crypto` + `libz`) reference numbers on this machine: `-e 1` `3.180 ms | 1,023 MF | 10,668 KB`, `jdk17_suite/hash.jsonnet` `10.106 ms | 2,150 MF | 14,580 KB`.
