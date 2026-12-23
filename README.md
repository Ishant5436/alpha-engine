<p align="center">
  <img src="assets/alpha_engine_logo.png" alt="AlphaEngine logo" width="160">
</p>

# AlphaEngine

[![CI](https://github.com/Ishant5436/alpha-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Ishant5436/alpha-engine/actions)
![Tests](https://img.shields.io/badge/tests-36%2F36%20passing-brightgreen)
![ASan + UBSan](https://img.shields.io/badge/ASan%20%26%20UBSan-0%20leaks-blueviolet)
![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus)
![License](https://img.shields.io/badge/license-MIT-black)

A high-performance C++20 core for low-latency market-data processing and quantitative backtesting. Built around zero-heap, cache-aware data structures with deterministic, statically-bounded execution on the hot path.

![AlphaEngine terminal demo](assets/alpha_engine_demo.gif)

---

## Highlights

- **Zero heap allocation on the hot path** — static `std::array` ring buffers, no `new`/`malloc` after initialization.
- **Cache-aware data structures** — `alignas(64)` L1 cache-line alignment and power-of-two bitmask wrapping.
- **Deterministic safety invariants** — simple control flow, statically-bounded loops, and a mechanical audit script enforced in CI.
- **Clean, warning-free build** — compiles under `-Wall -Wextra -Werror -pedantic -std=c++20 -O3`.
- **Sanitizer-clean** — zero leaks under AddressSanitizer and UndefinedBehaviorSanitizer.

## Core Data Structures

| Component | Primitive | Time | Space | Notes |
| :--- | :--- | :---: | :---: | :--- |
| Market-data ingestion | `MarketDataRingBuffer` | O(1) push / query | O(C) static | `alignas(64)` cache-line aligned; power-of-two bitmask wrap (`tail & (Cap - 1)`). |
| Sliding-window extrema | `MonotonicQueue` | O(1) amortized | O(K) static | Circular monotonic deque tracking rolling high/low without heap allocation. |
| Online running variance | `WelfordAccumulator` | O(1) update | O(1) | Numerically stable single-pass variance (Welford's method). |
| Moving averages | Exponential MA | O(1) step | O(1) | Register-level multiply-accumulate updates. |
| Circuit breaker | `DeterministicRiskManager` | O(1) step | O(1) | Monotonic peak-equity tracking with a hard drawdown lock. |

## Safety Invariants

Mechanically verified in CI via [`scripts/audit_safety_invariants.py`](scripts/audit_safety_invariants.py):

| # | Invariant | Implementation |
| :--- | :--- | :--- |
| 1 | Simple control flow | No `goto`, `setjmp`, `longjmp`, or recursion |
| 2 | Bounded loops | All loops have static compile-time bounds |
| 3 | No dynamic memory on hot path | No `malloc`/`new` after initialization |
| 4 | Function length limits | Every function ≤ 60 lines |
| 5 | High assertion density | ≥ 2 invariant assertions per function |
| 6 | Smallest-scope declarations | Variables declared at minimum necessary scope |
| 7 | Checked returns & arguments | Return values and parameter bounds checked on entry |
| 8 | Restricted preprocessor | No macro logic; `constexpr` and type traits instead |
| 9 | Restricted pointers | Single-level dereferencing; no function pointers |
| 10 | Zero-warning compilation | Clean under `-Wall -Wextra -Werror -pedantic` |

## Benchmarks

**Throughput:** ~120M ticks/sec (~8 ns/tick) on Apple Silicon (ARM64); ~55M ticks/sec on a cloud x86 VM. Measured over 500k in-memory ticks.

**Reference strategy** (fast/slow EMA crossover, 1x leverage) on a generated synthetic dataset (`scripts/generate_tick_dataset.py`, seed 42):

| Fees | Return | Max drawdown | Profit factor | Trades |
| :--- | ---: | ---: | ---: | ---: |
| 0 bps | +12.04% | 1.58% | 2.12 | 165 |
| 4 bps taker (default) | −1.88% | 4.02% (kill switch tripped) | 1.33 | 165 |

The strategy exists to exercise the pipeline end to end: signal, sizing, fills at bid/ask, fees, and the drawdown circuit breaker. It is not a profitable trading strategy, and the synthetic data is not market data. See [`BENCHMARKS.md`](BENCHMARKS.md) for the stress-test report.

## Build & Test

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
make clean
make test
make all
python3 scripts/generate_tick_dataset.py
./bin/alpha_engine data/ticks_500k.bin
```

`make test` runs the unit tests and static analysis, and `make all` builds the optimized binaries. The generator writes `data/ticks_500k.bin`, which the last command replays.

Requires a C++20 compiler (Clang or GCC), `make` and Python 3.11 or newer. The Python packages cover the tests, the data generator and the optional live feed.

## Repository Layout

```
include/   Header-only C++20 data structures and engine
src/        Entry points (main, live trader)
tests/      C++ unit/whitebox tests + Python integration tests
scripts/    Python tooling: data generation, live paper trading, audits
docs/       Quality docs: risk register, traceability matrix
archive/    Earlier hackathon write-ups and scripts (historical)
```

## Optional: Live Paper Trading

Streams live ticks from Binance Spot into the C++ ring buffer for forward paper trading (no real orders):

```bash
python3 scripts/run_live_paper_trader.py BTCUSDT 10000.0
```

## License

[MIT](LICENSE) © 2026 Ishant Panchal
