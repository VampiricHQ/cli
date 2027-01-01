# Compare performance with Blood

Run these commands in a trusted Blood project. Benchmarks execute public
`bench_*` functions. Profiling builds and runs the package entry repeatedly.
Choose an executable member before profiling a workspace. Both commands use
the project's compiler pin and frozen dependencies.

```sh
vamp bench --save before
vamp profile --save before
# Make one change, then compare on the same machine.
vamp bench --compare before --json
vamp profile --compare before --json
```

Omit both options for a measurement without keeping a baseline. Use a short
name such as `before` or `release-1`. Each command has its own baseline per
member and compiler, under `.vamp/performance/`. For example, Blood 0.0.30
stores the benchmark above in `.vamp/performance/bench-0.0.30-before.json`.
Vamp refuses existing destinations and symlinks. Comparisons work from a
private copy, leaving the saved file intact. Keep these local records private.
They include machine details, function names and result checksums.

## Write a repeatable benchmark

Add a function like this inside your package namespace.

```blood
pub fn bench_add(mut b: std.perf.Bencher) -> u64 {
    let value = 0u64
    while b.step() {
        value = 7u64.black_box().wrapping_add(1u64)
    }
    value
}
```

Return a stable checksum of the work. Blood chooses the iteration count, so a
loop counter can differ between runs. For profiling, keep standard output
deterministic. A different checksum, target or benchmark set invalidates the
comparison.

## Read the results

`data.performance.results` contains each function's name and `time_ns`.
Benchmarks use the median time per iteration and include `p95_ns`. Profiles
use wall time and report instructions and heap allocations when available.
A comparison adds `baseline_ns` and, for a positive baseline, `change_pct`.
A positive percentage means the new measurement took longer.

Use `data.performance.verdict` alongside the timings. A completed benchmark
comparison reports `compared`. A profile can report `NOISE` when measurements
vary too much to draw a conclusion. Repeat on a quiet machine before acting
on small differences. Vamp limits compiler reports and receipts to 1 MiB each
and accepts up to 256 benchmark rows. Program output and raw compiler notes
are excluded from the CLI response.

Vamp exits 0 on success, 1 for a failed run, unsupported capability or failed
comparison, 2 for invalid options and 3 for a name or path conflict. A reported
regression retains Blood's exit code in `data.child_status`.

## Check formatting

`vamp fmt --check --json` invokes the selected compiler's formatting check.
Blood 0.0.30 and 0.0.28 both reject `fmt`. Vamp returns
`VAMP_PERFORMANCE_UNSUPPORTED` and exits 1. It never substitutes a formatter
or rewrites source files.
