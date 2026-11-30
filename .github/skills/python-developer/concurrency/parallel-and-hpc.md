# Python Parallel Processing & High-Performance Computing (HPC)

Bypass the Global Interpreter Lock (GIL), eliminate IPC serialization overhead with shared memory, accelerate numerical kernels with JIT/native extensions, and prevent CPU/thread oversubscription.

---

## 1. Concurrency & Parallelism Model Selection

| Workload | Optimal Tool | Why | Avoid |
|---|---|---|---|
| **CPU-bound Python / native loops (single node)** | `concurrent.futures.ProcessPoolExecutor` | True multi-core execution across separate OS processes, bypassing the GIL | `threading` / `asyncio` (serialized by GIL for Python bytecode) |
| **Numerical array / tight loop kernels** | **NumPy** vectorization or **Numba** (`@njit(parallel=True)`) | Compiles to machine code via LLVM/SIMD, releases the GIL (`nogil=True`) | Pure Python `for` loops or `ProcessPoolExecutor` for micro-tasks |
| **Large shared read-only / mutable arrays across workers** | `multiprocessing.shared_memory` + NumPy view | Zero-copy RAM sharing across processes without pickling gigabytes of data | Passing large `np.ndarray` or `DataFrame` directly through `Pool.map` |
| **Out-of-core array processing (> RAM)** | `numpy.memmap` or **Polars** `LazyFrame` streaming | OS virtual memory paging / streaming chunks without OOM | Loading entire binary/Parquet datasets into heap |
| **Free-threaded Python (3.13t+ experimental)** | `ThreadPoolExecutor` (with thread-safe C extensions) | Shared-memory threads without GIL overhead when built with `--disable-gil` | Assuming all third-party C extensions are thread-safe under 3.13t |

---

## 2. Multiprocessing Hygiene: Start Methods & Zero-Copy Shared Memory

### Always Prefer `spawn` (or `forkserver`) Over `fork` When Mixing Threads/Asyncio
On Linux, `fork` duplicates the parent process's memory—including any locks held by background threads (logging, `asyncio`, gRPC, NumPy/BLAS pools)—which causes silent deadlocks in child processes. Windows and macOS default to `spawn`.

```python
import multiprocessing as mp
from concurrent.futures import ProcessPoolExecutor

def run_parallel_tasks(items: list[bytes]) -> list[int]:
    ctx = mp.get_context("spawn")
    with ProcessPoolExecutor(max_workers=4, mp_context=ctx) as pool:
        return list(pool.map(process_chunk, items))
```

### Zero-Copy Array Sharing with `SharedMemory`
`ProcessPoolExecutor` pickles every argument and return value across pipes. For large arrays, serialization dominates runtime. Use `multiprocessing.shared_memory.SharedMemory` and attach a NumPy view in each worker:

```python
from concurrent.futures import ProcessPoolExecutor
from multiprocessing import shared_memory
import numpy as np

def _worker_sum_slice(shm_name: str, shape: tuple[int, ...], dtype_str: str, start: int, end: int) -> float:
    existing_shm = shared_memory.SharedMemory(name=shm_name)
    try:
        arr = np.ndarray(shape, dtype=np.dtype(dtype_str), buffer=existing_shm.buf)
        return float(arr[start:end].sum())
    finally:
        existing_shm.close()  # Detach in worker; do NOT unlink here

def parallel_sum(data: np.ndarray, workers: int = 4) -> float:
    shm = shared_memory.SharedMemory(create=True, size=data.nbytes)
    try:
        shared_arr = np.ndarray(data.shape, dtype=data.dtype, buffer=shm.buf)
        np.copyto(shared_arr, data)

        step = len(data) // workers
        ranges = [(i * step, len(data) if i == workers - 1 else (i + 1) * step) for i in range(workers)]

        with ProcessPoolExecutor(max_workers=workers) as pool:
            futures = [
                pool.submit(_worker_sum_slice, shm.name, data.shape, data.dtype.str, s, e)
                for s, e in ranges
            ]
            return sum(f.result() for f in futures)
    finally:
        shm.close()
        shm.unlink()  # Owner process must always unlink to prevent /dev/shm leaks
```

---

## 3. High-Performance Computing (HPC): JIT, Native Extensions & GPU

### Numba (`@njit`) for Tight Numerical Loops
When an algorithm cannot be expressed cleanly with NumPy vectorization (e.g., recursive state machines, custom stencil loops, path-dependent simulations), use **Numba** to compile Python + NumPy subsets to LLVM machine code:

```python
from numba import njit, prange
import numpy as np

@njit(parallel=True, fastmath=True, cache=True)
def pairwise_energy(coords: np.ndarray) -> float:
    n = coords.shape[0]
    total = 0.0
    for i in prange(n):  # OpenMP-style multi-core loop, GIL-free
        dx = coords[i, 0]
        dy = coords[i, 1]
        dz = coords[i, 2]
        total += np.sqrt(dx * dx + dy * dy + dz * dz)
    return total
```

- **Always use `@njit`** (nopython mode) instead of `@jit`: if Numba cannot compile a type, `@njit` fails loudly rather than silently falling back to slow Python `object` mode.
- **Set `cache=True`** for production CLI/services to avoid recompilation startup latency on every process launch.

### Native Extensions & GPU Offloading
- **PyO3 / Maturin (Rust)** or **Cython**: Preferred when integrating complex data structures, zero-copy Arrow/NumPy buffers, or SIMD intrinsics that Numba cannot express.
- **CuPy / JAX / PyTorch**: Use for dense matrix math and embarrassingly parallel tensor kernels where data stays on GPU VRAM across multiple operations (avoid CPU↔GPU PCIe transfer inside tight loops).

---

## 4. Preventing Thread Oversubscription (The Silent HPC Killer)

Libraries like NumPy, SciPy, OpenBLAS, MKL, and Polars spawn internal C/Rust thread pools equal to your CPU core count. If you launch `N` worker processes (`ProcessPoolExecutor(max_workers=N)`) and each worker runs NumPy/BLAS, you spawn $N \times N$ competing threads, causing severe context-switching and cache thrashing.

**Rule**: Pin inner BLAS/OMP threads to `1` per worker process before importing NumPy/SciPy in worker processes (or via environment variables / `threadpoolctl`):

```python
import os

# Set BEFORE importing numpy/scipy in worker processes
os.environ.setdefault("OMP_NUM_THREADS", "1")
os.environ.setdefault("OPENBLAS_NUM_THREADS", "1")
os.environ.setdefault("MKL_NUM_THREADS", "1")
os.environ.setdefault("POLARS_MAX_THREADS", "1")
```

For dynamic scoped control inside an already-running process, use `threadpoolctl.threadpool_limits(limits=1)`.

---

## 5. Task Granularity & Memory-Mapped I/O

1. **Chunking Granularity**: IPC/process-pool scheduling costs ~0.1–2 ms per task. Never submit millions of micro-tasks; batch work into chunks so each task runs for at least **50–500 ms**.
2. **Memory-Mapped Arrays (`np.memmap`)**: For read-heavy multi-process workloads over multi-GB binary arrays, `np.memmap("matrix.dat", dtype="float32", mode="r", shape=(100_000, 1024))` lets the OS page cache share physical RAM pages across all worker processes automatically.

---

## 6. Testing & Performance Verification Strategy

1. **Numerical Equivalence First**: Every parallel or JIT-compiled (`@njit`) implementation must pass an exact or tolerance-based (`np.allclose(..., rtol=1e-6, atol=1e-9)`) differential test against a simple sequential Python/NumPy reference on edge cases (empty arrays, odd lengths not divisible by `workers`, NaNs).
2. **Strong & Weak Scaling Benchmarks**: Measure wall-clock time with `time.perf_counter()` after warmup iterations across $P \in \{1, 2, 4, \dots\}$ workers, reporting **P50/P95** latency and speedup $S(P) = T(1)/T(P)$ rather than single runs.
3. **IPC & Memory Hygiene Assertions**:
   - Benchmark `SharedMemory` vs. raw pickled arguments on realistic payload sizes and assert lower **total RSS** (parent + child processes via `psutil`).
   - Verify `shm.unlink()` cleanup in `finally` blocks so repeated test runs never leak `/dev/shm` segments.
4. **Oversubscription & CI Guardrails**:
   - Run `pytest-benchmark` with `--benchmark-compare-fail` in CI to catch throughput regressions.
   - Profile hotspots with `scalene` (separates Python vs. native C/Numba time) or `py-spy` flamegraphs, and verify `OMP_NUM_THREADS=1` / `OPENBLAS_NUM_THREADS=1` prevents latency spikes under multi-process load.
