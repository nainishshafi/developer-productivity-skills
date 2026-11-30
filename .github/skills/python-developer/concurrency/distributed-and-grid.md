# Python Distributed Systems & Grid Computing

Scale Python workloads across clusters and grids using the right distributed runtime (Ray, Dask, MPI, or task queues) while enforcing backpressure, idempotency, and payload hygiene.

---

## 1. Distributed & Grid Framework Decision Matrix

| Workload / Architecture | Optimal Tool | Core Mechanism | When NOT to Use |
|---|---|---|---|
| **Stateful actors, heterogeneous CPU/GPU pipelines, ML/AI serving** | **Ray** (`@ray.remote`) | Shared-memory Plasma object store + distributed actor/task scheduler | Simple single-machine parallelism (use `ProcessPoolExecutor`) or pure SQL/ETL |
| **Out-of-core / cluster-scale DataFrames & N-D arrays** | **Dask** (`dask.distributed`, `dask.array`) | Dynamic task DAGs mirroring NumPy/Pandas APIs across worker clusters | Low-latency microservice RPC or stateful actor systems |
| **HPC supercomputers / tightly coupled grid simulations** | **MPI** (`mpi4py`) + **Slurm** | SPMD rank/size message passing (`bcast`, `scatter`, `gather`, `allreduce`) over InfiniBand/RDMA | Dynamic web services or elastic cloud workloads with frequent node churn |
| **Durable async background jobs & microservice queues** | **Taskiq** / **Dramatiq** / **Celery** | Persistent broker (Redis, RabbitMQ, SQS) + worker consumers with retries & DLQ | Tightly coupled scientific compute or sub-second parallel scatter-gather |
| **Embarrassingly parallel parameter sweeps on a grid** | **Ray** / **Dask** / Slurm job arrays | Independent stateless tasks reading/writing partitioned object storage (S3/Parquet) | Tasks requiring fine-grained lockstep synchronization |

---

## 2. Ray & Dask Patterns: Object Store & Bounded Submission

### Pass Object References or URIs—Never Serialize Gigabytes Through Task Graphs
In Ray and Dask, passing large in-memory objects directly into `@ray.remote` or `client.submit()` embeds them into the scheduler/task graph, causing serialization bottlenecks and scheduler OOMs.

```python
import ray

@ray.remote
def score_partition(dataset_ref: ray.ObjectRef, partition_id: int) -> dict[str, float]:
    # Zero-copy read from local node's Plasma shared-memory object store
    data = dataset_ref
    return {"partition": partition_id, "mean": float(data[partition_id].mean())}

def run_distributed_scoring(partitions: list) -> list[dict[str, float]]:
    # Put large shared payload into the distributed object store ONCE
    shared_ref = ray.put(partitions)
    futures = [score_partition.remote(shared_ref, i) for i in range(len(partitions))]
    return ray.get(futures)
```

For multi-terabyte grid workloads, pass **object-store URIs** (`s3://bucket/part-001.parquet`) instead of in-memory objects so each worker streams only its assigned partition.

### Bounded Concurrency (Backpressure)
Submitting 1,000,000 tasks in a loop (`[submit(x) for x in items]`) exhausts coordinator RAM before workers finish. Use a **sliding submission window** (`ray.wait` or `dask.distributed.as_completed`) to cap in-flight tasks:

```python
import ray

def process_with_backpressure(items: list[str], max_in_flight: int = 64) -> list:
    in_flight: list[ray.ObjectRef] = []
    results = []

    for item in items:
        if len(in_flight) >= max_in_flight:
            done, in_flight = ray.wait(in_flight, num_returns=1)
            results.extend(ray.get(done))
        in_flight.append(process_item.remote(item))

    if in_flight:
        results.extend(ray.get(in_flight))
    return results
```

---

## 3. Grid Computing with MPI (`mpi4py`)

For multi-node HPC grids (Slurm, PBS) where nodes exchange state iteratively (e.g., PDE solvers, distributed Monte Carlo reductions), use **SPMD** (Single Program, Multiple Data) via `mpi4py`:

```python
from mpi4py import MPI
import numpy as np

comm = MPI.COMM_WORLD
rank = comm.Get_rank()
size = comm.Get_size()

# Rank 0 prepares chunks; all ranks receive their slice via Scatter
local_buf = np.empty(100_000, dtype=np.float64)
send_buf = np.arange(100_000 * size, dtype=np.float64) if rank == 0 else None
comm.Scatter(send_buf, local_buf, root=0)

local_sum = np.array([local_buf.sum()], dtype=np.float64)
global_sum = np.zeros(1, dtype=np.float64)
comm.Reduce(local_sum, global_sum, op=MPI.SUM, root=0)
```

- **Use uppercase buffer methods** (`Send`, `Recv`, `Scatter`, `Gather`, `Reduce`) with NumPy arrays for zero-pickle C-speed transfers; avoid lowercase `send`/`recv`/`scatter` in hot loops (which `pickle` Python objects).

---

## 4. Distributed Reliability & Fault-Tolerance Guardrails

1. **Idempotent Tasks (At-Least-Once Execution)**: Workers crash, preemptible cloud/spot nodes get reclaimed, and brokers redeliver unacknowledged messages. Design every distributed task so re-running it with the same input produces the same side effect (use deterministic output paths, upserts, or idempotency keys).
2. **Explicit Timeouts & Bounded Retries**: Never wait indefinitely on `ray.get(ref)` or RPC calls without a `timeout=`. Use exponential backoff with jitter for transient network/broker failures, and route poison-pill messages to a Dead-Letter Queue (DLQ).
3. **Closure & `cloudpickle` Hygiene**: Remote decorators (`@ray.remote`, `dask.delayed`) capture referenced outer-scope variables via `cloudpickle`. Never reference database connections, open file handles, or multi-GB DataFrames inside a remote function's enclosing scope.
4. **Graceful Shutdown (`SIGTERM`)**: Register signal handlers in long-running workers to stop accepting new work, checkpoint progress, and flush in-flight acknowledgments before the orchestrator sends `SIGKILL`.
5. **Grid Task Granularity**: Remote scheduling adds ~5–50 ms of network/coordinator overhead. Batch small grid items so each remote task performs at least **0.5–5 seconds** of compute.

---

## 5. Testing & Performance Verification Strategy

1. **Local Cluster Emulation in CI**:
   - **Ray**: Start an isolated session-scoped `ray.init(num_cpus=4, ignore_reinit_error=True)` and shut down with `ray.shutdown()` in a `pytest` fixture.
   - **Dask**: Use `dask.distributed.LocalCluster(n_workers=4, threads_per_worker=1)` + `Client(cluster)`.
   - **MPI (`mpi4py`)**: Execute multi-rank tests under `mpirun -n 4 pytest ...` (or `mpiexec -n 4`) to exercise real `Scatter`/`Gather`/`Reduce` collectives and uneven rank slices (`N % size != 0`).
2. **Fault-Injection & Idempotency Tests**:
   - Simulate transient worker failures (raise on first attempt, succeed on retry) and duplicate message delivery to prove tasks are **idempotent** and produce identical final state without duplicate writes.
   - Test timeout handling (`ray.get(..., timeout=...)`) and Dead-Letter Queue routing for poison-pill inputs.
3. **Backpressure & Coordinator Memory Tests**: Submit $10\times$ more tasks than `max_in_flight` using a sliding window (`ray.wait` / `as_completed`) and assert coordinator RSS remains bounded rather than scaling linearly with total queued items.
4. **Serialization & Compute-vs-Overhead Profiling**:
   - Verify remote callables serialize cleanly with `cloudpickle.dumps()` without pulling in unpicklable sockets, DB pools, or large closure captures.
   - Use Dask's `performance_report()` or `ray timeline` (and `MPI.Wtime()` across ranks) to prove communication/serialization overhead stays a small fraction of total compute time.
