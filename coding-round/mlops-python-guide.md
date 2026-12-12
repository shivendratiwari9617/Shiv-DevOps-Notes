# Python for MLOps Engineers: Plan and Write Production ML Code, From Basic to Advanced

A practical, in-depth guide for engineers who must **design**, **write** and **explain** the Python behind machine-learning systems, in a product-based company and in an MLOps coding round. Every code block is followed by a table that explains each statement, construct or design choice, so the *why* sticks along with the *what*.

> **Assumptions:** Python 3.10 or newer (3.12 recommended), `numpy`, `pandas`, `scikit-learn`, `scipy`. Examples that need `fastapi`, `mlflow`, `torch`, `airflow` or `prometheus_client` are marked and are syntax-checked only. Everything else runs offline on synthetic data, so you can type it in and run it.
>
> **One running project: `churnops`.** A customer-churn model that starts as a training function and grows into a validated, reproducible, registered, served and monitored service. Following one project shows *why* every technique exists.
>
> **Prerequisite:** core Python (functions, classes, generators, decorators, exceptions). Section 2 revisits only the parts that matter most for ML code.

---

## Table of Contents

1. [Plan before you write](#1-plan-before-you-write)
2. [Python foundations that matter for ML code](#2-python-foundations-that-matter-for-ml-code)
3. [Project layout and packaging](#3-project-layout-and-packaging)
4. [Configuration and reproducibility](#4-configuration-and-reproducibility)
5. [Data: validation, contracts and fingerprints](#5-data-validation-contracts-and-fingerprints)
6. [Features and pipelines (no leakage)](#6-features-and-pipelines-no-leakage)
7. [Training, evaluation and quality gates](#7-training-evaluation-and-quality-gates)
8. [Artifacts, experiment tracking and a model registry](#8-artifacts-experiment-tracking-and-a-model-registry)
9. [Serving: online inference](#9-serving-online-inference)
10. [Batch inference and orchestration](#10-batch-inference-and-orchestration)
11. [Monitoring: drift, quality and metrics](#11-monitoring-drift-quality-and-metrics)
12. [Testing ML code](#12-testing-ml-code)
13. [CI/CD, containers and rollout](#13-cicd-containers-and-rollout)
14. [Deep learning, GPUs and LLM-era patterns](#14-deep-learning-gpus-and-llm-era-patterns)
15. [Interview preparation](#15-interview-preparation)
16. [Cheatsheet and study plan](#16-cheatsheet-and-study-plan)

---

## 1. Plan before you write

An ML system is **code + data + model**, and all three change independently. A notebook that scores well is roughly 5 percent of a production ML system. The rest is data pipelines, validation, serving, monitoring and the process around them. Planning is what keeps the other 95 percent from collapsing.

### 1.1 What is different about ML code

| Property | Consequence for how you write Python |
|---|---|
| **Behaviour depends on data**, not only code | You must version and validate data, not just code. Same code plus different data gives a different model. |
| **Silent failure**: wrong predictions raise no exception | You need validation, monitoring and quality gates. Absence of errors proves nothing. |
| **Training/serving skew**: features computed differently offline and online | One shared, tested feature code path. Pickle the whole `Pipeline`, never re-implement preprocessing in the service. |
| **Non-determinism** (random splits, init, threads, GPU kernels) | Seed everything, record seeds, and test for reproducibility. |
| **Models decay** as the world changes (drift) | Log inputs and predictions, compare distributions, define retraining triggers. |
| **Heavy artifacts** (GBs of weights, large datasets) | Stream and batch data, use `float32`, memory-map, load models once at startup. |
| **Experimentation is exploratory** | Track every run (params, metrics, data hash, git SHA) so a result can be reproduced and compared. |

### 1.2 The planning checklist (also the questions to ask in an interview)

| Question | Why it matters | Example answer |
|---|---|---|
| **Business goal and metric**: what decision does the model drive, and how is success measured? | A model can have a great AUC and zero value. | "Retention team contacts the top 5 percent. Success is lift in saved customers at a fixed budget." |
| **Prediction type and latency**: batch (nightly) or online (milliseconds)? | Decides architecture: scheduled job vs service, model size, caching. | "Batch scoring nightly, plus an online endpoint under 100 ms p99 for the support tool." |
| **Data**: sources, volume, freshness, labels, label delay, privacy | Label delay changes how you evaluate. PII changes where data may live. | "Labels arrive 60 days after the event, so evaluation lags by 60 days." |
| **Evaluation design**: split strategy, metrics, baselines | Wrong splits give fake accuracy (leakage). | "Time-based split. Compare to a simple baseline (logistic regression, then a heuristic)." |
| **Failure modes and cost of errors** | Decides thresholds, human review, fallbacks. | "A false positive costs a discount, a false negative costs a customer. Tune the threshold by cost." |
| **Reproducibility**: how do I rebuild this exact model? | Audits, debugging, rollback. | "Config, seed, data hash, code SHA, library versions stored with the model." |
| **Deployment and rollout**: how does it reach users safely? | Bad models hurt more than bad code. | "Shadow, then 5 percent canary, then full rollout, with automatic rollback on metric regression." |
| **Monitoring and retraining**: what do we watch and when do we retrain? | Models rot silently. | "Input drift (PSI), prediction drift, delayed accuracy, latency. Retrain monthly or on drift alert." |
| **Cost and scale** | GPUs and storage are real money. | "CPU-only gradient boosting. Batch by default. Autoscale the online service." |
| **Responsible ML**: bias, explainability, privacy | Regulators and customers ask. | "Slice metrics by region. Log model version with every prediction for audit." |

### 1.3 Design principle: separate the layers

```text
 data ──► validate ──► features ──► train ──► evaluate ──► register ──► serve ──► monitor
  │         │            │           │          │            │           │          │
 raw      contract     ONE shared   seeded,   quality      versioned   same        drift,
 source   checks       Pipeline     tracked   gate         artifact    Pipeline    quality,
 (I/O)    (pure)       (pure)       (I/O)     (pure)       (I/O)       (I/O)       latency
                                                                                     │
                                          ◄──────── retrain trigger ◄────────────────┘
```

| Principle | Reason |
|---|---|
| Pure functions for validation, features, metrics, drift | They are fast and trivial to unit-test. |
| Side effects (reading data, writing artifacts, network) at the **edges**, passed in as arguments | Makes tests and replays possible. |
| **One** code path for features in training and serving | Eliminates training/serving skew, the most common production ML bug. |
| The model artifact carries its **metadata** (config, data hash, metrics, versions) | You can always answer "what exactly is running in production?" |
| `main()` only wires components together and returns an exit code | The same code runs from a laptop, CI, Airflow, or Kubernetes. |
| Fail fast on bad data, **gate** models on quality | A pipeline that stops is better than one that ships a bad model. |

### 1.4 The MLOps maturity ladder

| Level | Description | Typical signs |
|---|---|---|
| 0 | Manual, notebook-driven | Models copied by hand, no tracking, "works on my laptop" |
| 1 | Automated training pipeline | Scripted training, scheduled retraining, experiment tracking |
| 2 | CI/CD for ML | Tests for data and models, quality gates, registry, automated deploy |
| 3 | Continuous training and monitoring | Drift triggers retraining, canary rollouts, feedback loops |

Aim for level 2 as the working target, and know how level 3 works.

### 1.5 A one-page design template

```text
System:        churnops
Decision:      which customers get a retention offer
Prediction:    P(churn within 30 days), per customer
Serving:       batch nightly (all customers) + online REST (support tool, p99 < 100 ms)
Data:          customers table (tenure, charges, support calls, contract, payment)
Labels:        churn flag, arrives 30-60 days late
Split:         time-based (train older, test newer), stratified where time is not available
Baselines:     majority class, logistic regression
Primary metric: PR-AUC and recall at top 5 percent; guard: calibration (Brier), p99 latency
Quality gate:  ROC-AUC >= 0.65 and no worse than production by more than 0.01
Artifacts:     model.joblib + metadata.json (config, data hash, metrics, versions, sha256)
Registry:      versioned, stage pointer (staging/production), atomic promotion
Monitoring:    PSI per feature, prediction drift, latency, error rate, delayed AUC
Retraining:    monthly, or when PSI > 0.25 on any key feature
Rollout:       shadow -> canary 5% -> 100%; instant rollback by stage pointer
Risks:         label leakage, skew, silent drift, unpicklable/unsafe artifacts
```

---

## 2. Python foundations that matter for ML code

### 2.1 References, views and copies (the source of many ML bugs)

```python
import numpy as np

a = np.arange(6)
view = a[1:4]              # basic slicing returns a VIEW: shares memory
view[0] = 99
print(a[1])                # 99  (the original changed)

copy = a[1:4].copy()       # explicit copy
copy[0] = -1
print(a[1])                # 99  (unchanged)

fancy = a[[1, 2]]          # fancy (list/boolean) indexing returns a COPY
print(np.shares_memory(a, view), np.shares_memory(a, fancy))   # True False


def standardize_inplace(x):
    x -= x.mean()          # mutates the caller's array
    return x


def standardize(x):
    return x - x.mean()    # returns a new array; the caller's data is untouched


data = np.array([1.0, 2.0, 3.0])
standardize(data)
print(data)                # [1. 2. 3.]  unchanged
standardize_inplace(data)
print(data)                # [-1.  0.  1.]  mutated, which surprises callers
```

| Concept | Technical explanation |
|---|---|
| Names bind to objects | Python never copies on assignment. `b = a` makes two names for one object. For NumPy, a **view** is a different array object over the **same buffer**. |
| Basic slicing returns a view | `a[1:4]` is O(1) and shares memory. Writing through the view changes the base array. |
| Fancy and boolean indexing returns a copy | `a[[1, 2]]` and `a[a > 0]` allocate new memory. |
| `np.shares_memory` | Verifies whether two arrays overlap in memory. Use it when debugging "my data changed by itself". |
| In-place vs returning new | In-place operations save memory but surprise callers. Default to functions that **return new arrays** and document any exception. |
| pandas equivalent | `df2 = df` is the same object. `df2 = df[cols]` may or may not be a copy, which is the `SettingWithCopyWarning` source. Use `.copy()` explicitly and `.loc[...]` for assignment. |
| Why it matters in ML | Normalising "a copy" that was really a view corrupts the raw data and leaks test statistics into the training set. |

### 2.2 NumPy: vectorisation, broadcasting, dtypes

```python
import time

import numpy as np

rng = np.random.default_rng(0)                 # modern, explicit generator
x = rng.normal(size=1_000_000)

t0 = time.perf_counter()
slow = [v * 2 + 1 for v in x.tolist()]         # Python loop: one interpreter step per element
t_loop = time.perf_counter() - t0

t0 = time.perf_counter()
fast = x * 2 + 1                               # vectorised: one C loop
t_vec = time.perf_counter() - t0
print(np.allclose(slow, fast), t_vec < t_loop)  # True True

# Broadcasting: align trailing dimensions, stretch size-1 dimensions
X = rng.normal(size=(4, 3))                    # 4 samples, 3 features
mu = X.mean(axis=0)                            # shape (3,)
sigma = X.std(axis=0)                          # shape (3,)
Z = (X - mu) / sigma                           # (4,3) op (3,) -> (4,3)
print(Z.shape, np.allclose(Z.mean(axis=0), 0))  # (4, 3) True

# Pairwise squared distances without loops: |a-b|^2 = |a|^2 - 2ab + |b|^2
A = rng.normal(size=(5, 8))
B = rng.normal(size=(7, 8))
D = (A**2).sum(1)[:, None] - 2 * A @ B.T + (B**2).sum(1)[None, :]
brute = np.array([[((a - b) ** 2).sum() for b in B] for a in A])
print(D.shape, np.allclose(D, brute))          # (5, 7) True

# dtype and memory
f64 = rng.normal(size=1_000_000)
f32 = f64.astype(np.float32)
print(f32.nbytes / f64.nbytes)                 # 0.5
print(np.float32(16_777_216) + np.float32(1) == np.float32(16_777_216))   # True: float32 loses integers above 2**24
```

| Concept | Technical explanation |
|---|---|
| Vectorisation | A NumPy operation runs one compiled C loop over contiguous memory. A Python loop pays interpreter overhead per element. Typical speed-ups are 10 to 100 times. **Rule: no Python loops over rows or elements in hot paths.** |
| `default_rng(seed)` | The modern random API: an explicit generator object you pass around, instead of hidden global state (`np.random.seed`). Better for reproducibility and for parallel streams (`rng.spawn`). |
| Axis semantics | `axis=0` reduces **down the rows** (one result per column or feature). `axis=1` reduces across columns (one result per row). Always confirm with `.shape`. |
| Broadcasting rules | Compare shapes from the **trailing** dimension. Dimensions match if equal or one of them is 1 (that one is stretched, with no copy). `(4,3) - (3,)` works. `(4,3) - (4,)` fails. |
| `keepdims=True` | Keeps the reduced axis as size 1, which makes later broadcasting work (used in softmax below). |
| Distance trick | Expanding `|a-b|²` turns a double loop into one matrix multiply (`@`), which runs on optimised BLAS. This pattern underlies nearest-neighbour search and attention. |
| `float32` vs `float64` | Half the memory and faster on GPUs, but only about 7 significant digits. `float32` cannot represent integers above 2²⁴ exactly. Never use it for money or large IDs. |
| `@` operator | Matrix multiplication. `*` is element-wise. Mixing them up is a classic bug. |
| Contiguity | Slices can be non-contiguous. Some operations copy to a contiguous buffer. `np.ascontiguousarray` before passing to C libraries when required. |

### 2.3 pandas: the patterns production code relies on

```python
import numpy as np
import pandas as pd

df = pd.DataFrame(
    {
        "user": ["a", "b", "a", "c", "b", "a"],
        "amount": [10, 20, 30, 5, 15, 25],
        "ts": pd.date_range("2025-01-01", periods=6, freq="D"),
    }
)

# 1. Aggregate, then join back with a cardinality check
agg = df.groupby("user").agg(total=("amount", "sum"), n=("amount", "size")).reset_index()
merged = df.merge(agg, on="user", how="left", validate="m:1")     # raises if keys are not unique on the right
print(merged.shape)                                               # (6, 5)

# 2. Group-wise feature without a Python loop
df["amount_vs_user_mean"] = df["amount"] - df.groupby("user")["amount"].transform("mean")

# 3. Leak-free "previous value" feature: shift within each user, sorted by time
df = df.sort_values(["user", "ts"])
df["prev_amount"] = df.groupby("user")["amount"].shift(1)
print(df.loc[df["user"] == "a", "prev_amount"].tolist())          # [nan, 10.0, 30.0]

# 4. Time-based split (never random for time-dependent data)
cut = pd.Timestamp("2025-01-04")
train, test = df[df["ts"] < cut], df[df["ts"] >= cut]
print(len(train), len(test))                                      # 3 3

# 5. Memory: category dtype for low-cardinality strings
big = pd.DataFrame({"c": np.random.default_rng(0).choice(["x", "y", "z"], 100_000)})
as_obj = big["c"].memory_usage(deep=True)
as_cat = big["c"].astype("category").memory_usage(deep=True)
print(as_cat < as_obj)                                            # True

# 6. Vectorised conditional instead of apply(axis=1)
df["big"] = np.where(df["amount"] >= 20, "high", "low")
```

| Pattern | Technical explanation |
|---|---|
| `merge(..., validate="m:1")` | Asserts the join cardinality. A silent many-to-many merge **duplicates rows** and inflates counts, a notorious ML data bug. Always set `validate`. |
| `groupby(...).transform` | Returns a result aligned to the original rows (same length), so it can be assigned as a new column without a merge. `agg` collapses to one row per group. |
| `shift(1)` within a group | The correct "previous event" feature. Using the current row's value, or a rolling mean that includes the current row, **leaks** the target period. |
| Time-based split | When rows are ordered in time and the model will predict the future, a random split lets the model see the future, so test scores are inflated. Split by a cut-off date. |
| `category` dtype | Stores integer codes plus a small lookup table. Large memory saving for repeated strings, and faster `groupby`. |
| `np.where` vs `apply(axis=1)` | `apply(axis=1)` is a Python loop over rows. Vectorised expressions are far faster. |
| Avoid `iterrows` | It builds a Series per row, which is slow. Prefer vectorised operations, `itertuples` if you must loop, or move heavy work to NumPy. |
| `SettingWithCopyWarning` | A chained assignment may write to a temporary copy. Use `.loc[mask, "col"] = value` or `.copy()`. |
| Scale limit | pandas holds data in memory. Beyond RAM: read in **chunks** (`chunksize=`), use Parquet with column pruning, or move to Polars, DuckDB or Spark. |

### 2.4 Generators and batching: training and inference on data that does not fit in memory

```python
import json
import tempfile
from collections.abc import Iterable, Iterator
from itertools import islice
from pathlib import Path


def read_jsonl(path: Path) -> Iterator[dict]:
    """Stream one record at a time: constant memory regardless of file size."""
    with path.open(encoding="utf-8") as fh:
        for line_no, line in enumerate(fh, start=1):
            line = line.strip()
            if not line:
                continue
            try:
                yield json.loads(line)
            except json.JSONDecodeError as exc:
                raise ValueError(f"{path}:{line_no}: invalid JSON ({exc.msg})") from exc


def batched(items: Iterable, size: int) -> Iterator[list]:
    if size < 1:
        raise ValueError("size must be >= 1")
    it = iter(items)
    while batch := list(islice(it, size)):
        yield batch


def score_batch(batch: list[dict]) -> list[float]:
    return [min(1.0, r["x"] / 10) for r in batch]          # stands in for model.predict


with tempfile.TemporaryDirectory() as tmp:
    path = Path(tmp) / "events.jsonl"
    path.write_text("\n".join(json.dumps({"id": i, "x": i}) for i in range(10)) + "\n", encoding="utf-8")

    scores = []
    for batch in batched(read_jsonl(path), size=4):          # batches of 4, 4, 2
        scores.extend(score_batch(batch))
    print(len(scores), scores[:3])                           # 10 [0.0, 0.1, 0.2]
```

| Concept | Technical explanation |
|---|---|
| Generator | A function with `yield` returns a lazy iterator that resumes where it paused. Only one record is in memory at a time. |
| Why batch | Models are efficient on **batches** (vectorised math, GPU utilisation, fewer API calls). One record at a time wastes the hardware. A generator pipeline gives you both: streaming input and batched compute. |
| `batched` with walrus and `islice` | The idiom for fixed-size chunks of any iterable (`itertools.batched` exists from Python 3.12). The last batch may be smaller. |
| Error context | Wrap parse errors with file and line number. In data pipelines, "bad record at line 18,342" is the difference between a 1-minute and a 1-hour debug. |
| Single-pass iterators | A generator is consumed once. If you need two passes (compute statistics, then transform), re-open the source or materialise. |
| Same pattern everywhere | PyTorch `DataLoader`, `tf.data`, and Spark partitions are this idea with parallelism. |

### 2.5 Dataclasses, enums, `Protocol` and typing: model interfaces without inheritance

```python
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Protocol

import numpy as np


class Predictor(Protocol):
    """Anything with this method counts as a predictor (structural typing)."""

    def predict_proba(self, X: np.ndarray) -> np.ndarray: ...


@dataclass(frozen=True)
class ModelInfo:
    name: str
    version: int
    metrics: dict[str, float] = field(default_factory=dict)
    tags: tuple[str, ...] = ()


class ConstantModel:
    def __init__(self, p: float) -> None:
        self.p = p

    def predict_proba(self, X: np.ndarray) -> np.ndarray:
        n = len(X)
        return np.column_stack([np.full(n, 1 - self.p), np.full(n, self.p)])


def top_k(model: Predictor, X: np.ndarray, k: int) -> np.ndarray:
    scores = model.predict_proba(X)[:, 1]
    return np.argsort(-scores, kind="stable")[:k]          # stable: ties keep input order


info = ModelInfo("churn", 3, {"auc": 0.81})
print(info, top_k(ConstantModel(0.3), np.zeros((5, 2)), 2))   # ModelInfo(...) [0 1]
```

| Concept | Technical explanation |
|---|---|
| `Protocol` | **Structural typing**: `ConstantModel` satisfies `Predictor` simply by having the method, with no inheritance. It fits ML, where scikit-learn, XGBoost, PyTorch wrappers and your own class all expose `predict`-like methods. Type checkers (`mypy`) verify it. |
| `@dataclass(frozen=True)` | An immutable value object with generated `__init__`, `__eq__`, `__repr__`. Immutability prevents accidental mutation of config or metadata and makes them hashable. |
| `field(default_factory=dict)` | The safe way to give a mutable default. Writing `= {}` would be shared across instances. |
| `np.argsort(-scores, kind="stable")` | Descending order with deterministic tie-breaking. Without it, ties can order differently between runs, which breaks reproducibility tests. |
| `from __future__ import annotations` | Annotations are not evaluated at definition time, so `list[float]` and forward references work on older Pythons. |
| Why type hints in ML | Array shapes and dtypes are the usual bug. Document them in docstrings (`(n_samples, n_features)`), validate at boundaries, and let `mypy` catch the rest. |

### 2.6 Decorators and context managers for ML plumbing

```python
import functools
import random
import time
from contextlib import contextmanager

import numpy as np


def seed_everything(seed: int) -> None:
    """Seed every source of randomness we use. Add torch/tensorflow seeds if present."""
    random.seed(seed)
    np.random.seed(seed)                       # legacy global state used by some libraries
    try:
        import torch

        torch.manual_seed(seed)
        torch.cuda.manual_seed_all(seed)
    except ImportError:
        pass


@contextmanager
def timed(label: str, sink: dict):
    start = time.perf_counter()
    try:
        yield
    finally:
        sink[label] = time.perf_counter() - start


def memoize_by_key(func):
    cache: dict = {}

    @functools.wraps(func)
    def wrapper(key):
        if key not in cache:
            cache[key] = func(key)
        return cache[key]

    wrapper.cache = cache
    return wrapper


@memoize_by_key
def load_model(version):                       # a stand-in: loading is slow, so do it once
    return {"version": version}


timings: dict[str, float] = {}
seed_everything(7)
a = np.random.rand(3)
seed_everything(7)
b = np.random.rand(3)
with timed("sum", timings):
    sum(range(100_000))
print(np.array_equal(a, b), "sum" in timings, load_model(2) is load_model(2))   # True True True
```

| Concept | Technical explanation |
|---|---|
| `seed_everything` | Reproducibility starts with seeding **all** RNGs in play (`random`, NumPy, framework). Set `PYTHONHASHSEED` in the environment for hash-order determinism. GPU training additionally needs deterministic-kernel flags, and may still differ across hardware. |
| Context manager for timing | `try/finally` guarantees the measurement is recorded even if the block raises. Use `time.perf_counter()` for durations. |
| Memoising model loads | Loading weights is expensive. Load **once** at process start and reuse the object. Never load a model inside the request handler. |
| `functools.wraps` | Preserves the wrapped function's name and docstring, which matters for logs and tools. |
| Production variants | `functools.lru_cache`, `cachetools.TTLCache` for feature lookups, and a `retry` decorator with backoff for calls to feature stores and registries. |

### 2.7 Concurrency and the GIL, in an ML context

| Workload | Best tool | Why |
|---|---|---|
| Waiting on I/O: feature store calls, object storage, model registry, HTTP | `asyncio`, or threads | The GIL is released while waiting. Concurrency hides the latency. |
| NumPy, pandas, scikit-learn, PyTorch math | Threads often work | Heavy numeric kernels release the GIL and use multiple cores internally (BLAS). Do not oversubscribe cores. |
| Pure-Python CPU work (custom parsing, feature loops) | `multiprocessing` / `ProcessPoolExecutor` | Separate processes have separate GILs. Data is pickled between them, so pass small inputs. |
| Parallel hyperparameter trials, CV folds | `joblib.Parallel`, `n_jobs=` | Process or thread backends managed for you. |
| Serving many requests | Several worker **processes** (each with its own model copy) plus async handlers | Scales across cores. Use `--workers` and watch memory, since each worker loads the model. |
| Throughput on GPU | **Micro-batching** (section 9.3) | One batched forward pass is far cheaper than many single ones. |

Rules of thumb: cap the thread counts of BLAS libraries (`OMP_NUM_THREADS`, `MKL_NUM_THREADS`) when running several workers on one machine, otherwise N workers × M threads thrash the CPU. Make long-lived workers load models **before** forking when the model is read-only, so memory is shared copy-on-write.

### 2.8 Memory and performance habits

| Habit | Detail |
|---|---|
| Measure first | `time.perf_counter`, `cProfile`, `py-spy` for live processes, `tracemalloc` and `memory_profiler` for memory. |
| Smaller dtypes | `float32`, `int32`, `category`, and `uint8` for images. Often halves memory. |
| Column pruning | Read only needed columns from Parquet (`pd.read_parquet(path, columns=[...])`). |
| Chunked processing | `pd.read_csv(..., chunksize=...)` and generators. |
| Memory mapping | `np.load(path, mmap_mode="r")` and `np.memmap` read large arrays lazily from disk. |
| Avoid copies | Prefer views, `out=` parameters (`np.add(a, b, out=c)`), and in-place ops inside tight loops (with care). |
| Free big objects | `del big; gc.collect()` after use in long-lived processes. Watch reference cycles. |
| Sparse data | `scipy.sparse` for one-hot or bag-of-words matrices (mostly zeros). |
| Pickle carefully | Large pickles are slow and load fully into memory. Consider `joblib` with `mmap_mode`, `safetensors`, ONNX, or Parquet depending on the object. |

---

## 3. Project layout and packaging

```text
churnops/
├── pyproject.toml
├── src/churnops/
│   ├── __init__.py
│   ├── config.py        # typed, validated configuration
│   ├── data.py          # synthetic data, schema contract, data fingerprint
│   ├── features.py      # the ONE feature/model pipeline (shared by train and serve)
│   ├── evaluate.py      # metrics, slice metrics, quality gate
│   ├── train.py         # training orchestration, metadata
│   ├── artifacts.py     # save/load with integrity check
│   ├── registry.py      # versions + stage pointers
│   ├── predictor.py     # online/batch inference wrapper
│   ├── batch.py         # chunked batch scoring
│   ├── drift.py         # PSI, KS, drift report
│   └── cli.py           # command line entry point
└── tests/
    ├── test_data.py  test_train.py  test_registry_predictor.py  test_drift.py  test_cli.py
```

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "churnops"
version = "0.1.0"
description = "Churn model: training, registry, serving and monitoring"
requires-python = ">=3.10"
dependencies = ["numpy>=1.26", "pandas>=2.1", "scikit-learn>=1.4", "scipy>=1.11", "joblib>=1.3"]

[project.optional-dependencies]
serve = ["fastapi>=0.110", "uvicorn[standard]>=0.29", "prometheus-client>=0.20"]
dev = ["pytest>=8", "pytest-cov", "ruff", "mypy"]

[project.scripts]
churnops = "churnops.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

```python
# src/churnops/__init__.py
"""churnops: churn model training, registry, serving and monitoring."""

__version__ = "0.1.0"
```

| Decision | Technical explanation |
|---|---|
| **`src/` layout** | Prevents tests from importing the uncommitted source tree by accident, so tests exercise the **installed** package (what production runs). |
| One module per responsibility | `data`, `features`, `train`, `evaluate` can each be tested alone. Notebooks may import them, but logic never lives only in a notebook. |
| Extras (`serve`, `dev`) | The training image does not need FastAPI, and the serving image does not need pytest. Smaller images and attack surface. |
| `project.scripts` | Creates a `churnops` command that calls `cli:main`, which returns the exit code. |
| Pin in applications | Libraries use ranges. The **deployed** service uses a lock file (`pip-compile`, `uv lock`) so model behaviour does not change when a dependency does. Numeric libraries can change results between versions. |
| Notebooks | Good for exploration. Convert stable logic into modules and keep notebooks thin, since notebooks are hard to test, diff and review. |

---

## 4. Configuration and reproducibility

```python
# src/churnops/config.py
"""Typed, immutable training configuration."""
from __future__ import annotations

import json
import os
from collections.abc import Mapping
from dataclasses import asdict, dataclass, replace
from pathlib import Path
from typing import Any


class ConfigError(ValueError):
    """Raised for invalid configuration."""


@dataclass(frozen=True)
class TrainConfig:
    seed: int = 42
    test_size: float = 0.2
    C: float = 1.0
    max_iter: int = 500
    min_auc: float = 0.65

    def __post_init__(self) -> None:
        if not 0.0 < self.test_size < 1.0:
            raise ConfigError("test_size must be in (0, 1)")
        if self.C <= 0:
            raise ConfigError("C must be > 0")
        if self.max_iter < 1:
            raise ConfigError("max_iter must be >= 1")

    @classmethod
    def from_mapping(cls, data: Mapping[str, Any]) -> TrainConfig:
        unknown = set(data) - set(cls.__dataclass_fields__)
        if unknown:                                   # typos must not be silently ignored
            raise ConfigError(f"unknown config keys: {sorted(unknown)}")
        return cls(**data)

    @classmethod
    def from_file(cls, path: Path) -> TrainConfig:
        return cls.from_mapping(json.loads(path.read_text(encoding="utf-8")))

    def with_env_overrides(self, env: Mapping[str, str] | None = None) -> TrainConfig:
        env = os.environ if env is None else env
        updates: dict[str, Any] = {}
        if "CHURNOPS_SEED" in env:
            updates["seed"] = int(env["CHURNOPS_SEED"])
        if "CHURNOPS_C" in env:
            updates["C"] = float(env["CHURNOPS_C"])
        return replace(self, **updates)               # replace() re-runs __post_init__ validation

    def to_dict(self) -> dict[str, Any]:
        return asdict(self)
```

| Part | Technical explanation |
|---|---|
| `@dataclass(frozen=True)` | Immutable, so config cannot change mid-run, and the exact config can be stored with the model. |
| `__post_init__` validation | Invalid values (a `test_size` of 5) fail **at construction**, with a clear message, before an hour of training. |
| Reject unknown keys | A typo like `learning_rte` would otherwise be silently ignored and you would train with defaults. **Fail loudly on configuration errors.** |
| `replace(...)` | Creates a modified copy and re-validates. This is how you apply overrides to an immutable object. |
| Environment overrides | Containers and CI configure through env vars. Precedence: CLI flags, then env, then file, then defaults. Values are strings, so convert explicitly. |
| `from_file` | Config in a versioned file means runs are reviewable and repeatable. For YAML use `yaml.safe_load`. For richer validation, `pydantic` models give type coercion and error reports. |
| Not Hydra here | Frameworks such as Hydra or OmegaConf add composition and sweeps. The principle is the same: typed config, stored with every run. |

### 4.1 The reproducibility checklist

| Pillar | How |
|---|---|
| **Seeds** | One `seed` in config, passed to the splitter, the model and any sampler (`random_state=`). |
| **Data** | A content **hash** of the exact training data stored in metadata (section 5), or a dataset version from DVC, lakeFS or Delta. |
| **Code** | Git commit SHA stored in metadata (from CI), and a clean working tree in release builds. |
| **Environment** | Lock file plus container image digest. Record library versions in metadata. |
| **Config** | The full config object stored next to the model. |
| **Hardware nondeterminism** | Multithreaded reductions and GPU kernels can change the last digits. Test with tolerances, and enable deterministic modes when you need bit-for-bit repeatability. |

---

## 5. Data: validation, contracts and fingerprints

```python
# src/churnops/data.py
"""Synthetic data, the feature contract, and a data fingerprint."""
from __future__ import annotations

import hashlib

import numpy as np
import pandas as pd

NUMERIC = ["tenure_months", "monthly_charges", "support_calls"]
CATEGORICAL = ["contract", "payment_method"]
FEATURES = NUMERIC + CATEGORICAL
TARGET = "churned"

ALLOWED_VALUES = {
    "contract": {"month", "year", "two_year"},
    "payment_method": {"card", "bank", "cash"},
}
RANGES = {"tenure_months": (0, 120), "monthly_charges": (0, 500), "support_calls": (0, 100)}


class DataValidationError(ValueError):
    """Raised when data violates the contract."""


def make_synthetic(n: int = 3000, seed: int = 0) -> pd.DataFrame:
    rng = np.random.default_rng(seed)
    df = pd.DataFrame(
        {
            "tenure_months": rng.integers(1, 72, n),
            "monthly_charges": rng.normal(70, 25, n).clip(15, 150).round(2),
            "support_calls": rng.poisson(1.5, n),
            "contract": rng.choice(["month", "year", "two_year"], n, p=[0.6, 0.25, 0.15]),
            "payment_method": rng.choice(["card", "bank", "cash"], n),
        }
    )
    logit = (
        -1.8
        - 0.04 * df["tenure_months"]
        + 0.02 * df["monthly_charges"]
        + 0.35 * df["support_calls"]
        + np.where(df["contract"] == "month", 0.9, -0.4)
    )
    p = 1 / (1 + np.exp(-logit))
    df[TARGET] = (rng.random(n) < p).astype(int)
    return df


def validate_features(df: pd.DataFrame) -> list[str]:
    """Return a list of contract violations (empty means valid)."""
    missing = [c for c in FEATURES if c not in df.columns]
    if missing:
        return [f"missing columns: {missing}"]
    problems: list[str] = []
    for col in NUMERIC:
        if not pd.api.types.is_numeric_dtype(df[col]):
            problems.append(f"{col}: expected numeric dtype, got {df[col].dtype}")
            continue
        nulls = int(df[col].isna().sum())
        if nulls:
            problems.append(f"{col}: {nulls} null values")
        low, high = RANGES[col]
        out_of_range = int(((df[col] < low) | (df[col] > high)).sum())
        if out_of_range:
            problems.append(f"{col}: {out_of_range} values outside [{low}, {high}]")
    for col in CATEGORICAL:
        nulls = int(df[col].isna().sum())
        if nulls:
            problems.append(f"{col}: {nulls} null values")
        unexpected = set(df[col].dropna().unique()) - ALLOWED_VALUES[col]
        if unexpected:
            problems.append(f"{col}: unexpected values {sorted(map(str, unexpected))}")
    return problems


def validate_training(df: pd.DataFrame) -> list[str]:
    problems = validate_features(df)
    if TARGET not in df.columns:
        problems.append(f"missing target column: {TARGET}")
    elif not set(df[TARGET].unique()) <= {0, 1}:
        problems.append(f"{TARGET}: must be binary 0/1")
    elif df[TARGET].nunique() < 2:
        problems.append(f"{TARGET}: only one class present")
    if len(df) < 100:
        problems.append(f"too few rows: {len(df)}")
    return problems


def require_valid(problems: list[str]) -> None:
    if problems:
        raise DataValidationError("; ".join(problems))


def dataset_hash(df: pd.DataFrame) -> str:
    """A stable content fingerprint: same data (and column order) gives the same hash."""
    row_hashes = pd.util.hash_pandas_object(df, index=False).to_numpy()
    digest = hashlib.sha256()
    digest.update(",".join(df.columns).encode("utf-8"))
    digest.update(row_hashes.tobytes())
    return digest.hexdigest()
```

| Part | Technical explanation |
|---|---|
| `default_rng(seed)` in the generator | Synthetic data is **deterministic**. Tests and docs get identical data on every run. |
| Constants for columns | One source of truth shared by training, serving and monitoring. Renaming a column is a one-line change, and tests catch every use. |
| `validate_features` returns a **list** | Reports all problems at once instead of failing on the first. The caller decides whether to raise (training) or return HTTP 422 (serving). |
| What to validate | Presence of columns, dtypes, nulls, **ranges**, allowed categories, target values, row counts. Add distribution checks against a reference (section 11). Libraries: `pandera`, `great_expectations`, `pydantic`. |
| Validate at **every boundary** | Raw data on ingest, the training set before fitting, and each request at serving. Garbage in produces confident garbage out. |
| `dataset_hash` | `hash_pandas_object` gives a per-row 64-bit hash (vectorised and fast). Hashing the column names and row hashes yields a fingerprint stored in the model metadata. If someone asks "which data trained this?", you can prove it. |
| Why not hash the CSV file | File formatting (whitespace, row order of a database export) changes the hash without changing the data. Hash the logical content, or use a data-versioning tool for large data. |
| Row order | `hash_pandas_object` is order-sensitive, which is right for a training set (order can matter to some algorithms). Sort first if you need an order-independent identity. |

---

## 6. Features and pipelines (no leakage)

### 6.1 Why one `Pipeline`

```python
# src/churnops/features.py
"""The single feature + model pipeline used for training AND serving."""
from __future__ import annotations

from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

from .config import TrainConfig
from .data import CATEGORICAL, NUMERIC


def build_pipeline(cfg: TrainConfig) -> Pipeline:
    preprocess = ColumnTransformer(
        [
            ("num", StandardScaler(), NUMERIC),
            ("cat", OneHotEncoder(handle_unknown="ignore"), CATEGORICAL),
        ],
        remainder="drop",
    )
    model = LogisticRegression(C=cfg.C, max_iter=cfg.max_iter, random_state=cfg.seed)
    return Pipeline([("preprocess", preprocess), ("model", model)])
```

| Part | Technical explanation |
|---|---|
| `Pipeline` | Chains preprocessing and the model into **one estimator** with `fit` and `predict_proba`. Fitting learns scaler means and encoder categories **from the training data only**. The saved artifact is the whole pipeline, so serving applies the identical transformation. This removes training/serving skew by construction. |
| `ColumnTransformer` | Applies different transformers to different columns by **name**, which is robust to column reordering (index-based code breaks silently). |
| `StandardScaler` | Learns mean and standard deviation on the training split. Test and serving data are transformed with those stored values. |
| `OneHotEncoder(handle_unknown="ignore")` | A category unseen in training becomes an all-zero row instead of a crash. Pair it with validation so unseen values are also **logged**. |
| `remainder="drop"` | Extra columns (IDs, the target) never reach the model, which prevents accidental leakage of an ID or label column. |
| `random_state=cfg.seed` | Even deterministic solvers accept it. Always pass it where an algorithm has randomness. |
| Gradient boosting | Swap `LogisticRegression` for `HistGradientBoostingClassifier` (handles missing values and categories natively). The pipeline contract stays the same. |
| Version note | scikit-learn 1.10 deprecates `LogisticRegression(C=...)` in favour of `alpha = 1 / C` (a `FutureWarning`, removal planned for 1.14). The guide keeps `C` because it works on every release from 1.4. Pin your version, and update the call when you upgrade. This is why environments are locked. |

### 6.2 Data leakage: the most expensive bug in ML

```python
import numpy as np
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import Pipeline

rng = np.random.default_rng(0)
X = rng.normal(size=(100, 1000))          # pure noise features
y = rng.integers(0, 2, 100)               # random labels: no signal exists

# WRONG: pick the 20 "best" features using ALL the data, then cross-validate
X_leaky = SelectKBest(f_classif, k=20).fit_transform(X, y)
leaky = cross_val_score(LogisticRegression(max_iter=1000), X_leaky, y, cv=5).mean()

# RIGHT: selection happens INSIDE each training fold
pipe = Pipeline([("select", SelectKBest(f_classif, k=20)), ("clf", LogisticRegression(max_iter=1000))])
honest = cross_val_score(pipe, X, y, cv=5).mean()

print(f"leaky={leaky:.2f} honest={honest:.2f}")        # leaky is far above 0.5, honest is about 0.5
print(leaky > honest + 0.1)                            # True
```

| Concept | Technical explanation |
|---|---|
| What happened | The labels are random, so a correct estimate is about 0.5. Selecting features with the **full** dataset lets information from the validation rows influence the model, so the score looks great but is meaningless. |
| The rule | **Anything learned from data (scaling, imputation, encoding, selection, PCA, target encoding, resampling) must be fitted on the training fold only.** Putting it inside a `Pipeline` enforces that, because `cross_val_score` refits the whole pipeline per fold. |
| Other leakage sources | A feature computed from the future (a "cancellation reason" column), group leakage (the same customer in train and test: use `GroupKFold`), time leakage (random split on temporal data: use a time split or `TimeSeriesSplit`), duplicates across splits, and target-derived features. |
| Detection | A suspiciously high score, one feature with dominant importance, a large gap between offline and production performance. |
| Production symptom | "Great in the notebook, poor after launch" is leakage or skew until proven otherwise. |

### 6.3 A custom transformer that is safe in a pipeline

```python
import numpy as np
import pandas as pd
from sklearn.base import BaseEstimator, TransformerMixin
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler


class LogClip(BaseEstimator, TransformerMixin):
    """log1p transform with an upper clip learned from the training data."""

    def __init__(self, quantile: float = 0.99) -> None:
        self.quantile = quantile                       # constructor stores params ONLY

    def fit(self, X, y=None):
        X = np.asarray(X, dtype=float)
        self.upper_ = np.quantile(X, self.quantile, axis=0)   # learned attribute ends with "_"
        return self

    def transform(self, X):
        X = np.asarray(X, dtype=float)
        return np.log1p(np.minimum(X, self.upper_))    # uses stored statistics, never recomputed


train = pd.DataFrame({"calls": [0, 1, 2, 3, 1000]})
new = pd.DataFrame({"calls": [5, 500000]})
pipe = Pipeline([("logclip", LogClip(0.8)), ("scale", StandardScaler())]).fit(train)
out = pipe.transform(new)
print(out.shape, bool(np.isfinite(out).all()))         # (2, 1) True   (the huge value was clipped)
print(pipe.get_params()["logclip__quantile"])          # 0.8
```

| Convention | Technical explanation |
|---|---|
| Inherit `BaseEstimator` and `TransformerMixin` | `BaseEstimator` supplies `get_params`/`set_params` (needed for grid search and cloning). `TransformerMixin` supplies `fit_transform`. |
| `__init__` only stores parameters | No logic and no data access. `clone()` rebuilds the object from `get_params()`. |
| Learned state ends with `_` | `upper_` is a fitted attribute. The convention lets scikit-learn tell fitted from unfitted objects (`check_is_fitted`). |
| `transform` must not look at its input's statistics | It uses only the stored `upper_`. Recomputing the quantile on the batch at serving time would make a prediction depend on the other rows in the batch, which is a skew bug. |
| Returns an array | Keep shapes consistent. Test with `sklearn.utils.estimator_checks.check_estimator` for library-grade transformers. |

---

## 7. Training, evaluation and quality gates

### 7.1 Metrics and gates

```python
# src/churnops/evaluate.py
"""Metrics, per-slice metrics and the release quality gate."""
from __future__ import annotations

import numpy as np
import pandas as pd
from sklearn.metrics import average_precision_score, brier_score_loss, f1_score, roc_auc_score


class QualityGateError(RuntimeError):
    """Raised when a candidate model does not meet release criteria."""


def compute_metrics(y_true, proba, threshold: float = 0.5) -> dict[str, float]:
    y_true = np.asarray(y_true)
    proba = np.asarray(proba, dtype=float)
    pred = (proba >= threshold).astype(int)
    return {
        "roc_auc": float(roc_auc_score(y_true, proba)),
        "pr_auc": float(average_precision_score(y_true, proba)),
        "brier": float(brier_score_loss(y_true, proba)),
        "f1": float(f1_score(y_true, pred, zero_division=0)),
        "positive_rate": float(pred.mean()),
        "n": int(len(y_true)),
    }


def slice_metrics(df: pd.DataFrame, y_true, proba, by: str, min_rows: int = 30) -> dict[str, float | None]:
    """ROC-AUC per value of a column. None when a slice is too small or single-class."""
    y_true = np.asarray(y_true)
    proba = np.asarray(proba, dtype=float)
    result: dict[str, float | None] = {}
    for value, idx in df.groupby(by, observed=True).indices.items():
        y_slice = y_true[idx]
        if len(idx) < min_rows or len(np.unique(y_slice)) < 2:
            result[str(value)] = None
        else:
            result[str(value)] = float(roc_auc_score(y_slice, proba[idx]))
    return result


def check_gate(
    metrics: dict[str, float],
    min_auc: float,
    baseline: dict[str, float] | None = None,
    max_regression: float = 0.01,
) -> list[str]:
    """Return reasons the candidate must NOT be released (empty means pass)."""
    reasons = []
    if metrics["roc_auc"] < min_auc:
        reasons.append(f"roc_auc {metrics['roc_auc']:.3f} is below the minimum {min_auc:.3f}")
    if baseline is not None and metrics["roc_auc"] < baseline["roc_auc"] - max_regression:
        reasons.append(
            f"roc_auc {metrics['roc_auc']:.3f} regressed more than {max_regression} "
            f"from production {baseline['roc_auc']:.3f}"
        )
    return reasons
```

| Part | Technical explanation |
|---|---|
| **ROC-AUC** | The probability that a random positive scores above a random negative. Threshold-free and ranking-based, but it can look good on heavily imbalanced data. |
| **PR-AUC** (`average_precision`) | Focuses on the positive class. More informative than ROC-AUC when positives are rare. |
| **Brier score** | Mean squared error of the probabilities. Measures **calibration** as well as ranking. If you use probabilities for decisions (expected cost), calibration matters. |
| **F1 at a threshold** | Depends on a threshold. In production choose the threshold from business cost or a capacity limit (top 5 percent), not a default 0.5. |
| `zero_division=0` | A defined result when there are no predicted positives, instead of a warning or `nan`. |
| `slice_metrics` | A good global metric can hide a bad segment (a region, a device type). Always evaluate on important slices, and ignore tiny or single-class slices rather than reporting noise. |
| `groupby(...).indices` | Gives positional row indices per group, so we can index NumPy arrays directly. |
| **Quality gate** | A pure function returning *reasons*. CI turns a non-empty list into a failed build. The **relative** check protects against regressions even when the absolute minimum still passes. |
| Why return reasons, not bool | Humans need to know why a model was blocked. |

### 7.2 Training orchestration

```python
# src/churnops/train.py
"""Train a candidate model and describe it (metrics + provenance metadata)."""
from __future__ import annotations

import os
import platform
from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Any

import numpy as np
import pandas as pd
import sklearn
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline

from .config import TrainConfig
from .data import FEATURES, TARGET, dataset_hash, require_valid, validate_training
from .evaluate import compute_metrics
from .features import build_pipeline


@dataclass(frozen=True)
class TrainResult:
    pipeline: Pipeline
    metrics: dict[str, float]
    metadata: dict[str, Any]


def train(df: pd.DataFrame, cfg: TrainConfig) -> TrainResult:
    require_valid(validate_training(df))                 # fail fast on bad data

    X, y = df[FEATURES], df[TARGET]
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=cfg.test_size, stratify=y, random_state=cfg.seed
    )

    pipeline = build_pipeline(cfg)
    pipeline.fit(X_train, y_train)                        # preprocessing learned on TRAIN only
    proba = pipeline.predict_proba(X_test)[:, 1]
    metrics = compute_metrics(y_test, proba)

    metadata = {
        "config": cfg.to_dict(),
        "metrics": metrics,
        "features": FEATURES,
        "data_hash": dataset_hash(df),
        "n_rows": int(len(df)),
        "positive_rate": float(y.mean()),
        "created_at": datetime.now(timezone.utc).isoformat(),
        "git_sha": os.environ.get("GIT_SHA", "unknown"),
        "versions": {
            "python": platform.python_version(),
            "numpy": np.__version__,
            "pandas": pd.__version__,
            "scikit_learn": sklearn.__version__,
        },
    }
    return TrainResult(pipeline, metrics, metadata)
```

| Part | Technical explanation |
|---|---|
| `require_valid(...)` first | The cheapest possible failure. Validate before spending compute. |
| `X, y = df[FEATURES], df[TARGET]` | Select features **explicitly by name**. Training on "all columns but the target" is how IDs and leaky columns slip in. |
| `stratify=y` | Keeps the class ratio equal in both splits. Important for imbalanced data, or small test sets can have too few positives. |
| `random_state=cfg.seed` | The split is reproducible. For time-ordered data replace this split with a cut-off date. |
| Fit on `X_train` only | The `Pipeline` learns scaling and encoding from training data. Test data only passes through `transform`. |
| `predict_proba(...)[:, 1]` | Column 1 is the probability of the positive class. Confirm with `classes_`. |
| `TrainResult` frozen dataclass | A small, typed return object rather than a loose tuple or dict. |
| **Metadata is part of the product** | Config, data hash, metrics, git SHA, library versions, timestamp. It answers audit questions and enables rollback and debugging months later. |
| `datetime.now(timezone.utc)` | Timezone-aware UTC. Naive local times cause ambiguity across machines. |
| No I/O here | `train` takes a DataFrame and returns objects. Reading data and saving artifacts happen in the caller, so this function is easy to test. |

---

## 8. Artifacts, experiment tracking and a model registry

### 8.1 Saving and loading with an integrity check

```python
# src/churnops/artifacts.py
"""Persist a model plus its metadata; verify integrity on load."""
from __future__ import annotations

import hashlib
import json
import os
import tempfile
from pathlib import Path
from typing import Any

import joblib
from sklearn.pipeline import Pipeline

MODEL_FILE = "model.joblib"
META_FILE = "metadata.json"


class ArtifactError(RuntimeError):
    """Raised when an artifact is missing or fails its integrity check."""


def _sha256(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        while chunk := fh.read(1024 * 1024):          # stream: do not load a big file into memory
            digest.update(chunk)
    return digest.hexdigest()


def _atomic_write_text(path: Path, text: str) -> None:
    fd, tmp = tempfile.mkstemp(dir=path.parent, suffix=".tmp")
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as fh:
            fh.write(text)
        os.replace(tmp, path)                          # atomic on the same filesystem
    except BaseException:
        os.unlink(tmp)
        raise


def save_artifact(pipeline: Pipeline, metadata: dict[str, Any], out_dir: Path) -> Path:
    out_dir.mkdir(parents=True, exist_ok=True)
    model_path = out_dir / MODEL_FILE
    joblib.dump(pipeline, model_path)
    meta = dict(metadata, model_sha256=_sha256(model_path))
    _atomic_write_text(out_dir / META_FILE, json.dumps(meta, indent=2, sort_keys=True))
    return out_dir


def load_artifact(path: Path) -> tuple[Pipeline, dict[str, Any]]:
    model_path, meta_path = path / MODEL_FILE, path / META_FILE
    if not model_path.exists() or not meta_path.exists():
        raise ArtifactError(f"incomplete artifact in {path}")
    meta = json.loads(meta_path.read_text(encoding="utf-8"))
    if _sha256(model_path) != meta.get("model_sha256"):
        raise ArtifactError(f"checksum mismatch for {model_path}: file is corrupted or was modified")
    return joblib.load(model_path), meta               # only load artifacts you produced and verified
```

| Part | Technical explanation |
|---|---|
| Two files: model + `metadata.json` | The metadata is readable without loading the model (for registries, dashboards and audits). |
| `sha256` stored in metadata | Detects corruption, partial uploads and tampering **before** deserialising. |
| **Pickle security** | `joblib`/`pickle` can execute arbitrary code on load. **Never load an artifact from an untrusted source.** Verify the checksum, restrict write access to the registry, and prefer safer formats where possible (ONNX for portable inference, `safetensors` for tensors, XGBoost/LightGBM native formats). |
| Streaming hash | Reading in 1 MiB chunks keeps memory flat for multi-GB models. |
| Atomic metadata write | A reader never sees a half-written JSON file. The model file is written first, and the metadata (which references it) last, so a visible metadata file implies a complete model. |
| `sort_keys`, `indent` | Deterministic, diff-friendly metadata. |
| Version compatibility | A pickle made with scikit-learn 1.4 may not load on 1.7. Store versions in metadata and pin the serving image to the training versions (or export to ONNX). |

### 8.2 Experiment tracking (MLflow; needs `mlflow`, syntax-checked only)

```python
import mlflow
import mlflow.sklearn
import pandas as pd

from churnops.config import TrainConfig
from churnops.data import dataset_hash, make_synthetic
from churnops.train import train


def run_experiment(cfg: TrainConfig, df: pd.DataFrame, experiment: str = "churn") -> str:
    mlflow.set_experiment(experiment)
    with mlflow.start_run(run_name=f"logreg-C{cfg.C}-seed{cfg.seed}") as run:
        mlflow.log_params(cfg.to_dict())
        mlflow.set_tags({"data_hash": dataset_hash(df), "stage": "dev"})

        result = train(df, cfg)

        mlflow.log_metrics({k: v for k, v in result.metrics.items() if k != "n"})
        mlflow.sklearn.log_model(result.pipeline, artifact_path="model", registered_model_name="churn")
        return run.info.run_id


if __name__ == "__main__":
    data = make_synthetic()
    for c in (0.1, 1.0, 10.0):                         # a tiny sweep: each run is tracked and comparable
        run_experiment(TrainConfig(C=c), data)
```

| Part | Technical explanation |
|---|---|
| What tracking gives you | For every run: parameters, metrics, artifacts, code version and tags, stored centrally and **comparable**. Without it, "which model is in production and how did we train it?" has no answer. |
| `start_run` context manager | Opens and closes a run even on exceptions (status is recorded as failed). |
| `log_params` / `log_metrics` | Inputs and outputs of the experiment. Log metrics with a `step` for training curves. |
| Tags | Searchable metadata (data hash, stage, git SHA). |
| `registered_model_name` | Creates a new **version** in the MLflow Model Registry, with stages or aliases (`champion`, `challenger`) for promotion. |
| Alternatives | Weights & Biases, Neptune, SageMaker Experiments, Vertex AI, or a file or database log. The concept matters more than the tool. |
| Reproducing a result | Re-run with the logged params, data hash and git SHA, and expect equal metrics within tolerance. |

### 8.3 A minimal file-based registry (to understand what registries do)

```python
# src/churnops/registry.py
"""A tiny model registry: immutable versions plus movable stage pointers."""
from __future__ import annotations

import json
import os
import re
import shutil
import tempfile
from pathlib import Path

_VERSION_DIR = re.compile(r"^v(\d+)$")


class RegistryError(KeyError):
    """Raised for unknown models, versions or stages."""


class Registry:
    def __init__(self, root: Path) -> None:
        self.root = Path(root)
        self.root.mkdir(parents=True, exist_ok=True)

    def _model_dir(self, name: str) -> Path:
        return self.root / name

    def versions(self, name: str) -> list[int]:
        model_dir = self._model_dir(name)
        if not model_dir.exists():
            return []
        found = (_VERSION_DIR.match(p.name) for p in model_dir.iterdir() if p.is_dir())
        return sorted(int(m.group(1)) for m in found if m)

    def register(self, name: str, artifact_dir: Path) -> int:
        version = max(self.versions(name), default=0) + 1
        shutil.copytree(artifact_dir, self._model_dir(name) / f"v{version}")   # immutable once written
        return version

    def _stages_path(self, name: str) -> Path:
        return self._model_dir(name) / "stages.json"

    def stages(self, name: str) -> dict[str, int]:
        path = self._stages_path(name)
        return json.loads(path.read_text(encoding="utf-8")) if path.exists() else {}

    def promote(self, name: str, version: int, stage: str = "production") -> None:
        if version not in self.versions(name):
            raise RegistryError(f"{name} has no version {version}")
        stages = {**self.stages(name), stage: version}
        fd, tmp = tempfile.mkstemp(dir=self._model_dir(name), suffix=".tmp")
        with os.fdopen(fd, "w", encoding="utf-8") as fh:
            json.dump(stages, fh, sort_keys=True)
        os.replace(tmp, self._stages_path(name))          # the pointer flips atomically

    def resolve(self, name: str, stage: str = "production") -> Path:
        stages = self.stages(name)
        if stage not in stages:
            raise RegistryError(f"{name} has no '{stage}' stage")
        return self._model_dir(name) / f"v{stages[stage]}"
```

| Part | Technical explanation |
|---|---|
| **Immutable versions** | `v1`, `v2`, ... are never edited. A change is always a new version, so any version can be reproduced and audited. |
| **Stage pointers** | `staging` and `production` are *names pointing at a version*. Promotion and rollback only move a pointer, with no copying and no downtime. |
| Atomic pointer flip | `os.replace` swaps the pointer file in one step. A serving process reading it sees the old or the new value, never a mix. |
| Resolve at load time | Serving asks "give me `churn@production`", so a rollback needs no code or image change (only a reload). |
| Validation in `promote` | You cannot point production at a version that does not exist. |
| Race conditions | Two simultaneous `register` calls could pick the same number. Real registries (MLflow, SageMaker, Vertex) use a database with transactions. For a file registry, use a lock or an atomic `mkdir`. |
| What real registries add | Lineage (run, data and code links), approval workflows, aliases, access control, webhooks that trigger deployment, and model cards. |

---

## 9. Serving: online inference

### 9.1 The predictor wrapper (framework-independent)

```python
# src/churnops/predictor.py
"""Inference wrapper: validate input, apply the saved pipeline, attach provenance."""
from __future__ import annotations

from typing import Any

import pandas as pd
from sklearn.pipeline import Pipeline

from .artifacts import load_artifact
from .data import FEATURES, require_valid, validate_features
from .registry import Registry


class Predictor:
    def __init__(self, pipeline: Pipeline, metadata: dict[str, Any], version: int | str = "local") -> None:
        self.pipeline = pipeline
        self.metadata = metadata
        self.version = version

    @classmethod
    def from_registry(cls, registry: Registry, name: str, stage: str = "production") -> Predictor:
        path = registry.resolve(name, stage)
        pipeline, metadata = load_artifact(path)
        return cls(pipeline, metadata, version=int(path.name.lstrip("v")))

    def predict(self, records: list[dict[str, Any]]) -> list[dict[str, Any]]:
        if not records:
            return []
        frame = pd.DataFrame.from_records(records)
        require_valid(validate_features(frame))            # same contract as training
        proba = self.pipeline.predict_proba(frame[FEATURES])[:, 1]
        return [
            {"churn_probability": round(float(p), 6), "model_version": self.version} for p in proba
        ]
```

| Part | Technical explanation |
|---|---|
| Separate from the web framework | The same class serves REST, batch jobs, streaming consumers and tests. HTTP is only a thin adapter. |
| Validate every request | Training-time validation is not enough. Callers send nulls, strings and out-of-range numbers. Validation returns a clean 4xx instead of a wrong score or a 500. |
| `frame[FEATURES]` | Selects and **orders** columns exactly as in training. Extra fields in the request are ignored. |
| Version in every response | Lets you trace any prediction to a model, which is essential for debugging, audits and A/B analysis. |
| `from_registry(..., stage)` | The service starts from a **stage**, so promotion and rollback do not change code. |
| Empty list | Returns early, because scikit-learn raises on empty input. Decide explicitly how edge cases behave. |

### 9.2 REST service (needs `fastapi`; syntax-checked only)

```python
# src/churnops/serve.py
"""FastAPI adapter around Predictor."""
from __future__ import annotations

import os
import time
from contextlib import asynccontextmanager
from pathlib import Path
from typing import Literal

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

from .data import DataValidationError
from .predictor import Predictor
from .registry import Registry

state: dict[str, Predictor] = {}


@asynccontextmanager
async def lifespan(app: FastAPI):
    registry = Registry(Path(os.environ["MODEL_REGISTRY"]))
    state["predictor"] = Predictor.from_registry(
        registry, os.environ.get("MODEL_NAME", "churn"), os.environ.get("MODEL_STAGE", "production")
    )                                                     # load ONCE at startup
    yield
    state.clear()


app = FastAPI(title="churnops", lifespan=lifespan)


class Customer(BaseModel):
    tenure_months: int = Field(ge=0, le=120)
    monthly_charges: float = Field(ge=0, le=500)
    support_calls: int = Field(ge=0, le=100)
    contract: Literal["month", "year", "two_year"]
    payment_method: Literal["card", "bank", "cash"]


class PredictRequest(BaseModel):
    customers: list[Customer] = Field(min_length=1, max_length=256)


class Prediction(BaseModel):
    churn_probability: float
    model_version: int | str


class PredictResponse(BaseModel):
    predictions: list[Prediction]
    latency_ms: float


@app.get("/healthz")
def healthz() -> dict[str, str]:
    return {"status": "ok"}                               # liveness: the process is up


@app.get("/readyz")
def readyz() -> dict[str, str]:
    if "predictor" not in state:
        raise HTTPException(status_code=503, detail="model not loaded")
    return {"status": "ready", "model_version": str(state["predictor"].version)}


@app.post("/predict", response_model=PredictResponse)
def predict(req: PredictRequest) -> PredictResponse:     # plain def: runs in a worker thread
    start = time.perf_counter()
    try:
        preds = state["predictor"].predict([c.model_dump() for c in req.customers])
    except DataValidationError as exc:
        raise HTTPException(status_code=422, detail=str(exc)) from exc
    return PredictResponse(predictions=preds, latency_ms=(time.perf_counter() - start) * 1000)
```

```bash
MODEL_REGISTRY=/models uvicorn churnops.serve:app --host 0.0.0.0 --port 8080 --workers 2
```

| Part | Technical explanation |
|---|---|
| `lifespan` | Runs startup and shutdown logic once per worker process. **The model is loaded here, never per request** (loading takes seconds, and a request should take milliseconds). |
| Pydantic models | Declarative request validation: types, ranges, allowed values. Bad input produces a structured 422 before any model code runs. `max_length=256` bounds the request size (protects memory and latency). |
| `def predict` (not `async def`) | `predict_proba` is CPU-bound and blocking. In an `async def`, it would **freeze the event loop** and stall every request. A plain `def` runs in FastAPI's thread pool. Use `async def` only when the body awaits I/O. |
| `/healthz` vs `/readyz` | **Liveness** says "restart me if this fails". **Readiness** says "send me traffic only when this passes". The model must be loaded before readiness succeeds, or Kubernetes will route requests to a pod that cannot answer. |
| `--workers 2` | Multiple processes use multiple cores, but each loads its own model copy. Size memory accordingly, and cap BLAS threads. |
| Response includes version and latency | Observability for free. |
| Typical extras | Request IDs, structured logging, a Prometheus `/metrics` endpoint, authentication, rate limits, timeouts, and a circuit-breaker for downstream feature stores. |
| Alternatives | BentoML, Ray Serve, TorchServe, KServe, Triton, SageMaker endpoints. Use a model server when you need GPU batching, multi-model hosting or standard protocols. |

### 9.3 Micro-batching: raise throughput without hurting latency

```python
import asyncio
from collections.abc import Callable
from contextlib import suppress


class MicroBatcher:
    """Group concurrent single requests into one batched model call."""

    def __init__(self, predict_batch: Callable[[list], list], max_batch: int = 8, max_wait: float = 0.01) -> None:
        self.predict_batch = predict_batch
        self.max_batch = max_batch
        self.max_wait = max_wait
        self._queue: asyncio.Queue = asyncio.Queue()
        self._task: asyncio.Task | None = None

    async def start(self) -> None:
        self._task = asyncio.create_task(self._run())

    async def stop(self) -> None:
        assert self._task is not None
        self._task.cancel()
        with suppress(asyncio.CancelledError):
            await self._task

    async def submit(self, item):
        future = asyncio.get_running_loop().create_future()
        await self._queue.put((item, future))
        return await future                                   # resolved when its batch finishes

    async def _run(self) -> None:
        loop = asyncio.get_running_loop()
        while True:
            batch = [await self._queue.get()]                 # block for the first item
            deadline = loop.time() + self.max_wait
            while len(batch) < self.max_batch:                # then collect more until full or out of time
                remaining = deadline - loop.time()
                if remaining <= 0:
                    break
                try:
                    batch.append(await asyncio.wait_for(self._queue.get(), remaining))
                except asyncio.TimeoutError:
                    break
            try:
                results = self.predict_batch([item for item, _ in batch])
                for (_, fut), result in zip(batch, results, strict=True):
                    if not fut.done():
                        fut.set_result(result)
            except Exception as exc:                          # one bad batch must not kill the loop
                for _, fut in batch:
                    if not fut.done():
                        fut.set_exception(exc)


batch_sizes: list[int] = []


def fake_model(items: list[int]) -> list[int]:
    batch_sizes.append(len(items))
    return [i * i for i in items]


async def main() -> None:
    batcher = MicroBatcher(fake_model, max_batch=8, max_wait=0.02)
    await batcher.start()
    results = await asyncio.gather(*(batcher.submit(i) for i in range(20)))
    await batcher.stop()
    print(results[:5], sum(batch_sizes), max(batch_sizes) <= 8, len(batch_sizes) < 20)
    # [0, 1, 4, 9, 16] 20 True True


asyncio.run(main())
```

| Part | Technical explanation |
|---|---|
| The problem | A GPU (or vectorised CPU model) takes almost the same time for 1 or 32 inputs. Serving one request per call wastes most of the hardware. |
| The idea | Hold the first request for a **short window** (`max_wait`), gather whatever arrives, run one batch, then hand each caller its own result. You trade a few milliseconds of latency for a large throughput gain. |
| Two limits | `max_batch` bounds memory and tail latency. `max_wait` bounds the added delay. Tune both from measurements (p50, p99, throughput). |
| `Future` per request | `submit` returns a future that the batch loop resolves. Callers simply `await` it. |
| `zip(..., strict=True)` | Raises if the model returned the wrong number of results, which catches a whole class of silent misalignment bugs. |
| Error isolation | An exception sets the exception on **every** future of that batch and the loop continues. Without this, one bad input hangs all callers. |
| `if not fut.done()` | A client may have timed out and cancelled its future. Setting a result on a cancelled future raises, so check first. |
| Real systems | Triton, TorchServe, vLLM and Ray Serve implement dynamic or continuous batching with the same idea. |

### 9.4 Latency and reliability checklist

| Technique | Detail |
|---|---|
| Load once, warm up | Run a dummy prediction at startup so the first user request does not pay for lazy initialisation. |
| Fast serialisation | Avoid converting between pandas and Python objects repeatedly. Use NumPy arrays internally. |
| Timeouts everywhere | On feature-store and registry calls. A missing timeout turns a slow dependency into an outage. |
| Fallbacks | If the model or a feature is unavailable, return a safe default (a rule-based score) and increment a counter. |
| Caching | Cache features or repeated predictions with a TTL. Make cache keys include the **model version**. |
| Bounded concurrency | Limit in-flight requests (semaphore or server limits), so overload becomes quick 429/503 responses instead of a queue that grows forever. |
| Smaller models | Quantisation, pruning, distillation, ONNX Runtime. Often a 2 to 4 times speed-up with small quality loss, so verify with the quality gate. |
| Autoscaling | Scale on CPU, request rate or queue depth. For GPU services scale on utilisation or pending requests. |

---

## 10. Batch inference and orchestration

### 10.1 Chunked batch scoring

```python
# src/churnops/batch.py
"""Score a large CSV in chunks with constant memory."""
from __future__ import annotations

import os
from pathlib import Path

import pandas as pd

from .predictor import Predictor


def score_csv(predictor: Predictor, in_path: Path, out_path: Path, chunksize: int = 10_000) -> int:
    tmp = out_path.with_suffix(out_path.suffix + ".tmp")
    rows = 0
    try:
        with tmp.open("w", encoding="utf-8", newline="") as fh:
            for i, chunk in enumerate(pd.read_csv(in_path, chunksize=chunksize)):
                preds = pd.DataFrame(predictor.predict(chunk.to_dict("records")), index=chunk.index)
                chunk.join(preds).to_csv(fh, header=(i == 0), index=False)
                rows += len(chunk)
        os.replace(tmp, out_path)                         # consumers never see a partial output file
    except BaseException:
        tmp.unlink(missing_ok=True)
        raise
    return rows
```

| Part | Technical explanation |
|---|---|
| `read_csv(chunksize=...)` | Returns an iterator of DataFrames, so memory stays proportional to the chunk size, not to the file. |
| Reuse `Predictor` | The batch path runs the **same** validation and pipeline as online serving. |
| Header only for the first chunk | Appending later chunks to one handle gives a valid single CSV. |
| Write to a temp file, then `os.replace` | The output appears atomically. A crashed job never leaves a half-written file that downstream jobs mistake for complete. |
| Idempotency | Re-running the job overwrites the same output path. Include the run date or partition in the path so reruns and backfills are safe. |
| Scale-out | For billions of rows, partition by key or date and run partitions in parallel (Spark, Ray, Dask, Kubernetes Jobs, SageMaker Batch Transform). The per-partition code stays this simple. |
| Format | Prefer Parquet over CSV for typed, compressed, column-pruned storage. |

### 10.2 A minimal DAG runner (what an orchestrator does)

```python
import time
from collections.abc import Callable
from dataclasses import dataclass
from graphlib import TopologicalSorter
from typing import Any


@dataclass
class TaskResult:
    status: str                      # success | failed | upstream_failed
    value: Any = None
    error: str | None = None
    attempts: int = 0


def run_dag(
    tasks: dict[str, Callable[[dict[str, Any]], Any]],
    deps: dict[str, set[str]],
    retries: int = 1,
    sleep: Callable[[float], None] = time.sleep,
) -> dict[str, TaskResult]:
    results: dict[str, TaskResult] = {}
    for name in TopologicalSorter(deps).static_order():          # raises CycleError on cycles
        upstream = deps.get(name, set())
        if any(results[u].status != "success" for u in upstream):
            results[name] = TaskResult("upstream_failed")          # do not run on bad inputs
            continue
        inputs = {u: results[u].value for u in upstream}
        for attempt in range(1, retries + 2):
            try:
                results[name] = TaskResult("success", tasks[name](inputs), None, attempt)
                break
            except Exception as exc:
                if attempt == retries + 1:
                    results[name] = TaskResult("failed", None, repr(exc), attempt)
                else:
                    sleep(0)                                       # real code: exponential backoff
    return results


calls = {"train": 0}


def train_task(inputs):
    calls["train"] += 1
    if calls["train"] == 1:
        raise ConnectionError("feature store timeout")            # a transient failure
    return {"auc": 0.81, "rows": inputs["validate"]["rows"]}


tasks = {
    "validate": lambda _: {"rows": 3000},
    "train": train_task,
    "evaluate": lambda i: i["train"]["auc"] >= 0.65,
    "register": lambda i: f"v1 registered (gate passed: {i['evaluate']})",
}
deps = {"validate": set(), "train": {"validate"}, "evaluate": {"train"}, "register": {"evaluate"}}

ok = run_dag(tasks, deps, retries=1)
print({k: (v.status, v.attempts) for k, v in ok.items()})
# {'validate': ('success', 1), 'train': ('success', 2), 'evaluate': ('success', 1), 'register': ('success', 1)}

bad = run_dag({**tasks, "validate": lambda _: 1 / 0}, deps, retries=0)
print({k: v.status for k, v in bad.items()})
# {'validate': 'failed', 'train': 'upstream_failed', 'evaluate': 'upstream_failed', 'register': 'upstream_failed'}
```

| Concept | Technical explanation |
|---|---|
| DAG | A **directed acyclic graph** of tasks. Edges mean "B needs A's output". `graphlib.TopologicalSorter` orders tasks so dependencies run first, and raises `CycleError` on a cycle. |
| Retries | Transient failures (timeouts, 5xx) deserve automatic retries with backoff. Deterministic failures (bad data) do not, so classify errors. |
| `upstream_failed` | A task whose input failed is **skipped, not run** (Airflow uses the same state name). Running training on missing data is worse than stopping. |
| Data passing | Tasks receive upstream **outputs**. In real orchestrators, pass small metadata (paths, ids), not data, and store large outputs in object storage. |
| Injectable `sleep` | Tests run instantly. Same trick as the retry helper in core Python. |
| What orchestrators add | Scheduling, parallelism, backfills, state storage, UIs, alerts, resource requests, and secrets. The model is exactly this graph. |

### 10.3 The same pipeline in Airflow (needs `apache-airflow`; syntax-checked only)

```python
from datetime import datetime, timedelta

from airflow.decorators import dag, task


@dag(
    schedule="0 2 * * *",
    start_date=datetime(2025, 1, 1),
    catchup=False,
    max_active_runs=1,
    default_args={"retries": 2, "retry_delay": timedelta(minutes=5), "retry_exponential_backoff": True},
    tags=["ml", "churn"],
)
def churn_training():
    @task
    def validate(ds=None) -> dict:
        # read the partition for run date `ds`, run the data contract, return only metadata
        return {"partition": ds, "rows": 3000, "data_hash": "abc123"}

    @task
    def train_model(info: dict) -> dict:
        from churnops.config import TrainConfig
        from churnops.data import make_synthetic
        from churnops.train import train

        result = train(make_synthetic(info["rows"]), TrainConfig())
        return {"metrics": result.metrics, "data_hash": info["data_hash"]}

    @task
    def gate_and_register(trained: dict) -> str:
        from churnops.evaluate import check_gate

        reasons = check_gate(trained["metrics"], min_auc=0.65)
        if reasons:
            raise ValueError("; ".join(reasons))          # fails the run, keeps production untouched
        return "registered"

    gate_and_register(train_model(validate()))


churn_training()
```

| Part | Technical explanation |
|---|---|
| `catchup=False` | Do not create a run for every missed interval since `start_date`. Set it deliberately. |
| `max_active_runs=1` | Prevents overlapping training runs that would race on the same outputs. |
| `ds` | The logical run date. **Parameterise work by logical date**, not "now", so retries and backfills reprocess the right partition and are idempotent. |
| Return only small metadata | Values passed between tasks go through the metadata database (XCom). Pass paths and ids, not DataFrames. |
| Imports inside tasks | Keeps DAG parsing fast, because the scheduler re-parses DAG files constantly. |
| Raising in the gate task | Fails the run visibly, triggers alerts, and leaves the production model unchanged. |
| Alternatives | Kubeflow Pipelines, Argo Workflows, Prefect, Dagster, Metaflow, SageMaker Pipelines, Vertex AI Pipelines. Same graph model. |

---

## 11. Monitoring: drift, quality and metrics

### 11.1 What to monitor

| Layer | Signals | Why |
|---|---|---|
| **Service health** | Latency (p50, p95, p99), error rate, throughput, saturation (CPU, memory, GPU) | The four golden signals apply to ML services too. |
| **Data quality** | Null rate, out-of-range values, unseen categories, schema changes | Upstream pipeline breaks show up here first. |
| **Input drift** | Distribution change of each feature vs training data (PSI, KS test) | The world changed or an upstream definition changed. |
| **Prediction drift** | Distribution of scores, positive rate | A cheap, label-free proxy for trouble. |
| **Model quality** | AUC, precision, recall once labels arrive, per slice | The only direct measure. Labels are often **delayed**, so monitor proxies in the meantime. |
| **Business KPI** | Conversion, saved customers, revenue impact | The reason the model exists. |

### 11.2 Drift detection code

```python
# src/churnops/drift.py
"""Population Stability Index, KS test and a drift report."""
from __future__ import annotations

import numpy as np
import pandas as pd
from scipy import stats


def psi(expected, actual, bins: int = 10, eps: float = 1e-6) -> float:
    """PSI of a numeric feature. Bin edges come from the REFERENCE (training) quantiles."""
    expected = np.asarray(expected, dtype=float)
    actual = np.asarray(actual, dtype=float)
    edges = np.quantile(expected, np.linspace(0, 1, bins + 1))
    edges[0], edges[-1] = -np.inf, np.inf                 # catch values outside the training range
    edges = np.unique(edges)                              # constant/ties can collapse bins
    e = np.histogram(expected, edges)[0] / len(expected)
    a = np.histogram(actual, edges)[0] / len(actual)
    e, a = np.clip(e, eps, None), np.clip(a, eps, None)   # avoid log(0) and division by zero
    return float(np.sum((a - e) * np.log(a / e)))


def psi_categorical(expected: pd.Series, actual: pd.Series, eps: float = 1e-6) -> float:
    categories = sorted(set(expected.dropna()) | set(actual.dropna()), key=str)
    e = expected.value_counts(normalize=True).reindex(categories, fill_value=0).to_numpy()
    a = actual.value_counts(normalize=True).reindex(categories, fill_value=0).to_numpy()
    e, a = np.clip(e, eps, None), np.clip(a, eps, None)
    return float(np.sum((a - e) * np.log(a / e)))


def ks_pvalue(expected, actual) -> float:
    return float(stats.ks_2samp(expected, actual).pvalue)


def psi_status(value: float) -> str:
    if value < 0.1:
        return "stable"
    if value < 0.25:
        return "moderate"
    return "major"


def drift_report(
    reference: pd.DataFrame, current: pd.DataFrame, numeric: list[str], categorical: list[str]
) -> dict[str, dict[str, float | str]]:
    report: dict[str, dict[str, float | str]] = {}
    for col in numeric:
        value = psi(reference[col], current[col])
        report[col] = {"psi": round(value, 4), "status": psi_status(value),
                       "ks_pvalue": round(ks_pvalue(reference[col], current[col]), 6)}
    for col in categorical:
        value = psi_categorical(reference[col], current[col])
        report[col] = {"psi": round(value, 4), "status": psi_status(value)}
    return report
```

| Part | Technical explanation |
|---|---|
| **PSI** (Population Stability Index) | `sum((a - e) * ln(a / e))` over bins, comparing the current ("actual") share to the reference ("expected") share. Rules of thumb: below 0.1 stable, 0.1 to 0.25 moderate, above 0.25 significant. It is symmetric and easy to threshold. |
| Quantile bins from the reference | The bin edges come from training data, so bins are equally populated at training time. Deviation shows as uneven bins. |
| `-inf` and `+inf` edges | Values outside the training range still land in the first or last bin, instead of being dropped. |
| `np.unique(edges)` | Discrete or constant features produce duplicate quantiles, so duplicates are removed to keep `histogram` valid. |
| `clip(eps)` | An empty bin would make `log(0)` or divide by zero. A small floor keeps PSI finite. |
| KS test | The two-sample Kolmogorov-Smirnov test returns a p-value for "same distribution". With large samples, tiny harmless shifts become "significant", so use it alongside an **effect-size** measure such as PSI. |
| Categorical PSI | Compares category proportions. `reindex(..., fill_value=0)` handles categories that appear or vanish. |
| Drift is not the same as degradation | The input can drift and the model still works (and vice versa, concept drift changes P(y\|x) with stable inputs). Drift alerts are **triage signals**. Quality metrics decide. |
| Tools | Evidently, WhyLabs, Arize, Fiddler, NannyML. Know the maths so you can explain what they compute. |

### 11.3 Logging predictions and exposing metrics

```python
import json
import logging
import sys
import time
import uuid

log = logging.getLogger("predictions")
handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(logging.Formatter("%(message)s"))
log.addHandler(handler)
log.setLevel(logging.INFO)


def log_prediction(features: dict, score: float, model_version: int | str) -> str:
    request_id = uuid.uuid4().hex
    log.info(json.dumps({
        "event": "prediction",
        "request_id": request_id,        # join key: later, labels are matched to predictions
        "ts": time.time(),
        "model_version": model_version,
        "features": features,            # the exact inputs, needed to debug and to retrain
        "score": score,
    }, sort_keys=True))
    return request_id


log_prediction({"tenure_months": 5, "contract": "month"}, 0.82, 3)
```

```python
# metrics (needs prometheus_client; syntax-checked only)
from prometheus_client import Counter, Gauge, Histogram

PREDICTIONS = Counter("predictions_total", "Predictions served", ["model_version"])
ERRORS = Counter("prediction_errors_total", "Failed predictions", ["reason"])
LATENCY = Histogram("prediction_latency_seconds", "Time per request",
                    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1))
SCORE_MEAN = Gauge("prediction_score_mean", "Rolling mean of churn probability")
PSI_GAUGE = Gauge("feature_psi", "Feature drift (PSI)", ["feature"])
```

| Part | Technical explanation |
|---|---|
| Structured prediction log | One JSON line per prediction (or a sampled subset at high volume) with a **request ID**, version, inputs and score. It feeds drift jobs, debugging, and the later **join with delayed labels** to compute real accuracy. |
| Privacy | Logs are data. Mask or hash PII, apply retention limits, and restrict access. |
| `Counter`, `Histogram`, `Gauge` | A counter only goes up (rates), a histogram gives latency percentiles, a gauge is a current value (drift score, mean prediction). |
| Low label cardinality | Labels such as `model_version` and `feature` are bounded. Never put a user ID or request ID in a metric label, as it explodes the time-series database. |
| Alerts | Page on user-visible symptoms (latency, errors). Ticket on slow-burn issues (moderate drift). Tie each alert to a runbook: investigate, roll back, or retrain. |
| Closing the loop | Drift alert goes to a human or an automatic retraining pipeline, which goes through the **same quality gate** and a canary. Never auto-deploy without a gate. |

---

## 12. Testing ML code

ML code needs the usual tests **plus** data tests and model-behaviour tests. Because models are probabilistic, tests assert **properties and thresholds**, not exact outputs.

```python
# tests/test_data.py
import pandas as pd
import pytest

from churnops.data import dataset_hash, make_synthetic, validate_features, validate_training


def test_synthetic_data_is_deterministic():
    pd.testing.assert_frame_equal(make_synthetic(200, seed=1), make_synthetic(200, seed=1))


def test_valid_data_has_no_problems():
    assert validate_training(make_synthetic(500)) == []


@pytest.mark.parametrize(
    "mutate, expected",
    [
        (lambda d: d.assign(support_calls=-1), "outside"),
        (lambda d: d.assign(contract="lifetime"), "unexpected values"),
        (lambda d: d.assign(tenure_months=d["tenure_months"].astype(float).where(d.index != 0)), "null"),
        (lambda d: d.drop(columns=["monthly_charges"]), "missing columns"),
        (lambda d: d.assign(monthly_charges="high"), "numeric"),
    ],
    ids=["range", "category", "null", "missing-col", "dtype"],
)
def test_contract_violations_are_reported(mutate, expected):
    problems = validate_features(mutate(make_synthetic(300)))
    assert any(expected in p for p in problems), problems


def test_dataset_hash_changes_with_content_not_with_identity():
    df = make_synthetic(300)
    assert dataset_hash(df) == dataset_hash(df.copy())
    changed = df.copy()
    changed.loc[0, "support_calls"] += 1
    assert dataset_hash(changed) != dataset_hash(df)
```

```python
# tests/test_train.py
import numpy as np
import pytest

from churnops.config import ConfigError, TrainConfig
from churnops.data import FEATURES, TARGET, DataValidationError, make_synthetic
from churnops.evaluate import check_gate, slice_metrics
from churnops.train import train


@pytest.fixture(scope="module")
def data():
    return make_synthetic(2000, seed=3)


def test_training_is_reproducible(data):
    a, b = train(data, TrainConfig(seed=7)), train(data, TrainConfig(seed=7))
    assert a.metrics == pytest.approx(b.metrics)
    np.testing.assert_allclose(a.pipeline.predict_proba(data[FEATURES]), b.pipeline.predict_proba(data[FEATURES]))


def test_model_beats_chance_by_a_margin(data):
    assert train(data, TrainConfig()).metrics["roc_auc"] > 0.65


def test_target_is_never_a_feature():
    assert TARGET not in FEATURES


def test_more_support_calls_means_higher_churn_probability(data):
    """Behavioural (monotonicity) test: a domain expectation the model must respect."""
    model = train(data, TrainConfig()).pipeline
    base = data[FEATURES].iloc[[0]].copy()
    worse = base.assign(support_calls=base["support_calls"] + 5)
    assert model.predict_proba(worse)[0, 1] > model.predict_proba(base)[0, 1]


def test_prediction_does_not_depend_on_batch_composition(data):
    """Invariance test: scoring a row alone equals scoring it inside a batch (no batch-level leakage)."""
    model = train(data, TrainConfig()).pipeline
    rows = data[FEATURES].iloc[:20]
    batch = model.predict_proba(rows)[:, 1]
    single = np.array([model.predict_proba(rows.iloc[[i]])[0, 1] for i in range(len(rows))])
    np.testing.assert_allclose(batch, single)


def test_invalid_training_data_is_rejected(data):
    with pytest.raises(DataValidationError):
        train(data.assign(**{TARGET: 2}), TrainConfig())


def test_invalid_config_is_rejected():
    with pytest.raises(ConfigError):
        TrainConfig(test_size=5)
    with pytest.raises(ConfigError):
        TrainConfig.from_mapping({"learning_rte": 0.1})


def test_quality_gate_blocks_weak_and_regressing_models():
    assert check_gate({"roc_auc": 0.60}, min_auc=0.65)
    assert check_gate({"roc_auc": 0.70}, min_auc=0.65, baseline={"roc_auc": 0.75})
    assert check_gate({"roc_auc": 0.74}, min_auc=0.65, baseline={"roc_auc": 0.75}) == []


def test_slice_metrics_report_small_slices_as_none(data):
    model = train(data, TrainConfig()).pipeline
    proba = model.predict_proba(data[FEATURES])[:, 1]
    by_contract = slice_metrics(data, data[TARGET], proba, by="contract")
    assert set(by_contract) == {"month", "year", "two_year"}
    assert slice_metrics(data.head(10), data[TARGET].head(10), proba[:10], by="contract", min_rows=30) == {
        k: None for k in data.head(10)["contract"].unique()
    }
```

```python
# tests/test_registry_predictor.py
import json

import pandas as pd
import pytest

from churnops.artifacts import ArtifactError, load_artifact, save_artifact
from churnops.batch import score_csv
from churnops.config import TrainConfig
from churnops.data import FEATURES, DataValidationError, make_synthetic
from churnops.predictor import Predictor
from churnops.registry import Registry, RegistryError
from churnops.train import train


@pytest.fixture(scope="module")
def trained():
    return train(make_synthetic(1500, seed=5), TrainConfig())


@pytest.fixture
def registry(tmp_path, trained):
    reg = Registry(tmp_path / "registry")
    for _ in range(2):                                     # two versions
        save_artifact(trained.pipeline, trained.metadata, tmp_path / "a")
        reg.register("churn", tmp_path / "a")
    return reg


def test_versions_are_immutable_and_sequential(registry):
    assert registry.versions("churn") == [1, 2]


def test_promotion_and_rollback_move_only_a_pointer(registry):
    registry.promote("churn", 2, "production")
    assert registry.resolve("churn").name == "v2"
    registry.promote("churn", 1, "production")             # rollback
    assert registry.resolve("churn").name == "v1"
    with pytest.raises(RegistryError):
        registry.promote("churn", 99, "production")
    with pytest.raises(RegistryError):
        registry.resolve("churn", "canary")


def test_corrupted_artifact_is_refused(registry):
    registry.promote("churn", 1, "production")
    path = registry.resolve("churn")
    (path / "model.joblib").write_bytes(b"tampered")
    with pytest.raises(ArtifactError, match="checksum"):
        load_artifact(path)


def test_predictor_validates_and_reports_version(registry):
    registry.promote("churn", 2, "production")
    predictor = Predictor.from_registry(registry, "churn")
    good = make_synthetic(3, seed=9)[FEATURES].to_dict("records")
    out = predictor.predict(good)
    assert len(out) == 3 and all(0 <= p["churn_probability"] <= 1 and p["model_version"] == 2 for p in out)
    assert predictor.predict([]) == []
    with pytest.raises(DataValidationError):
        predictor.predict([{**good[0], "contract": "lifetime"}])


def test_batch_scoring_matches_online_scoring(registry, tmp_path):
    registry.promote("churn", 2, "production")
    predictor = Predictor.from_registry(registry, "churn")
    frame = make_synthetic(250, seed=11)[FEATURES]
    src, dst = tmp_path / "in.csv", tmp_path / "out.csv"
    frame.to_csv(src, index=False)
    assert score_csv(predictor, src, dst, chunksize=100) == 250
    scored = pd.read_csv(dst)
    online = [p["churn_probability"] for p in predictor.predict(frame.to_dict("records"))]
    assert scored["churn_probability"].round(6).tolist() == pytest.approx(online)
    assert not (tmp_path / "out.csv.tmp").exists()


def test_metadata_carries_provenance(trained):
    for key in ("data_hash", "config", "metrics", "versions", "created_at"):
        assert key in trained.metadata
    json.dumps(trained.metadata)                           # must be JSON-serialisable
```

```python
# tests/test_drift.py
import numpy as np
import pandas as pd

from churnops.drift import drift_report, psi, psi_categorical, psi_status


def test_psi_is_near_zero_for_the_same_distribution():
    rng = np.random.default_rng(0)
    assert psi(rng.normal(size=5000), rng.normal(size=5000)) < 0.05


def test_psi_flags_a_shift_and_grows_with_it():
    rng = np.random.default_rng(0)
    ref = rng.normal(size=5000)
    small, large = psi(ref, rng.normal(0.3, 1, 5000)), psi(ref, rng.normal(1.5, 1, 5000))
    assert 0.05 < small < large and psi_status(large) == "major"


def test_psi_handles_values_outside_the_training_range_and_constants():
    assert np.isfinite(psi(np.arange(100), np.arange(1000, 1100)))
    assert psi(np.ones(50), np.ones(50)) == 0.0


def test_categorical_psi_sees_new_categories():
    ref = pd.Series(["a"] * 80 + ["b"] * 20)
    assert psi_categorical(ref, pd.Series(["a"] * 80 + ["b"] * 20)) < 0.01
    assert psi_categorical(ref, pd.Series(["a"] * 20 + ["b"] * 20 + ["c"] * 60)) > 0.25


def test_report_marks_only_the_drifted_column():
    rng = np.random.default_rng(1)
    ref = pd.DataFrame({"x": rng.normal(size=4000), "y": rng.normal(size=4000), "k": rng.choice(["a", "b"], 4000)})
    cur = ref.assign(y=ref["y"] + 2.0)
    report = drift_report(ref, cur, numeric=["x", "y"], categorical=["k"])
    assert report["y"]["status"] == "major" and report["x"]["status"] == "stable"
```

```python
# src/churnops/cli.py
"""Command line interface. Returns exit codes so CI and schedulers can act on them."""
from __future__ import annotations

import argparse
import json
import logging
import tempfile
from collections.abc import Sequence
from pathlib import Path

from .artifacts import META_FILE, save_artifact
from .config import ConfigError, TrainConfig
from .data import DataValidationError, make_synthetic
from .evaluate import check_gate
from .registry import Registry
from .train import train

log = logging.getLogger("churnops")

EXIT_OK, EXIT_GATE, EXIT_USAGE = 0, 1, 2


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="churnops")
    sub = parser.add_subparsers(dest="command", required=True)
    t = sub.add_parser("train", help="train, gate, register and stage a model")
    t.add_argument("--registry", type=Path, required=True)
    t.add_argument("--name", default="churn")
    t.add_argument("--config", type=Path, help="JSON file with TrainConfig fields")
    t.add_argument("--rows", type=int, default=3000)
    return parser


def _production_metrics(registry: Registry, name: str) -> dict[str, float] | None:
    if "production" not in registry.stages(name):
        return None
    meta = json.loads((registry.resolve(name, "production") / META_FILE).read_text(encoding="utf-8"))
    return meta["metrics"]


def _train(args: argparse.Namespace) -> int:
    try:
        cfg = TrainConfig.from_file(args.config) if args.config else TrainConfig()
        cfg = cfg.with_env_overrides()
    except (ConfigError, OSError, ValueError) as exc:
        log.error("invalid configuration: %s", exc)
        return EXIT_USAGE
    try:
        result = train(make_synthetic(args.rows, seed=cfg.seed), cfg)
    except DataValidationError as exc:
        log.error("data validation failed: %s", exc)
        return EXIT_USAGE

    registry = Registry(args.registry)
    reasons = check_gate(result.metrics, cfg.min_auc, _production_metrics(registry, args.name))
    if reasons:
        log.error("quality gate failed: %s", "; ".join(reasons))
        return EXIT_GATE

    with tempfile.TemporaryDirectory() as tmp:
        save_artifact(result.pipeline, result.metadata, Path(tmp) / "artifact")
        version = registry.register(args.name, Path(tmp) / "artifact")
    registry.promote(args.name, version, "staging")
    print(json.dumps({"name": args.name, "version": version, "metrics": result.metrics}, indent=2))
    return EXIT_OK


def main(argv: Sequence[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")
    return _train(args)
```

```python
# tests/test_cli.py
import json

from churnops.cli import EXIT_GATE, EXIT_OK, EXIT_USAGE, main
from churnops.registry import Registry


def test_train_registers_and_stages_a_model(tmp_path, capsys):
    code = main(["train", "--registry", str(tmp_path), "--name", "churn", "--rows", "1500"])
    out = json.loads(capsys.readouterr().out)
    assert code == EXIT_OK and out["version"] == 1
    assert Registry(tmp_path).stages("churn") == {"staging": 1}


def test_gate_failure_returns_exit_1_and_registers_nothing(tmp_path):
    cfg = tmp_path / "cfg.json"
    cfg.write_text(json.dumps({"min_auc": 0.99}), encoding="utf-8")
    code = main(["train", "--registry", str(tmp_path / "r"), "--config", str(cfg), "--rows", "1500"])
    assert code == EXIT_GATE and Registry(tmp_path / "r").versions("churn") == []


def test_bad_config_returns_exit_2(tmp_path):
    cfg = tmp_path / "cfg.json"
    cfg.write_text(json.dumps({"learning_rte": 1}), encoding="utf-8")
    assert main(["train", "--registry", str(tmp_path / "r"), "--config", str(cfg)]) == EXIT_USAGE
```

| Concept | Technical explanation |
|---|---|
| **Test pyramid for ML** | Many fast unit tests (parsing, validation, metrics, drift maths), some pipeline tests on small synthetic data, few expensive evaluation runs on real data (in CI nightly). |
| Data tests | Parametrised contract violations prove the validator catches each failure class. |
| **Determinism test** | Same seed gives the same metrics and predictions. If this fails, you cannot debug or audit. Use tolerances (`approx`, `assert_allclose`) for floating point. |
| **Behavioural tests** | **Monotonicity** (more support calls must not lower churn probability) and **invariance** (a row's score does not depend on batch neighbours). They encode domain knowledge and catch skew bugs. Also *directional* and *minimum-functionality* tests from the CheckList approach. |
| Threshold tests | `roc_auc > 0.65` on a synthetic dataset with a known signal catches a broken pipeline (a shuffled label gives about 0.5). |
| Fixtures with scope | `scope="module"` trains once per file, which keeps the suite fast. `tmp_path` isolates files per test. |
| Integrity test | Tampering with `model.joblib` must raise `ArtifactError`. Security checks need tests too. |
| Batch equals online | One of the most valuable tests: two code paths must agree, or you have skew. |
| CLI exit codes tested | The gate failure returns 1 and registers **nothing**. Tests prove the safety property, not only the happy path. |
| Also add | Property-based tests (`hypothesis`) for validators, shape and dtype assertions on tensors, a **golden-set** regression test on fixed inputs with stored expected outputs and tolerances, and load tests (`locust`, `k6`) for latency budgets. |

---

## 13. CI/CD, containers and rollout

### 13.1 Container for the serving image

```dockerfile
# Dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY pyproject.toml ./
COPY src ./src
RUN pip install --no-cache-dir build && python -m build --wheel --outdir /wheels

FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 PIP_NO_CACHE_DIR=1 \
    OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1
RUN useradd --create-home --uid 10001 app
COPY requirements.lock /tmp/requirements.lock
RUN pip install -r /tmp/requirements.lock
COPY --from=builder /wheels /wheels
RUN pip install --no-deps /wheels/*.whl[serve] && rm -rf /wheels
USER 10001
EXPOSE 8080
CMD ["uvicorn", "churnops.serve:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "2"]
```

| Line | Technical explanation |
|---|---|
| Multi-stage, wheel | Build tools stay out of the final image, so it is smaller and has fewer vulnerabilities. |
| `requirements.lock` | Exact pinned versions (including transitive). The serving environment must match the training one, as numeric libraries can change results. |
| `OMP_NUM_THREADS=1` and friends | Each worker uses one BLAS thread. With `--workers N` you get N cores in use, not N × cores threads fighting. Raise it deliberately for a single large worker. |
| Non-root numeric UID | Satisfies Kubernetes `runAsNonRoot`, and limits the damage of a compromise. |
| **Model not baked into the image** | The image holds code. The **model** is pulled from the registry (volume, init container, or download at startup) by stage. Then a rollback is a pointer change, not an image rebuild. (Baking the model in is also valid, for simple immutability. Choose consciously.) |
| Exec-form `CMD` | The process is PID 1 and receives SIGTERM for graceful shutdown. |
| GPU images | Start from a CUDA runtime base (`nvidia/cuda` or framework images), match the CUDA version to the driver and framework, and request GPUs in the pod spec. |

### 13.2 Kubernetes deployment (serving)

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: churn-api
spec:
  replicas: 3
  strategy:
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  selector:
    matchLabels: { app: churn-api }
  template:
    metadata:
      labels: { app: churn-api, model-version: "3" }
    spec:
      securityContext: { runAsNonRoot: true, seccompProfile: { type: RuntimeDefault } }
      initContainers:
        - name: fetch-model
          image: registry.example.com/mlops/model-fetcher:1.2.0
          args: ["--registry", "s3://models/churn", "--stage", "production", "--dest", "/models"]
          volumeMounts: [{ name: models, mountPath: /models }]
      containers:
        - name: api
          image: registry.example.com/mlops/churn-api:1.4.2
          ports: [{ containerPort: 8080 }]
          env:
            - { name: MODEL_REGISTRY, value: /models }
            - { name: MODEL_NAME, value: churn }
          resources:
            requests: { cpu: "500m", memory: 1Gi }
            limits: { memory: 1Gi }
          readinessProbe: { httpGet: { path: /readyz, port: 8080 }, periodSeconds: 5 }
          livenessProbe: { httpGet: { path: /healthz, port: 8080 }, periodSeconds: 10 }
          volumeMounts: [{ name: models, mountPath: /models, readOnly: true }]
      volumes:
        - name: models
          emptyDir: {}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: churn-api
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: churn-api }
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 65 } }
```

| Part | Technical explanation |
|---|---|
| Init container fetches the model | The model arrives before the API starts, from the registry by **stage**. The pod only becomes ready once the model has loaded. |
| `readinessProbe` on `/readyz` | Traffic reaches the pod only after the model is loaded and validated. |
| `maxUnavailable: 0` | New pods must be ready before old ones are removed, so a rollout never reduces capacity. |
| Memory request equals limit | A model that grows past the limit is OOM-killed. Equal values give predictable scheduling. Memory is not compressible. |
| `model-version` label | Lets dashboards and rollbacks reference the running version. |
| HPA on CPU | Reasonable for CPU models. For GPU or queue-based workloads use custom metrics (KEDA, request rate, queue depth). |

### 13.3 CI pipeline for ML (GitHub Actions)

```yaml
# .github/workflows/ml-ci.yml
name: ml-ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12", cache: pip }
      - run: pip install -e ".[dev]"
      - run: ruff check . && mypy src
      - run: pytest -q --cov=churnops --cov-fail-under=85

  train-and-gate:
    needs: test
    runs-on: ubuntu-latest
    env:
      GIT_SHA: ${{ github.sha }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12", cache: pip }
      - run: pip install -e .
      - name: Train candidate and enforce the quality gate
        run: churnops train --registry ./registry --name churn --rows 20000
      - uses: actions/upload-artifact@v4
        with: { name: candidate-model, path: registry/ }

  build-image:
    needs: train-and-gate
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t registry.example.com/mlops/churn-api:${{ github.sha }} .
      - run: echo "scan with trivy, push, then deploy to staging via GitOps"
```

| Stage | Why |
|---|---|
| Lint, types, unit tests | Fast feedback on code quality. |
| `train-and-gate` | **CI for models**: a pull request that changes code or config trains a candidate and must pass the quality gate. Exit code 1 fails the job. |
| `GIT_SHA` | Lands in the model metadata, linking every model to its commit. |
| Artifact upload | The candidate is stored for inspection and promotion. |
| Separation of CI and CD | Promotion to production is a **separate, approved** step (a registry stage change, with human approval or a successful canary), not a side-effect of merging. |
| Continuous training (CT) | A scheduled or drift-triggered pipeline runs the same train, gate and register steps. |
| Data and model versioning | DVC, lakeFS, Delta Lake and Git LFS version data. The registry versions models. |

### 13.4 Rollout strategies

| Strategy | How it works | Use when |
|---|---|---|
| **Shadow** | The new model receives a copy of live traffic. Its predictions are logged, **not used**. | First exposure. Zero user risk, and you compare it with production on real inputs. |
| **Canary** | A small share (1 to 5 percent) of traffic uses the new model, which is then ramped up if metrics hold. | Standard safe rollout. |
| **A/B test** | Randomised split, with a business metric compared statistically. | When you must prove business impact, not just model accuracy. |
| **Blue/green** | Two full environments, and traffic is switched at once. | Instant rollback and no mixed versions. Costs double capacity. |
| **Champion/challenger** | Current model vs candidate evaluated continuously on the same data. | Continuous training setups. |
| **Rollback** | Move the registry stage pointer back (or redeploy the previous image). | Always have it rehearsed. |

```python
import hashlib


def route(key: str, canary_percent: int, salt: str = "churn-v4") -> str:
    """Deterministic traffic split: the same key always gets the same arm."""
    bucket = int(hashlib.sha256(f"{salt}:{key}".encode()).hexdigest(), 16) % 100
    return "canary" if bucket < canary_percent else "stable"


assert route("customer-42", 10) == route("customer-42", 10)               # sticky assignment
share = sum(route(f"c{i}", 10) == "canary" for i in range(20_000)) / 20_000
print(round(share, 2), 0.08 < share < 0.12)                               # about 0.1 True
```

| Part | Technical explanation |
|---|---|
| Hash-based bucketing | The same customer always sees the same model (sticky), without storing assignments. A random choice per request would mix experiences and contaminate A/B analysis. |
| `salt` | Changing the salt re-randomises the split for a new experiment, so successive experiments are not correlated. |
| Uniformity | A cryptographic hash spreads keys evenly, so 10 percent means about 10 percent. |
| Guardrails | Automatic rollback if error rate, latency or a business guardrail metric breaches a threshold during the canary. |

---

## 14. Deep learning, GPUs and LLM-era patterns

### 14.1 A production-quality PyTorch training loop (needs `torch`; syntax-checked only)

```python
from __future__ import annotations

import random
from dataclasses import dataclass
from pathlib import Path

import numpy as np
import torch
from torch import nn
from torch.utils.data import DataLoader, Dataset


@dataclass(frozen=True)
class Config:
    seed: int = 42
    epochs: int = 20
    batch_size: int = 256
    lr: float = 1e-3
    patience: int = 3
    grad_clip: float = 1.0
    ckpt_dir: Path = Path("checkpoints")


class Tabular(Dataset):
    def __init__(self, X: np.ndarray, y: np.ndarray) -> None:
        self.X = torch.as_tensor(X, dtype=torch.float32)
        self.y = torch.as_tensor(y, dtype=torch.float32)

    def __len__(self) -> int:
        return len(self.X)

    def __getitem__(self, i: int):
        return self.X[i], self.y[i]


def seed_all(seed: int) -> None:
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)


def evaluate(model: nn.Module, loader: DataLoader, device: torch.device) -> float:
    model.eval()                                           # disables dropout, uses batch-norm running stats
    loss_fn, total, n = nn.BCEWithLogitsLoss(reduction="sum"), 0.0, 0
    with torch.no_grad():                                  # no graph: less memory and faster
        for X, y in loader:
            X, y = X.to(device, non_blocking=True), y.to(device, non_blocking=True)
            total += loss_fn(model(X).squeeze(1), y).item()
            n += len(y)
    return total / n


def fit(model: nn.Module, train_ds: Dataset, val_ds: Dataset, cfg: Config) -> float:
    seed_all(cfg.seed)
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    model.to(device)
    train_loader = DataLoader(train_ds, batch_size=cfg.batch_size, shuffle=True, num_workers=2,
                              pin_memory=device.type == "cuda", drop_last=True)
    val_loader = DataLoader(val_ds, batch_size=cfg.batch_size * 2)
    optimizer = torch.optim.AdamW(model.parameters(), lr=cfg.lr, weight_decay=1e-2)
    scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=cfg.epochs)
    scaler = torch.amp.GradScaler(enabled=device.type == "cuda")     # mixed precision
    loss_fn = nn.BCEWithLogitsLoss()
    cfg.ckpt_dir.mkdir(parents=True, exist_ok=True)

    best, bad_epochs = float("inf"), 0
    for epoch in range(cfg.epochs):
        model.train()
        for X, y in train_loader:
            X, y = X.to(device, non_blocking=True), y.to(device, non_blocking=True)
            optimizer.zero_grad(set_to_none=True)
            with torch.autocast(device_type=device.type, enabled=device.type == "cuda"):
                loss = loss_fn(model(X).squeeze(1), y)
            scaler.scale(loss).backward()
            scaler.unscale_(optimizer)
            nn.utils.clip_grad_norm_(model.parameters(), cfg.grad_clip)   # stabilise training
            scaler.step(optimizer)
            scaler.update()
        scheduler.step()

        val = evaluate(model, val_loader, device)
        if val < best - 1e-4:                              # improvement: checkpoint it
            best, bad_epochs = val, 0
            torch.save({"model": model.state_dict(), "epoch": epoch, "val_loss": val},
                       cfg.ckpt_dir / "best.pt")
        else:
            bad_epochs += 1
            if bad_epochs >= cfg.patience:                 # early stopping
                break
    return best
```

| Part | Technical explanation |
|---|---|
| `Dataset` / `DataLoader` | `Dataset` defines how to get item *i*. `DataLoader` handles batching, shuffling and **parallel loading** (`num_workers`) so the GPU never waits for data. |
| `pin_memory=True` and `non_blocking=True` | Page-locked host memory allows asynchronous copy to the GPU, overlapping transfer with compute. |
| `model.train()` / `model.eval()` | Switches dropout and batch-norm behaviour. Forgetting `eval()` at inference gives noisy, wrong results. A classic bug. |
| `torch.no_grad()` | Skips building the autograd graph for evaluation and inference. |
| `zero_grad(set_to_none=True)` | Cheaper than filling gradients with zeros. Gradients accumulate by default, so forgetting to clear them is a bug. |
| Mixed precision (`autocast`, `GradScaler`) | `float16`/`bfloat16` math is faster and uses less memory. The scaler prevents small gradients from underflowing. |
| Gradient clipping | Caps the gradient norm and prevents exploding gradients. Call `unscale_` first when using the scaler. |
| `AdamW` + cosine schedule | A strong default optimiser and learning-rate decay. |
| Checkpoint the **best** model | Save `state_dict` (weights only, not the pickled class) plus epoch and metric. Save optimiser and scheduler state too if you need to **resume** training exactly. |
| Early stopping | Stops when validation loss stops improving. It controls overfitting and saves compute. |
| Seeding | Necessary but not sufficient on GPUs. Some kernels are nondeterministic unless `torch.use_deterministic_algorithms(True)` is set. |
| `BCEWithLogitsLoss` | Combines sigmoid and loss in a numerically stable way. The model outputs **logits**. Do not add a sigmoid before it. |

### 14.2 Scaling and optimisation map

| Need | Technique | Notes |
|---|---|---|
| Model fits on one GPU, more throughput | **DDP** (DistributedDataParallel) | One process per GPU, gradients averaged with all-reduce. Launch with `torchrun`. Use `DistributedSampler`. |
| Model too large for one GPU | **FSDP / ZeRO / DeepSpeed**, tensor and pipeline parallelism | Shards parameters, gradients and optimiser state across GPUs. |
| Memory too tight | Mixed precision, gradient accumulation, **gradient checkpointing**, smaller batches | Trade compute for memory. |
| Faster inference | **ONNX Runtime**, TorchScript, TensorRT, `torch.compile`, quantisation (INT8, 4-bit), distillation | Always re-check accuracy with the quality gate. |
| LLM serving | vLLM, TGI, Triton | Continuous batching, paged KV-cache, token streaming. |
| Cost | Spot instances with checkpoint-resume, right-sized GPUs, autoscaling to zero, caching | Checkpointing makes preemption safe. |
| Reproducibility | Seeds, deterministic flags, pinned CUDA and library versions, logged hardware | Expect small differences across GPU types. |

### 14.3 Embeddings and retrieval (runnable core of LLM/RAG systems)

```python
import numpy as np


def normalize(x: np.ndarray, eps: float = 1e-12) -> np.ndarray:
    return x / np.maximum(np.linalg.norm(x, axis=-1, keepdims=True), eps)


def top_k_cosine(query: np.ndarray, matrix: np.ndarray, k: int) -> tuple[np.ndarray, np.ndarray]:
    """Return indices and scores of the k most similar rows, best first."""
    q, m = normalize(query), normalize(matrix)
    scores = m @ q                                         # cosine similarity of unit vectors = dot product
    k = min(k, len(scores))
    idx = np.argpartition(-scores, k - 1)[:k]              # O(n) selection of the top k
    idx = idx[np.argsort(-scores[idx], kind="stable")]     # sort only those k
    return idx, scores[idx]


rng = np.random.default_rng(0)
docs = rng.normal(size=(10_000, 64)).astype(np.float32)
query = docs[1234] + 0.01 * rng.normal(size=64).astype(np.float32)     # a noisy copy of doc 1234
idx, scores = top_k_cosine(query, docs, k=3)
print(idx[0], bool(scores[0] > 0.99))                      # 1234 True

zero = top_k_cosine(np.zeros(64, dtype=np.float32), docs, k=2)         # degenerate query does not crash
print(np.isfinite(zero[1]).all())                          # True
```

| Part | Technical explanation |
|---|---|
| Embeddings | A model maps text, images or users to vectors so that **similar items are close**. Search becomes nearest-neighbour search in vector space. |
| Normalise, then dot product | Cosine similarity equals the dot product of unit vectors, so the whole comparison is one matrix-vector multiply (`m @ q`), fully vectorised. |
| `eps` in `normalize` | Prevents division by zero for a zero vector (empty text), which would otherwise produce `nan` and corrupt the ranking. |
| `argpartition` then sort | Finding the top k is O(n), and only the k winners are sorted. Sorting all n scores is wasteful for large n. |
| `float32` embeddings | Halves memory with negligible effect on ranking. |
| Scaling up | Exact search is O(n·d) per query. For millions of vectors use approximate indexes (HNSW, IVF-PQ) in FAISS, ScaNN, pgvector, Milvus, Qdrant or OpenSearch, trading a little recall for large speed-ups. |
| RAG pipeline | Chunk documents, embed, index, retrieve top k, build a prompt, generate, then **evaluate** (retrieval recall, answer faithfulness). |

### 14.4 LLMOps essentials

| Concern | Practice |
|---|---|
| Prompts as code | Version them, test them against a fixed evaluation set, and review changes like code. |
| Evaluation | Golden datasets, rubric or model-graded evaluation, regression suites run in CI. LLM judges need their own validation. |
| Cost and latency | Token budgets, caching of identical or semantically similar requests (keyed by prompt version and model), batching, streaming responses, smaller models for easy cases (routing). |
| Reliability | Timeouts, retries with backoff and jitter, fallbacks to another model, rate limiting, circuit breakers. |
| Safety | Input and output filtering, PII redaction, prompt-injection defences, least-privilege tool access. |
| Observability | Trace every call (prompt version, model, tokens, latency, cost, user feedback). Tools: LangSmith, Langfuse, OpenTelemetry. |
| Fine-tuning | Parameter-efficient methods (LoRA/QLoRA), tracked datasets, the same registry and gate as other models. |

---

## 15. Interview preparation

### 15.1 Concept questions: short, accurate answers

| Question | Answer to give |
|---|---|
| What is MLOps? | Applying DevOps discipline to the ML lifecycle: versioned data, code and models, automated and reproducible training, CI/CD with quality gates, safe deployment, and monitoring with feedback into retraining. |
| Why do ML systems fail in production when notebooks looked fine? | Training/serving skew, data leakage, drift, unvalidated inputs, unreproducible environments, and no monitoring. Most failures are data and process problems, not algorithm problems. |
| Training/serving skew: what and how to prevent? | The model sees features computed differently at serving than at training. Prevent it with one shared `Pipeline` (or feature store) used by both paths, a batch-equals-online test, and the same validation contract. |
| Data drift vs concept drift? | Data (covariate) drift: P(x) changes. Concept drift: P(y given x) changes, so the relationship itself changed. Label shift: P(y) changes. Drift in inputs is detectable without labels, concept drift usually needs labels. |
| How do you monitor a model when labels arrive late? | Input drift (PSI, KS), prediction distribution, data-quality checks, and business proxies now, then delayed accuracy once labels join to logged predictions by request ID. |
| When would you retrain? | On a schedule, on drift alerts, on measured quality decay, or on a data or business change. Retraining always passes the same quality gate and a canary. |
| What is data leakage? Examples? | Information unavailable at prediction time influencing training: preprocessing fitted on all data, future features, duplicates or the same entity across splits, target-derived features. Prevent it with pipelines, group and time splits, and review of every feature's availability at prediction time. |
| ROC-AUC vs PR-AUC? | ROC-AUC measures ranking over all thresholds and can look high under heavy imbalance. PR-AUC focuses on the positive class and is more informative when positives are rare. |
| What is calibration and why care? | Whether predicted probabilities match observed frequencies. It matters when probabilities drive decisions or costs. Check with a reliability curve, Brier score or ECE. Fix with Platt scaling or isotonic regression on held-out data. |
| How do you handle class imbalance? | Choose appropriate metrics (PR-AUC, recall at k), class weights, resampling **inside** cross-validation folds only, threshold tuning by cost, and collect more positive data. Avoid accuracy as the metric. |
| How do you split data? | Random stratified for iid data, group splits when entities repeat, time-based splits for temporal data. Keep a final untouched test set, and tune on validation or cross-validation. |
| Why use a `Pipeline`? | It bundles preprocessing and the model, so fitting occurs per fold (no leakage), and the saved artifact reproduces exactly what was trained, which removes skew. |
| Why is pickle risky? | Unpickling can execute arbitrary code, and pickles are version-sensitive. Only load artifacts you produced, verify checksums, restrict registry write access, and consider ONNX or safe formats. |
| What goes in a model registry? | Immutable versions, metadata (metrics, params, data hash, code SHA, environment), stages or aliases, lineage, approvals and access control. Promotion and rollback move a pointer. |
| What is a feature store? | A system that defines features once and serves them consistently offline (training, point-in-time correct) and online (low-latency lookup), preventing skew and duplication of feature logic. |
| What is point-in-time correctness? | When building training data, each row's features are computed using only information available at that row's timestamp, never later data. Violating it is time leakage. |
| Shadow vs canary vs A/B? | Shadow: new model sees live traffic but its output is not used. Canary: a small share of real traffic uses it, ramped on healthy metrics. A/B: randomised comparison of a business metric with statistical testing. |
| How do you roll back a bad model? | Move the registry stage pointer to the previous version (or redeploy the previous image), verified by readiness checks. It must be rehearsed and need no code change. |
| Batch vs online inference? | Batch is cheaper and simpler when predictions can be precomputed (nightly scoring). Online is needed for per-request context and low latency. Many systems use both. |
| How do you reduce inference latency? | Load once and warm up, vectorise and micro-batch, smaller or quantised or distilled models, ONNX Runtime, caching, avoid per-request I/O, async I/O for dependencies, right-size hardware. |
| How do you make training reproducible? | Seeds everywhere, data hash or version, code SHA, locked environment and image digest, stored config, deterministic flags, and a reproducibility test with tolerances. |
| How do you make a pipeline idempotent? | Parameterise by logical date or partition, write outputs to deterministic paths, write atomically (temp file then rename), and make reruns overwrite rather than append. |
| What is a quality gate? | An automated check that blocks release if a candidate misses an absolute minimum or regresses against production on key metrics and slices. |
| What would you alert on? | Symptoms users feel (latency, error rate, availability), data-quality breaks, major drift, and quality decay. Each alert has a runbook. |
| How do you validate data? | A contract on schema, types, nulls, ranges, categories and distributions, enforced at ingestion, before training and at serving. Tools: pandera, Great Expectations, pydantic. |
| Explain the GIL and its effect on ML serving. | Only one thread runs Python bytecode at a time. Numeric libraries release it inside kernels, so threads help for those and for I/O. For pure-Python CPU work or scaling across cores, use multiple processes (and cap BLAS threads). |
| `async def` vs `def` in a model endpoint? | CPU-bound blocking inference in `async def` freezes the event loop. Use `def` (thread pool), run it in an executor, or use a separate worker. Use `async` for I/O like feature-store calls. |
| Why micro-batching? | Vectorised models and GPUs process batches almost as fast as single items, so grouping concurrent requests multiplies throughput for a small, bounded latency cost. |
| Horizontal vs vertical scaling for inference? | Horizontal: more replicas behind a load balancer (stateless, autoscaled). Vertical: bigger machine or GPU. Start horizontal, and size memory for the model per worker. |
| Why is memory for a worker important? | Each worker process holds its own model copy. N workers need N times the memory. Share read-only memory by loading before forking, or use fewer, threaded workers. |
| What is DVC or data versioning? | Git-like versioning of large datasets and pipelines: small pointer files in Git, data in object storage, plus reproducible stages. Alternatives: lakeFS, Delta Lake time travel. |
| What does CI look like for ML? | Lint, types, unit tests, data tests, a training run on a small dataset, a quality gate, artifact storage, image build, and deployment to staging. Production promotion is a gated step. |
| DDP vs FSDP? | DDP replicates the model per GPU and averages gradients (needs the model to fit on one GPU). FSDP/ZeRO shards parameters, gradients and optimiser states, enabling larger models at more communication cost. |
| What is quantisation? | Representing weights (and activations) in lower precision (INT8, 4-bit) to reduce memory and speed up inference, at some accuracy cost that must be measured. |
| How do you evaluate an LLM application? | A golden set of inputs, task-specific metrics, rubric or model-graded scoring (validated against humans), retrieval metrics for RAG, regression runs in CI, and online feedback and cost and latency tracking. |
| How would you debug a model that got worse in production? | Check service health first, then data quality and schema changes, then input and prediction drift, then slice metrics, then recent deployments (model, code, feature definitions, dependencies), compare against the previous version on the same inputs, and roll back if needed. |
| How do you debug a GPU out-of-memory error? | Reduce batch size, use mixed precision, gradient accumulation or checkpointing, check for tensors kept alive (storing losses without `.item()`), `torch.no_grad()` at eval, inspect `torch.cuda.memory_summary()`, and shard the model if it is simply too large. |

### 15.2 Coding exercises (all runnable, with reasoning)

For each: **clarify inputs, state the approach and complexity, handle edge cases (empty input, ties, single class, divide-by-zero), write the code, then test with small cases aloud.**

#### Exercise 1: ROC-AUC from scratch

```python
import numpy as np
from scipy.stats import rankdata
from sklearn.metrics import roc_auc_score


def roc_auc(y_true, scores) -> float:
    y = np.asarray(y_true)
    s = np.asarray(scores, dtype=float)
    n_pos = int(y.sum())
    n_neg = len(y) - n_pos
    if n_pos == 0 or n_neg == 0:
        raise ValueError("ROC-AUC needs both classes")
    ranks = rankdata(s)                                   # average ranks handle ties correctly
    return float((ranks[y == 1].sum() - n_pos * (n_pos + 1) / 2) / (n_pos * n_neg))


rng = np.random.default_rng(0)
y = rng.integers(0, 2, 500)
s = np.round(rng.random(500) * 0.5 + y * 0.3, 1)          # rounding creates many ties
assert abs(roc_auc(y, s) - roc_auc_score(y, s)) < 1e-12
assert roc_auc([0, 1], [0.1, 0.9]) == 1.0 and roc_auc([0, 1], [0.5, 0.5]) == 0.5
print(round(roc_auc(y, s), 4))
```

| Aspect | Explanation |
|---|---|
| Idea | AUC is the probability that a random positive outranks a random negative. This is the **Mann-Whitney U** statistic: `(sum of positive ranks - n_pos(n_pos+1)/2) / (n_pos × n_neg)`. |
| Complexity | O(n log n) for the ranking, instead of the O(n²) pair-counting definition. |
| Ties | Average ranks give ties half credit, which matches the definition and scikit-learn. A common mistake is ordinal ranks. |
| Edge cases | Single class raises a clear error (the metric is undefined). |
| Follow-ups | Streaming AUC with bucketed histograms (what monitoring systems do), AUC per slice, confidence intervals via bootstrap. |

#### Exercise 2: Confusion matrix, precision, recall, and the best threshold

```python
import numpy as np


def confusion(y_true, y_pred) -> dict[str, int]:
    y_true, y_pred = np.asarray(y_true), np.asarray(y_pred)
    return {
        "tp": int(((y_true == 1) & (y_pred == 1)).sum()),
        "fp": int(((y_true == 0) & (y_pred == 1)).sum()),
        "fn": int(((y_true == 1) & (y_pred == 0)).sum()),
        "tn": int(((y_true == 0) & (y_pred == 0)).sum()),
    }


def precision_recall_f1(c: dict[str, int]) -> tuple[float, float, float]:
    p = c["tp"] / (c["tp"] + c["fp"]) if c["tp"] + c["fp"] else 0.0
    r = c["tp"] / (c["tp"] + c["fn"]) if c["tp"] + c["fn"] else 0.0
    f1 = 2 * p * r / (p + r) if p + r else 0.0
    return p, r, f1


def best_f1_threshold(y_true, scores) -> tuple[float, float]:
    """Try every distinct score as a threshold. O(n log n) with a sort + cumulative sums."""
    y = np.asarray(y_true)[np.argsort(-np.asarray(scores), kind="stable")]
    s = np.sort(np.asarray(scores))[::-1]
    tp = np.cumsum(y)                                      # predicted positive = top-k items
    fp = np.cumsum(1 - y)
    fn = y.sum() - tp
    f1 = 2 * tp / np.maximum(2 * tp + fp + fn, 1)
    last_of_tie = np.r_[s[1:] != s[:-1], True]             # only cut BETWEEN distinct scores
    f1 = np.where(last_of_tie, f1, -1.0)
    k = int(np.argmax(f1))
    return float(s[k]), float(f1[k])


c = confusion([1, 1, 0, 0, 1], [1, 0, 0, 1, 1])
assert c == {"tp": 2, "fp": 1, "fn": 1, "tn": 1}
p, r, f1 = precision_recall_f1(c)
assert round(p, 3) == 0.667 and round(r, 3) == 0.667
thr, best = best_f1_threshold([0, 0, 1, 1, 1], [0.1, 0.4, 0.35, 0.8, 0.9])
print(thr, round(best, 3))                                 # 0.35 0.857
```

| Aspect | Explanation |
|---|---|
| Definitions | Precision = TP / (TP + FP): of those flagged, how many are right. Recall = TP / (TP + FN): of the real positives, how many were found. |
| Guarding division by zero | Define the result as 0 when there are no predicted or no actual positives, and say so. |
| Threshold sweep | Sort scores descending. Predicting "top k as positive" gives cumulative TP and FP, so every threshold is evaluated in one pass (O(n log n)), not O(n²). |
| Ties | A threshold can only fall **between** distinct score values. Masking tie positions avoids reporting an impossible cut. |
| Real-world twist | Choose the threshold from **cost** (a false negative costs 10 times a false positive) or from **capacity** (we can call 1,000 customers), not from F1 by default. |

#### Exercise 3: Stratified split and K-fold from scratch

```python
import numpy as np


def stratified_split(y, test_size: float, seed: int = 0) -> tuple[np.ndarray, np.ndarray]:
    y = np.asarray(y)
    rng = np.random.default_rng(seed)
    train_idx, test_idx = [], []
    for cls in np.unique(y):
        idx = rng.permutation(np.flatnonzero(y == cls))     # shuffle within each class
        n_test = max(1, round(len(idx) * test_size))
        test_idx.append(idx[:n_test])
        train_idx.append(idx[n_test:])
    return np.sort(np.concatenate(train_idx)), np.sort(np.concatenate(test_idx))


def kfold_indices(n: int, k: int, seed: int = 0):
    idx = np.random.default_rng(seed).permutation(n)
    folds = np.array_split(idx, k)                          # sizes differ by at most 1
    for i in range(k):
        val = folds[i]
        train = np.concatenate([f for j, f in enumerate(folds) if j != i])
        yield train, val


y = np.array([0] * 90 + [1] * 10)
tr, te = stratified_split(y, 0.2)
assert len(set(tr) & set(te)) == 0 and len(tr) + len(te) == 100
assert y[te].mean() == 0.1                                  # class ratio preserved in the test set
seen = np.concatenate([val for _, val in kfold_indices(103, 5)])
assert sorted(seen) == list(range(103))                     # every row validated exactly once
print(len(tr), len(te))                                     # 80 20
```

| Aspect | Explanation |
|---|---|
| Stratification | Split **per class**, so rare classes appear in both sets in the right proportion. A plain random split of a 10 percent class can produce a test set with very few positives. |
| `np.random.default_rng(seed)` | Deterministic, and independent of global state. |
| `array_split` | Handles `n` not divisible by `k`. |
| Invariants to assert | Disjoint sets, full coverage, preserved ratio, every row validated exactly once. |
| Follow-ups | Group k-fold (keep all rows of one customer together), time-series split (train on past, validate on future, expanding window), and nested CV for honest hyperparameter tuning. |

#### Exercise 4: Streaming statistics (Welford) and reservoir sampling

```python
from __future__ import annotations

import random
from dataclasses import dataclass

import numpy as np


@dataclass
class RunningStats:
    n: int = 0
    mean: float = 0.0
    m2: float = 0.0                                          # sum of squared deviations

    def add(self, x: float) -> None:
        self.n += 1
        delta = x - self.mean
        self.mean += delta / self.n
        self.m2 += delta * (x - self.mean)

    @property
    def variance(self) -> float:                              # sample variance
        return self.m2 / (self.n - 1) if self.n > 1 else 0.0

    def merge(self, other: RunningStats) -> RunningStats:     # combine partitions (map-reduce, parallel workers)
        if other.n == 0:
            return RunningStats(self.n, self.mean, self.m2)
        if self.n == 0:
            return RunningStats(other.n, other.mean, other.m2)
        n = self.n + other.n
        delta = other.mean - self.mean
        mean = self.mean + delta * other.n / n
        m2 = self.m2 + other.m2 + delta**2 * self.n * other.n / n
        return RunningStats(n, mean, m2)


def reservoir_sample(stream, k: int, seed: int = 0) -> list:
    rng = random.Random(seed)
    sample: list = []
    for i, item in enumerate(stream):
        if i < k:
            sample.append(item)
        else:
            j = rng.randint(0, i)                              # keep with probability k / (i + 1)
            if j < k:
                sample[j] = item
    return sample


data = np.random.default_rng(1).normal(5, 2, 10_000) + 1e9   # a huge offset breaks the naive formula
a, b = RunningStats(), RunningStats()
for x in data[:6000]:
    a.add(x)
for x in data[6000:]:
    b.add(x)
merged = a.merge(b)
assert abs(merged.mean - data.mean()) < 1e-6 and abs(merged.variance - data.var(ddof=1)) < 1e-4

counts = np.zeros(10)
for seed in range(2000):
    for v in reservoir_sample(range(10), 3, seed):
        counts[v] += 1
print(bool(counts.min() > 0.9 * counts.max() * 0.8))        # items are chosen with about equal frequency: True
```

| Aspect | Explanation |
|---|---|
| Why Welford | `E[x²] - E[x]²` suffers **catastrophic cancellation** for values with a large mean (the test uses an offset of 1e9). Welford's update is numerically stable and needs one pass and O(1) memory. |
| `merge` | Combines statistics computed on separate partitions (Chan's formula). That is how distributed jobs and parallel workers aggregate means and variances without moving raw data. |
| Reservoir sampling | Keeps a uniform random sample of size k from a stream of unknown length in O(k) memory. Item *i* replaces a random slot with probability k/(i+1). Used to sample logged predictions for monitoring or labelling. |
| Real use | Feature statistics for drift baselines, online normalisation, sampling production traffic. |

#### Exercise 5: Numerically stable softmax and cross-entropy

```python
import numpy as np


def softmax(z: np.ndarray, axis: int = -1) -> np.ndarray:
    z = z - z.max(axis=axis, keepdims=True)                  # shift: exp never overflows
    e = np.exp(z)
    return e / e.sum(axis=axis, keepdims=True)


def log_softmax(z: np.ndarray, axis: int = -1) -> np.ndarray:
    z = z - z.max(axis=axis, keepdims=True)
    return z - np.log(np.exp(z).sum(axis=axis, keepdims=True))   # log-sum-exp trick


def cross_entropy(logits: np.ndarray, labels: np.ndarray) -> float:
    logp = log_softmax(logits)
    return float(-logp[np.arange(len(labels)), labels].mean())


big = np.array([[1000.0, 1001.0, 1002.0]])
with np.errstate(over="ignore", invalid="ignore"):
    naive = np.exp(big) / np.exp(big).sum(axis=1, keepdims=True)
print(np.isnan(naive).any(), softmax(big).round(3))          # True [[0.09  0.245 0.665]]
assert np.allclose(softmax(big).sum(axis=-1), 1.0)
assert cross_entropy(np.array([[10.0, 0.0], [0.0, 10.0]]), np.array([0, 1])) < 1e-3
assert np.isfinite(cross_entropy(np.array([[1000.0, -1000.0]]), np.array([1])))   # huge loss, but finite
```

| Aspect | Explanation |
|---|---|
| The bug | `exp(1000)` overflows to `inf`, giving `inf/inf = nan`. |
| The fix | Softmax is invariant to subtracting a constant, so subtract the row maximum first: the largest exponent becomes 0. |
| `keepdims=True` | Keeps the reduced axis so broadcasting works. |
| Log-sum-exp | Compute `log_softmax` directly instead of `log(softmax(...))`, which would underflow to `log(0)`. This is what `torch.nn.CrossEntropyLoss` does internally, and why models output **logits**. |
| Fancy indexing for the loss | `logp[np.arange(n), labels]` picks each row's true-class log-probability without a loop. |

#### Exercise 6: Linear regression by gradient descent (vs the closed form)

```python
import numpy as np


def fit_linear_gd(X, y, lr: float = 0.1, epochs: int = 500, l2: float = 0.0):
    X = np.asarray(X, dtype=float)
    mu, sigma = X.mean(axis=0), X.std(axis=0)
    sigma[sigma == 0] = 1.0                                   # constant column: avoid divide by zero
    Z = (X - mu) / sigma                                      # standardise so one learning rate fits all features
    n, d = Z.shape
    w, b = np.zeros(d), float(np.mean(y))
    for _ in range(epochs):
        err = Z @ w + b - y
        w -= lr * (Z.T @ err / n + l2 * w)                    # gradient of MSE/2 (+ L2 penalty)
        b -= lr * err.mean()
    # convert back to the original feature scale
    w_orig = w / sigma
    b_orig = b - float(np.sum(w * mu / sigma))
    return w_orig, b_orig


rng = np.random.default_rng(0)
X = rng.normal(size=(500, 3)) * [1, 50, 0.01] + [0, 100, 5]   # wildly different feature scales
true_w, true_b = np.array([2.0, -0.03, 80.0]), 7.0
y = X @ true_w + true_b + rng.normal(0, 0.1, 500)

w, b = fit_linear_gd(X, y)
Xb = np.c_[X, np.ones(len(X))]
closed = np.linalg.lstsq(Xb, y, rcond=None)[0]                # numerically stable least squares
assert np.allclose(np.r_[w, b], closed, atol=1e-2)
print(np.round(w, 2), round(b, 2))
```

| Aspect | Explanation |
|---|---|
| Gradient of MSE | For loss `½·mean((Xw+b-y)²)` the gradient is `Xᵀ(Xw+b-y)/n`. Writing it in matrix form keeps it vectorised. |
| Standardise first | Features with very different scales make gradient descent zig-zag or diverge with a single learning rate. Standardisation is also why scaling is part of the `Pipeline`. |
| Back-transform | Returning weights in the **original** feature scale makes the model usable on raw inputs. Alternatively return the scaler with the model. |
| Closed form | `lstsq` is the stable way to solve least squares. Never invert `XᵀX` explicitly (ill-conditioned). |
| L2 term | Ridge regression adds `l2 * w` to the gradient and shrinks weights. The bias is not penalised. |
| Follow-ups | Logistic regression (sigmoid and cross-entropy, same gradient shape), mini-batch SGD, momentum, and learning-rate schedules. |

#### Exercise 7: Sliding-window error-rate alert for a live model

```python
from collections import deque


class WindowAlert:
    """Alert when the error rate over the last `window` predictions exceeds `threshold`."""

    def __init__(self, window: int, threshold: float, min_samples: int = 20) -> None:
        if window < 1 or not 0 < threshold <= 1:
            raise ValueError("window must be >= 1 and 0 < threshold <= 1")
        self.window, self.threshold, self.min_samples = window, threshold, min_samples
        self._events: deque[int] = deque(maxlen=window)       # old items fall off automatically
        self._errors = 0

    def record(self, is_error: bool) -> bool:
        if len(self._events) == self.window:
            self._errors -= self._events[0]                    # the item about to be evicted
        self._events.append(int(is_error))
        self._errors += int(is_error)
        return self.firing

    @property
    def rate(self) -> float:
        return self._errors / len(self._events) if self._events else 0.0

    @property
    def firing(self) -> bool:
        return len(self._events) >= self.min_samples and self.rate > self.threshold


alert = WindowAlert(window=50, threshold=0.2)
fired = [alert.record(i % 2 == 0) for i in range(100)]        # 50 percent errors
assert not any(fired[:19]) and fired[-1]                       # silent until enough samples, then firing
for _ in range(50):
    alert.record(False)                                        # recovery: window fills with successes
assert not alert.firing and alert.rate == 0.0
print("window alert ok")
```

| Aspect | Explanation |
|---|---|
| Data structure | A bounded `deque` gives O(1) append and automatic eviction. A running error count avoids re-summing the window (O(1) per event instead of O(window)). |
| Eviction bookkeeping | Subtract the value that is about to fall off **before** appending. This off-by-one is the classic bug. |
| `min_samples` | Avoids alerting on the first two requests (100 percent error from n=2 is noise). |
| Production variants | Time-based windows (evict by timestamp), exponentially weighted moving averages, and multi-window burn-rate alerts (SRE practice). |

#### Exercise 8: LRU cache with TTL for feature lookups

```python
import time
from collections import OrderedDict
from collections.abc import Callable


class TTLCache:
    def __init__(self, capacity: int, ttl: float, clock: Callable[[], float] = time.monotonic) -> None:
        if capacity < 1:
            raise ValueError("capacity must be >= 1")
        self.capacity, self.ttl, self.clock = capacity, ttl, clock
        self._data: OrderedDict = OrderedDict()               # key -> (expires_at, value)
        self.hits = self.misses = 0

    def get_or_compute(self, key, compute: Callable[[], object]):
        now = self.clock()
        entry = self._data.get(key)
        if entry is not None and entry[0] > now:
            self._data.move_to_end(key)                       # mark as most recently used
            self.hits += 1
            return entry[1]
        self.misses += 1
        value = compute()                                      # outside any lock in real code, see notes
        self._data[key] = (now + self.ttl, value)
        self._data.move_to_end(key)
        while len(self._data) > self.capacity:
            self._data.popitem(last=False)                     # evict the least recently used
        return value


t = [0.0]
cache = TTLCache(capacity=2, ttl=10, clock=lambda: t[0])
calls = []
fetch = lambda k: (calls.append(k), f"features-{k}")[1]
assert cache.get_or_compute("a", lambda: fetch("a")) == "features-a"
cache.get_or_compute("a", lambda: fetch("a"))                   # hit
t[0] = 11                                                       # expired
cache.get_or_compute("a", lambda: fetch("a"))
cache.get_or_compute("b", lambda: fetch("b"))
cache.get_or_compute("c", lambda: fetch("c"))                   # evicts "a" (least recently used)
assert calls == ["a", "a", "b", "c"] and (cache.hits, cache.misses) == (1, 4)
print("ttl cache ok")
```

| Aspect | Explanation |
|---|---|
| LRU + TTL | LRU bounds memory. TTL bounds **staleness**. Both matter for features that change (a customer's recent activity). |
| `OrderedDict` | O(1) `move_to_end` and `popitem`. |
| Injected `clock` | Tests move time forward without sleeping. |
| Cache key and model version | When caching predictions, include the model version in the key, or a rollout serves stale predictions from the old model. |
| Thread safety | Add a `threading.Lock` (or use `cachetools`). Be careful not to hold the lock while computing. Consider a "single flight" pattern to avoid a **cache stampede** when many callers miss on the same key. |

#### Exercise 9: Detect train/test leakage and duplicates

```python
import pandas as pd


def leakage_report(train: pd.DataFrame, test: pd.DataFrame, id_col: str, feature_cols: list[str]) -> dict:
    shared_ids = set(train[id_col]) & set(test[id_col])
    train_rows = set(map(tuple, train[feature_cols].itertuples(index=False, name=None)))
    dup_rows = sum(tuple(r) in train_rows for r in test[feature_cols].itertuples(index=False, name=None))
    return {
        "shared_ids": len(shared_ids),
        "test_rows_duplicated_in_train": dup_rows,
        "leaky": bool(shared_ids) or dup_rows > 0,
    }


train = pd.DataFrame({"cid": [1, 2, 3], "x": [10, 20, 30]})
test_ok = pd.DataFrame({"cid": [4, 5], "x": [40, 50]})
test_bad = pd.DataFrame({"cid": [3, 6], "x": [30, 60]})       # customer 3 appears in both
assert leakage_report(train, test_ok, "cid", ["x"])["leaky"] is False
assert leakage_report(train, test_bad, "cid", ["x"]) == {
    "shared_ids": 1, "test_rows_duplicated_in_train": 1, "leaky": True,
}
```

| Aspect | Explanation |
|---|---|
| What it catches | The same entity in both splits (the model memorises the customer), and exact duplicate rows. Both inflate test scores. |
| Why sets | Membership tests are O(1), so the whole check is O(n). A nested loop would be O(n²). |
| Fix | Split by **group** (`GroupShuffleSplit`, `GroupKFold`), or deduplicate before splitting. |
| Add to CI | Run this check as a data test on every training run. |

#### Exercise 10: Token-budget batching (LLM and sequence models)

```python
def batch_by_token_budget(lengths: list[int], max_tokens: int, max_items: int = 64) -> list[list[int]]:
    """Group item indices so that (batch size x longest item) <= max_tokens (padding cost)."""
    if any(n > max_tokens for n in lengths):
        raise ValueError("an item exceeds the token budget")
    order = sorted(range(len(lengths)), key=lambda i: lengths[i])   # similar lengths together: less padding
    batches: list[list[int]] = []
    current: list[int] = []
    longest = 0
    for i in order:
        new_longest = max(longest, lengths[i])
        if current and (new_longest * (len(current) + 1) > max_tokens or len(current) >= max_items):
            batches.append(current)
            current, longest = [], 0
            new_longest = lengths[i]
        current.append(i)
        longest = new_longest
    if current:
        batches.append(current)
    return batches


lengths = [5, 120, 7, 8, 110, 6, 9, 100]
batches = batch_by_token_budget(lengths, max_tokens=256)
assert sorted(i for b in batches for i in b) == list(range(len(lengths)))        # nothing lost or duplicated
assert all(max(lengths[i] for i in b) * len(b) <= 256 for b in batches)          # every batch respects the budget
print(batches)                                                                   # [[0, 5, 2, 3, 6], [7, 4], [1]]
```

| Aspect | Explanation |
|---|---|
| Why | Batches are padded to the longest sequence, so `batch_size × longest_length` is the real compute and memory cost. Mixing a 5-token and a 120-token item wastes most of the batch on padding. |
| Approach | Sort by length, then greedily add items until the padded size would exceed the budget. Sorting groups similar lengths together. |
| Complexity | O(n log n) for the sort, then O(n). |
| Invariants | Every item appears exactly once, and every batch is within budget. Assert both. |
| Follow-ups | Preserve request order in responses (map results back by original index), continuous batching for LLM decoding, and bucketing by length for training. |

### 15.3 ML system design prompts, with an answer skeleton

Use this order: **requirements, data, model, serving, evaluation, monitoring, rollout, risks.**

| Prompt | Key points to cover |
|---|---|
| **Real-time fraud scoring** (p99 under 50 ms) | Requirements: latency, recall at a fixed false-positive budget, label delay (chargebacks arrive weeks later). Features: precomputed aggregates in an online store (Redis), plus request-time features, point-in-time correct training data. Model: gradient boosting, calibrated, with a rules fallback. Serving: stateless replicas, load model at start, timeouts on feature lookups, safe default on failure. Evaluation: time-based split, PR-AUC, recall at top-k, cost-based threshold. Monitoring: PSI per feature, score distribution, latency, delayed precision from chargebacks. Rollout: shadow, canary by customer hash, instant rollback. Risks: feedback loops (blocked users produce no labels), adversarial adaptation. |
| **Recommendation system for a feed** | Two stages: candidate generation (embedding retrieval with ANN) then ranking (a heavier model). Offline metrics (recall@k, NDCG) versus online A/B (engagement, retention). Cold start (content features, popularity). Feature store for user and item features. Exploration (bandits) to avoid feedback loops. Freshness: incremental embedding updates. Monitoring: coverage, diversity, drift. |
| **RAG assistant for internal docs** | Ingestion: chunking, embeddings, metadata, access control per document. Retrieval: hybrid (BM25 plus vectors) and reranking. Generation with citations. Evaluation: golden Q&A set, retrieval recall, faithfulness, regression runs in CI. Safety: PII redaction, prompt-injection defences, permission-aware retrieval. Cost: caching, smaller models for easy queries, token budgets. Observability: trace prompt version, retrieved chunks, tokens, latency, user feedback. |
| **Continuous training platform** | Triggers (schedule, drift, new data), orchestration DAG (validate, build features, train, evaluate, gate, register), data and model versioning, experiment tracking, registry with stages, canary deploy, auto-rollback, lineage and audit, cost controls (spot instances, caching of features). |
| **Batch scoring for 100M users nightly** | Partition by key, parallel workers (Spark or Ray or Kubernetes Jobs), the same `Predictor` code as online, idempotent partitioned output, atomic publish, backfill support, SLA monitoring, and skew tests against the online path. |

### 15.4 How to behave in a live coding or design round

| Do | Why |
|---|---|
| Ask clarifying questions: data size, latency, metric, label availability | Shows you plan before coding, which is the core MLOps habit. |
| State approach, complexity and edge cases **before** typing | Interviewers grade reasoning more than keystrokes. |
| Start simple and correct, then optimise (vectorise, stream, batch) | A working answer beats an unfinished clever one. |
| Use NumPy and pandas idioms, avoid Python loops over rows | Signals ML-engineering fluency. |
| Handle the degenerate cases: empty input, single class, ties, zero division, NaN | Production data is messy. |
| Test aloud with 2 or 3 small cases, including an edge | Catches bugs and shows discipline. |
| Mention leakage, skew, reproducibility, validation and monitoring unprompted | Separates an MLOps engineer from a modeller. |
| For design questions, draw the **flow**: data, train, register, serve, monitor, retrain | Shows lifecycle thinking. |
| State trade-offs (batch vs online, latency vs accuracy, build vs buy) | Seniors reason about trade-offs. |
| Say what you would measure and what would make you roll back | Operational maturity. |

---

## 16. Cheatsheet and study plan

### 16.1 Idioms at a glance

| Task | Idiom |
|---|---|
| Reproducible RNG | `rng = np.random.default_rng(seed)` and pass `random_state=seed` to estimators |
| No-leak preprocessing | `Pipeline([("pre", ColumnTransformer(...)), ("model", ...)])` |
| Time-based split | `df[df.ts < cut]`, `df[df.ts >= cut]` or `TimeSeriesSplit` |
| Group split | `GroupKFold`, `GroupShuffleSplit` |
| Safe join | `merge(..., validate="m:1")` |
| Group feature | `groupby(...).transform("mean")`, `groupby(...).shift(1)` |
| Stream a big file | generator, or `pd.read_csv(chunksize=...)` |
| Batch an iterable | `while batch := list(islice(it, n)):` |
| Top-k without full sort | `np.argpartition` or `heapq.nlargest` |
| Stable softmax | subtract the max, or log-sum-exp |
| Probability metrics | `roc_auc_score`, `average_precision_score`, `brier_score_loss` |
| Atomic file publish | write temp file, then `os.replace` |
| Artifact integrity | store `sha256` in metadata and verify before loading |
| Load model once | in `lifespan` or at module start, never per request |
| Blocking model in a web app | `def` endpoint (thread pool), or `run_in_executor` |
| Version in every response | `{"model_version": ...}` |
| Drift | PSI (bins from reference quantiles), KS test, with `eps` clipping |
| Traffic split | `sha256(salt + key) % 100 < percent` |
| Timing | `time.perf_counter()` |

### 16.2 Production-readiness checklist for an ML system

- [ ] Problem, metric, latency and cost targets written down before coding
- [ ] Data contract validated at ingestion, before training and at serving
- [ ] One shared `Pipeline` for training and serving, with a **batch equals online** test
- [ ] Splits that match the deployment reality (time or group), no leakage
- [ ] Seeds, config, data hash, code SHA and library versions stored in model metadata
- [ ] Experiments tracked and comparable
- [ ] Quality gate: absolute minimum, regression vs production, and slice metrics
- [ ] Artifacts versioned, integrity-checked, with stage pointers and a rehearsed rollback
- [ ] Model loaded once, readiness gated on load, health and readiness endpoints
- [ ] Timeouts, bounded concurrency, fallbacks, and micro-batching where it pays off
- [ ] Prediction logging with request IDs, and a join path for delayed labels
- [ ] Monitoring: latency, errors, data quality, drift, prediction distribution, delayed accuracy, business KPI
- [ ] Rollout by shadow then canary, with automatic rollback on guardrails
- [ ] Locked environment, small non-root image, BLAS threads capped
- [ ] Tests: unit, data, determinism, behavioural, integration, load
- [ ] Documentation: model card (purpose, data, metrics, limits, owners) and runbooks

### 16.3 Study plan (14 days)

| Days | Focus | Practice |
|---|---|---|
| 1 | Sections 1 to 2 (planning, NumPy, pandas, generators) | Re-type the vectorisation, broadcasting and `groupby` examples. Explain views vs copies aloud. |
| 2 | Sections 3 to 5 (layout, config, data contract) | Build `config.py` and `data.py` from memory, and write 5 validation tests. |
| 3 | Section 6 (pipelines and leakage) | Reproduce the leakage demo. Write a custom transformer. List five leakage sources. |
| 4 | Section 7 (training, metrics, gates) | Write `train` and `check_gate`. Explain ROC-AUC vs PR-AUC and calibration. |
| 5 | Section 8 (artifacts, tracking, registry) | Build the registry with atomic promotion. Explain pickle risk and checksums. |
| 6 | Section 9 (serving) | Write the FastAPI adapter and the micro-batcher. Explain `def` vs `async def`. |
| 7 | Sections 10 and 11 (batch, orchestration, monitoring) | Implement PSI and the DAG runner from scratch. |
| 8 | Section 12 (testing ML) | Write determinism, monotonicity and batch-equals-online tests. |
| 9 | Section 13 (CI/CD, containers, rollout) | Write the Dockerfile, the CI gate job, and the hash-based router. |
| 10 | Section 14 (deep learning, scaling, LLM) | Write the PyTorch loop from memory. Implement top-k cosine retrieval. |
| 11 | Exercises 1 to 5 | Solve each in 20 minutes, aloud, with edge cases. |
| 12 | Exercises 6 to 10 | Same, then re-solve the ones you missed. |
| 13 | Section 15.1 and 15.3 | Answer 20 concept questions aloud. Do two design prompts on paper. |
| 14 | Mock interview | One live coding problem, one design problem, one debugging scenario ("model got worse"). |

---

### Final mental checklist before you write any ML code

1. **What decision does this drive**, and which metric proves it works?
2. **Is every feature available at prediction time**, and is the split honest (time or group)?
3. **Is there exactly one feature path** shared by training and serving, and is it tested?
4. **Can I reproduce this model** (seed, data hash, code SHA, environment) and roll it back?
5. **What stops a bad model from shipping** (gate), and a bad input from being scored (validation)?
6. **How will I know it is degrading** (drift, delayed labels, latency), and what do I do then?
7. **What is the cost** (latency, memory, GPU, money) and where is the cheapest place to save it?



