# sjsonnet Performance Patches Backup (`p0-utf8-passthrough`)

Base commit: `a29da84e5c2715515c4df781539409530a4c2c4d`

All patches are verified with dual-end benchmarking (**JMH 1.37** and **Scala Native `0.5.14-SNAPSHOT` ReleaseFast / LTO.None / Immix**) and byte-identical parity checks. Commit messages include detailed before/after benchmark numbers.

| Patch | Commit | Summary |
|---|---|---|
| `0001` | `d5d6ba8` | `perf(evaluator): use nested match for polymorphic comparison ops to avoid Tuple2 allocation` |
| `0002` | `7ad8254` | `perf(evaluator): eliminate Tuple2 allocation in OP_+ fast path with outlined slowPlus` |
| `0003` | `2ae768d` | `perf(val): split cold fields out of Val.Obj into lazily-allocated Obj.Cold` |
| `0004` | `8155704` | `perf(renderer): fast-path -0.0 check in RenderUtils.renderDouble and isExactLongDouble` |
| `0005` | `16d5906` | `perf(stdlib): specialize std.get and eliminate double lookup via Val.Obj.valueOrNull` |
| `0006` | `3d05c68` | `perf(stdlib): cache the 7 Val.Str return values in std.type` |
| `0007` | `c920dc9` | `perf(native): use direct utf8Bytes encoder in Platform.computeHash` |
| `0008` | `f345572` | `perf(parser): add direct fast path for non-negative integer array literals` |
| `0009` | `f61a87c` | `perf(renderer): single-pass UTF-8 escaping in BaseByteRenderer.appendEscapedStringBytes` |
| `0010` | `95ccf94` | `perf(native): switch Platform.utf8Bytes to single-pass with inline surrogate math` |
| `0011` | `9dcb167` | `perf(format): specialize 2/3-arg positional format via PartialApplyFmt2/3` (`realistic1` JMH `-16.5%`, Native `-11.4%`; `realistic2` Native `-1.0%`, `-129 MF`, `-588 KB`) |
| `0012` | `02f8a39` | `perf(evaluator): relax TwoForCompArr to non-immediate bodies using extendSimple` (`2for_lazy_local_r` Native `-89.6%`, `-84.7% MF`, `-72.7% RSS`; JMH `0.198 ms/op`) |
| `0013` | `c6076d1` | `perf(val): add bounded ConcatView depth and O(1) ConcatView.reversed` (`concat_rev_idx` Native `-84.2%`, `-79.1% MF`, `-59.7% RSS`; `concat_chain_d2` `-63.2%`) |
| `0014` | `a1bc947` | `perf(evaluator): share inline object key arrays via MemberList._cachedInlineKeys` (`micro_obj_50k_5f` Native `-10.1%`, `-852 MF`, `-3408 KB`; `realistic2` `-3.3%`, `-652 MF`, `-2684 KB`; `bench.02` JMH `-2.4%`) |

### Skipped / Reverted
- `v59` standalone `Format.scala` (`allSimplePositionalString` with `new Array[String](specCount)`): reverted and skipped because JMH was flat (`2.934 -> 2.946 ms/op`) and Native was mixed (`realistic1 -4.0%`, `micro_pos_fmt_1001 +1.8%`, `realistic2 +1.2%`). Exact-length `StringBuilder` without temporary array allocation is already included inside `0011` (`PartialApplyFmt2/3`).

### Full 51-Case Native Comparison (`a1bc947` vs `jrsonnet v0.5.0-pre98`)
- Startup (`-e 1`, reps=15): SN `3.488 ms (1021 MF, 10700 KB)` vs JR `0.497 ms (108 MF, 2084 KB)`
- Comparable cases: `51` (excluding `cpp_suite/bench.07.jsonnet` which overflows stack in `jrsonnet`)
- Result: `24W / 27L` (parity vs `95ccf94`: `51/51` byte-identical; `go_suite/manifestTomlEx.jsonnet` has a pre-existing leading `\n\n` difference vs `jrsonnet` already present at `95ccf94`)
