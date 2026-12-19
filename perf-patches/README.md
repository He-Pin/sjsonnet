# sjsonnet Performance Patches (`p0-utf8-passthrough`)

Base commit: `a29da84e5c2715515c4df781539409530a4c2c4d`
HEAD: `4449095`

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
| 0015–0017 | `4449095` | `0015-0017-combined-lazy-crypto-gzip.patch`: drop `libcrypto.so.3` & `libz.so.1` from `DT_NEEDED` via `LazyCrypto.scala` (OpenSSL `EVP_Digest` via `dlopen`) + `LazyGzip.scala` (zlib via `dlopen`). Zero hand-written crypto (`PureCrypto.scala` from intermediate `abd5a4c` is completely removed). |

## Apply

```bash
git am perf-patches/0001-*.patch perf-patches/0002-*.patch perf-patches/0003-*.patch \
  perf-patches/0004-*.patch perf-patches/0005-*.patch perf-patches/0006-*.patch \
  perf-patches/0007-*.patch perf-patches/0008-*.patch perf-patches/0009-*.patch \
  perf-patches/0010-*.patch perf-patches/0011-*.patch perf-patches/0012-*.patch \
  perf-patches/0013-*.patch perf-patches/0014-*.patch
git apply perf-patches/0015-0017-combined-lazy-crypto-gzip.patch
```

## Latest Scala Native Benchmarks (`4449095`, ReleaseFast, LTO.None, Immix, median of 15)

- `DT_NEEDED`: `[libm.so.6, libc.so.6]` (multithreading OFF, 2,975 classes / 12,443 methods)
- `-e 1` startup (same-run):
  - `a1bc947` (`scala-native-crypto` + `libz`): `3.180 ms | 1,023 MF | 10,668 KB`
  - `1ed1864` (`PureCrypto` + `LazyGzip`): `2.259 ms | 676 MF | 9,408 KB`
  - `4449095` (`LazyCrypto` + `LazyGzip`): `2.269 ms | 673 MF | 9,392 KB` (`-28.6%` vs `a1bc947`)
  - `jrsonnet v0.5.0-pre98`: `0.420 ms | 108 MF | 2,084 KB`
- `jdk17_suite/hash.jsonnet` (same-run):
  - `1ed1864` (`PureCrypto`): `15.793 ms | 1,548 MF | 12,944 KB`
  - `a1bc947` (`scala-native-crypto`): `10.106 ms | 2,150 MF | 14,580 KB`
  - `4449095` (`LazyCrypto` `EVP_Digest`): `9.231 ms | 2,079 MF | 13,672 KB` (`-41.5%` vs `PureCrypto`, `-8.7%` vs `a1bc947`)
  - `jrsonnet v0.5.0-pre98`: `2.810 ms | 188 MF | 2,596 KB`
- Full 51-case benchmark vs `jrsonnet v0.5.0-pre98`: **`26W / 25L`** (`51/51` byte-identical parity vs `a1bc947`, `80/80` parity vs OpenSSL `hashlib`).
