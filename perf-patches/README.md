# sjsonnet performance patch backup (base: `databricks/sjsonnet@a29da84`)

Verified dual-end optimization patches from local branch `p0-utf8-passthrough`.
All patches passed JDK 17 JMH 1.37 (`RegressionBenchmark.main`) and Scala Native (`posix_spawn` + `wait4`, `ReleaseFast`, `LTO.None`, Immix, stacked `0.5.14-SNAPSHOT`).

## Commits

| Patch | Local SHA | Summary |
| --- | --- | --- |
| `0001-perf-evaluator-use-nested-match-for-polymorphic-comp.patch` | `d5d6ba8` | Use nested match for polymorphic comparison ops (`<`, `>`, `<=`, `>=`) to avoid `Tuple2` allocation |
| `0002-perf-evaluator-eliminate-Tuple2-allocation-in-OP_-fa.patch` | `7ad8254` | Eliminate `Tuple2` allocation in `OP_+` fast path with outlined `slowPlus` |
| `0003-perf-val-split-cold-fields-out-of-Val.Obj-into-lazil.patch` | `2ae768d` | Split 6 cold fields out of `Val.Obj` into lazily-allocated `Obj.Cold` (-40B/obj Native, -20B/obj JVM) |
| `0004-perf-renderer-fast-path-0.0-check-in-RenderUtils.ren.patch` | `8155704` | Fast-path `-0.0` check in `RenderUtils.renderDouble` and `isExactLongDouble` |

## Apply locally & open fork PR

```bash
git fetch origin master backup/perf-patches
git checkout -B p0-utf8-passthrough origin/master
for p in \
  0001-perf-evaluator-use-nested-match-for-polymorphic-comp.patch \
  0002-perf-evaluator-eliminate-Tuple2-allocation-in-OP_-fa.patch \
  0003-perf-val-split-cold-fields-out-of-Val.Obj-into-lazil.patch \
  0004-perf-renderer-fast-path-0.0-check-in-RenderUtils.ren.patch
do
  git show origin/backup/perf-patches:perf-patches/$p | git am
done
git push origin p0-utf8-passthrough
```

## Key verified wins (cumulative `a29da84 -> 8155704`)
- **JDK 17 JMH 1.37**: `bench.02` `43.083 -> 33.404 ms/op` (-22.5%), `realistic1` `2.819 -> 2.767 ms/op` (-1.8%), `reverse` `8.473 -> 8.459 ms/op` (-0.2%), `member` `0.954 -> 0.954 ms/op`.
- **Scala Native (`ReleaseFast`, `LTO.None`, Immix) vs `jrsonnet v0.5.0-pre98`**: **9W / 2L** on 11 core benchmarks; `bench.02` `79.768 / 5,222 MF / 27.4 MB -> 68.223 / 3,041 MF / 18.9 MB`; `realistic1` `8.791 -> 8.206 ms` (-6.7% in Round 3A); `member` `6.742 -> 6.541 ms` (-3.0% in Round 3A).
