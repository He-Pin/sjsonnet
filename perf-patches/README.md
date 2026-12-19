# sjsonnet Performance Patches (`p0-utf8-passthrough`)

Base commit: `a29da84e5c2715515c4df781539409530a4c2c4d`
HEAD: `0fb633d`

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
| 0016 | `53399e6` | `0016-lazy-gzip-only.patch`: keeps `scala-native-crypto::0.4.0` for cross-platform hash support; `LazyGzip.scala` (Linux-only `dlopen("libz.so.1", RTLD_LAZY)`). |
| 0017 | `0fb633d` | perf(platform): cache per-thread MessageDigest via ThreadLocal in computeHash (`hash.jsonnet` JMH `-9.0%`, Native `-37.9%` / `-1056 MF` / `-2236 KB RSS`). |

## Apply

```bash
git am perf-patches/0001-*.patch perf-patches/0002-*.patch perf-patches/0003-*.patch \
  perf-patches/0004-*.patch perf-patches/0005-*.patch perf-patches/0006-*.patch \
  perf-patches/0007-*.patch perf-patches/0008-*.patch perf-patches/0009-*.patch \
  perf-patches/0010-*.patch perf-patches/0011-*.patch perf-patches/0012-*.patch \
  perf-patches/0013-*.patch perf-patches/0014-*.patch
git apply perf-patches/0016-lazy-gzip-only.patch
git am perf-patches/0017-perf-platform-cache-per-thread-MessageDigest-via-Thr.patch
```

## Round 7 Benchmarks (`scala-native d9d6944f`, `ReleaseFast`, `LTO.None`, `Immix`)

- `DT_NEEDED`: `[libm.so.6, libcrypto.so.3, libc.so.6]` (3,095 classes / 12,915 methods)
- Baseline `53399e6`: `-e 1` `3.917 ms | 1,513 MF | 11,220 KB`, full 51-case `19W / 32L` (note: `d9d6944f` introduced ~`+490 MF` startup and `+45 ms` on `json_import_merge`/`json_import_object_has` vs earlier snapshot)
- After `0017` (`0fb633d`):
  - `jdk17_suite/hash.jsonnet`: JMH `3.857 -> 3.510 ms/op` (`-9.0%`), Native `15.758 -> 9.786 ms` (`-37.9%`, `-1,056 MF`, `-2,236 KB RSS`)
  - Full 51-case: `18W / 33L` (`51/51` byte-identical parity vs `a1bc947`); `hash.jsonnet` net gap vs `jrsonnet` cut from `+10.82 ms` to `+4.55 ms`.
