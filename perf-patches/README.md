# sjsonnet performance patch backup (base: `databricks/sjsonnet@a29da84`)

Verified dual-end optimization patches from local branch `p0-utf8-passthrough`.
All patches passed JDK 17 JMH 1.37 (`RegressionBenchmark.main`) and Scala Native (`posix_spawn` + `wait4`, `ReleaseFast`, `LTO.None`, Immix, stacked `0.5.14-SNAPSHOT`).

## Commits

| Patch | Local SHA | Summary |
| --- | --- | --- |
| `0001-perf-evaluator-use-nested-match-for-polymorphic-comp.patch` | `d5d6ba8` | Use nested match for polymorphic comparison ops (`<`, `>`, `<=`, `>=`) to avoid `Tuple2` allocation |
| `0002-perf-evaluator-eliminate-Tuple2-allocation-in-OP_-fa.patch` | `7ad8254` | Eliminate `Tuple2` allocation in `OP_+` fast path with outlined `slowPlus` |
| `0003-perf-val-split-cold-fields-out-of-Val.Obj-into-lazil.patch` | `2ae768d` | Split 6 cold fields out of `Val.Obj` into lazily-allocated `Obj.Cold` (-40B/obj Native, -20B/obj JVM) |

## Apply locally & open fork PR

```bash
git fetch origin master backup/perf-patches
git checkout -B p0-utf8-passthrough origin/master
git show origin/backup/perf-patches:perf-patches/0001-perf-evaluator-use-nested-match-for-polymorphic-comp.patch | git am
git show origin/backup/perf-patches:perf-patches/0002-perf-evaluator-eliminate-Tuple2-allocation-in-OP_-fa.patch | git am
git show origin/backup/perf-patches:perf-patches/0003-perf-val-split-cold-fields-out-of-Val.Obj-into-lazil.patch | git am
git push origin p0-utf8-passthrough
```

## Key verified wins (cumulative through `2ae768d`)
- **JDK 17 JMH 1.37**: `bench.02` `43.083 -> 36.031 ms/op` (-16.4%), `bench.03` `10.407 -> 9.878 ms/op` (-5.1%), `reverse` `8.473 -> 7.834 ms/op` (-7.5%), `comparison2` `110.651 -> 104.428 ms/op` (-5.6%), `member` `0.954 -> 0.923 ms/op` (-3.2%).
- **Scala Native (`ReleaseFast`, `LTO.None`, Immix) vs `jrsonnet v0.5.0-pre98`**: **9W / 2L** on 11 core benchmarks; `bench.02` `79.768 / 5,222 MF / 27.4 MB -> 69.935 / 3,040 MF / 18.8 MB`; `realistic2` `188.826 / 27,264 MF / 115.9 MB -> 178.225 / 26,142 MF / 111.5 MB`.
