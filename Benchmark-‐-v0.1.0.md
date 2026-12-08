**Release:** [v0.1.0](https://github.com/intel/SVS-Extension-for-PostgreSQL/tree/v0.1.0)

> Numbers on this page reflect the v0.1.0 release.

## Summary

The SVS extension adds Vamana, an open source graph based ANN index, to PostgreSQL as a new pluggable index type layered on top of pgvector (same data types, same distance metrics, no fork of pgvector itself). Optionally, the LeanVec and LVQ compression layer can be enabled for further memory and performance gains.

This page benchmarks three configurations against each other:
- **HNSW**: pgvector's existing baseline index
- **SVS Vamana**: the open source core, no compression
- **SVS Vamana + LeanVec**: Vamana with the optional compression layer enabled

All configurations were tuned to comparable recall (~95%) so that QPS and latency numbers are measured on equal footing.

## Benchmark Configuration

| | |
|---|---|
| Benchmark tool | VectorDBBench (forked to add support for the Vamana index type) |
| Server | AWS r8i.4xlarge (Intel Xeon 6975P-C, 16 vCPUs, 128 GB memory, 1 NUMA node) |
| Client | AWS r8i.8xlarge |
| Storage | Amazon EBS, 200 GB |
| OS | Amazon Linux 2023.12.20261029 (kernel 6.1.189-236.399.amzn2023.x86_64) |
| Software | PostgreSQL 18.6, pgvector 0.8.2, SVS v0.5.0, SVS Extension for PostgreSQL v0.1.0 |
| Compiler | GCC 13.3.0 |
| Precision | fp32 |
| Datasets | Cohere 1M (768 dimensions), OpenAI 500K (1536 dimensions) |
| Concurrency | 5 to 50 concurrent clients |
| search_num_threads | 13 |

**Index/search parameters**:

| Cohere 1M (768D) | HNSW | SVS Vamana | SVS Vamana + LeanVec |
|---|---|---|---|
| k | 100 | 100 | 100 |
| ef_search / search_window_size | 169 | 236 | 161 |
| M / graph_degree | 16 | 32 | 32 |
| build_window_size | 200 | 200 | 200 |
| recall | 95.03 | 95.04 | 95.04 |

| OpenAI 500K (1536D) | HNSW | SVS Vamana | SVS Vamana + LeanVec |
|---|---|---|---|
| k | 100 | 100 | 100 |
| ef_search / search_window_size | 117 | 118 | 199 |
| M / graph_degree | 16 | 32 | 32 |
| build_window_size | 200 | 200 | 200 |
| recall | 95.04 | 95.02 | 95.04 |

## Results: Cohere 1M (768D)

| Concurrency | HNSW QPS | HNSW p99 (ms) | SVS Vamana QPS | SVS Vamana p99 (ms) | SVS Vamana + LeanVec QPS | SVS Vamana + LeanVec p99 (ms) | Vamana QPS vs. HNSW | Vamana+LeanVec QPS vs. HNSW | Vamana latency improvement | Vamana+LeanVec latency improvement |
|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 1,127 | 6.0 | 1,708 | 4.0 | 3,199 | 2.1 | 1.52x | 2.84x | 32% | 64% |
| 10 | 2,230 | 6.2 | 3,219 | 3.9 | 6,116 | 2.3 | 1.44x | 2.74x | 37% | 63% |
| 20 | 3,378 | 9.0 | 4,602 | 5.5 | 10,317 | 3.4 | 1.36x | 3.05x | 38% | 63% |
| 30 | 3,525 | 16.9 | 4,470 | 10.9 | 10,612 | 5.3 | 1.27x | 3.01x | 35% | 69% |
| 40 | 3,508 | 26.6 | 4,932 | 13.0 | 11,980 | 8.7 | 1.41x | 3.42x | 51% | 67% |
| 50 | 3,486 | 34.0 | 5,159 | 15.7 | 13,241 | 11.0 | 1.48x | 3.80x | 54% | 68% |

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d3825c86-e182-4fa4-8f84-74f74c3bf746" />

**Peak result:** up to **3.80x QPS** (at concurrency 50) and up to **69% latency improvement** (at concurrency 30) for SVS Vamana + LeanVec vs. HNSW.

Bare Vamana, with no compression at all, outperforms HNSW at every concurrency level tested on this dataset (1.27x to 1.52x QPS, 32% to 54% lower p99 latency). The open source core alone is clearly ahead before any compression is applied.

## Results: OpenAI 500K (1536D)

| Concurrency | HNSW QPS | HNSW p99 (ms) | SVS Vamana QPS | SVS Vamana p99 (ms) | SVS Vamana + LeanVec QPS | SVS Vamana + LeanVec p99 (ms) | Vamana QPS vs. HNSW | Vamana+LeanVec QPS vs. HNSW | Vamana latency improvement | Vamana+LeanVec latency improvement |
|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 1,275 | 5.4 | 1,523 | 4.6 | 2,774 | 2.5 | 1.19x | 2.17x | 15% | 55% |
| 10 | 2,468 | 5.8 | 2,834 | 4.7 | 5,519 | 2.5 | 1.15x | 2.24x | 19% | 56% |
| 20 | 3,919 | 7.9 | 3,724 | 6.8 | 9,090 | 4.9 | 0.95x | 2.32x | 13% | 38% |
| 30 | 3,897 | 15.0 | 3,728 | 11.8 | 9,810 | 9.3 | 0.96x | 2.52x | 21% | 38% |
| 40 | 3,893 | 23.6 | 4,006 | 15.6 | 10,703 | 11.7 | 1.03x | 2.75x | 34% | 50% |
| 50 | 3,864 | 33.4 | 4,233 | 18.3 | 11,628 | 13.6 | 1.10x | 3.01x | 45% | 59% |

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/3a9971f9-e3da-4726-9514-459832edc63d" />

**Peak result:** up to **3.01x QPS** and up to **59% latency improvement** (both at concurrency 50) for SVS Vamana + LeanVec vs. HNSW.

On this higher dimensional dataset, bare Vamana without compression is roughly at parity with HNSW on QPS (0.95x to 1.19x), while improving p99 latency at every concurrency level (13% to 45%). At 1536 dimensions, the LeanVec compression layer is what delivers the large throughput win. Both configurations are shown here so readers can evaluate the open source core and the optional compression layer independently.

---

*Questions or feedback on this benchmark? Open an issue or discussion in this repository.*
