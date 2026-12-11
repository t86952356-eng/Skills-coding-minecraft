---
name: google-benchmark
description: "Write, run, and analyze C++ microbenchmarks with the Google Benchmark library: benchmark registration, fixtures, arguments, templated and multithreaded benchmarks, optimization prevention, output formats, and result comparison. Use whenever the task is to measure or compare the performance of C++ code."
---

# Google Benchmark Skill

Google Benchmark is a C++ library for benchmarking code snippets, similar to
unit tests. This skill covers writing benchmarks, integrating the library,
running with the right flags, and comparing results. Full details live in
`references/user_guide.md` — read the relevant section when you need it.

## When to Use

- Measuring or comparing the runtime performance of C++ functions or snippets.
- Answering "is implementation A faster than B?" with reproducible numbers.
- Do NOT use for one-off timing with `chrono` in production code paths;
  benchmarks belong in a separate benchmark target.

The library can be used with C++11, but requires C++17 (compiler and standard
library) to build.

## Minimal Working Benchmark

```c++
#include <benchmark/benchmark.h>

static void BM_StringCopy(benchmark::State& state) {
  std::string x = "hello";
  for (auto _ : state)
    std::string copy(x);
}
BENCHMARK(BM_StringCopy);

BENCHMARK_MAIN();
```

Rules of the pattern:

- The measured code goes inside `for (auto _ : state)` — setup stays outside.
- Register with `BENCHMARK(Func)`; name benchmark functions `BM_*`.
- Either call `BENCHMARK_MAIN()` in one file, or link `benchmark_main`
  (and drop the macro) — never both.

Newer split headers exist (`<benchmark/registration.h>`,
`<benchmark/state.h>`); the classic single `<benchmark/benchmark.h>` remains
the portable default.

## Preventing Dead-Code Elimination

The compiler may optimize away the code you are measuring. When a result must
not be optimized out:

```c++
benchmark::DoNotOptimize(result);
benchmark::ClobberMemory();
```

See `references/user_guide.md` "Preventing Optimization" — read it before
trusting any benchmark of trivial work.

## Getting the Library

Pick ONE path and tell your human partner which you chose:

- **CMake find_package (installed/vcpkg):** `find_package(benchmark REQUIRED)`
  then `target_link_libraries(MyTarget benchmark::benchmark_main)`.
- **Embedded source:** `add_subdirectory(third_party/benchmark)` with
  `BENCHMARK_ENABLE_GTEST_TESTS=OFF`, `BENCHMARK_ENABLE_TESTING=OFF`,
  `BENCHMARK_ENABLE_INSTALL=OFF`, then link `benchmark::benchmark`.
- **Bazel (Bzlmod):** `bazel_dep(name = "google_benchmark", version = "...")`,
  deps `@google_benchmark//:benchmark_main` (or `:benchmark` if you define
  your own `main`).
- **Manual build:**
  `cmake -DBENCHMARK_DOWNLOAD_DEPENDENCIES=on -DCMAKE_BUILD_TYPE=Release -S . -B build && cmake --build build --config Release`

Always build and run benchmarks in **Release** mode (`-DCMAKE_BUILD_TYPE=Release`);
debug builds produce meaningless numbers. Platform notes:
`references/platform_specific_build_instructions.md`; Bazel details:
`references/bazel.md`.

## Core API Essentials

Full coverage in `references/user_guide.md` — the sections below map to it.

| Need | API |
|---|---|
| Pass sizes/arguments | `BENCHMARK(BM_F)->Arg(64)->Range(8, 8<<10)` / `state.range(0)` |
| Setup/teardown per benchmark | Fixtures: `struct MyFixture : benchmark::Fixture` with `SetUp`/`TearDown` |
| Type-generic benchmarks | `BENCHMARK_TEMPLATE(Foo, int)` or variadic `BENCHMARK(Foo<int>)` |
| Multithreaded | `BENCHMARK(BM_F)->Threads(2)->Threads(4)` (one call per thread count) |
| Report extra numbers | `state.counters["items/s"] = benchmark::Counter(n, benchmark::Counter::kIsIterationInvariantRate)` |
| Asymptotic complexity | `->Complexity()` → prints Big O |
| Manual timing (async work) | `state.SetIterationTime(seconds)` with `->UseManualTime()` |
| Custom name | `->Name("...")` |
| Register without macro | `benchmark::RegisterBenchmark("Name", fn, args...)` |
| Skip with error | `state.SkipWithError("msg")` |

## Running and Reading Output

Key command-line flags (every flag also has an env var, e.g. `BENCHMARK_FILTER`):

| Flag | Purpose |
|---|---|
| `--benchmark_filter=<regex>` | Run a subset |
| `--benchmark_list_tests` | List without running |
| `--benchmark_dry_run` | Validate quickly, no measurements |
| `--benchmark_min_time=<seconds>` | Longer runs = stabler numbers (also accepts `Nx` form for fixed iterations) |
| `--benchmark_repetitions=<n>` | Repeat and report mean/median/stddev |
| `--benchmark_report_aggregates_only` | Clean output for repeated runs |
| `--benchmark_format=<console\|json\|csv>` / `--benchmark_out=<file>` | Machine-readable output |
| `--benchmark_perf_counters=<list>` | Hardware counters via Linux perf |
| `--benchmark_enable_random_interleaving` | Guard against frequency scaling bias |

Output files (`--benchmark_out`) feed the comparison tool below.

## Comparing Two Runs

Never eyeball two console outputs. Use the bundled `compare.py` (needs scipy):

```bash
compare.py benchmarks <baseline.json> <contender.json>   # U test + delta table
compare.py filters <benchmark_binary> <filter_baseline> <filter_contender>
```

Details in `references/tools.md`.

## Accuracy Checklist (run before reporting numbers)

1. Release build, LTO if comparing against published numbers.
2. Fixed CPU frequency (disable scaling; see
   `references/reducing_variance.md`) or accept the warning.
3. `--benchmark_repetitions` with aggregates, not a single run.
4. `DoNotOptimize` on results you don't consume.
5. Compare via `compare.py` on JSON output, not by eye.

## Python Bindings

A thin `pip install`-able wrapper exists for registering benchmarks from
Python — see `references/python_bindings.md` before using it.
