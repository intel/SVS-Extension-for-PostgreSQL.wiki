Welcome to the **SVS Extension for PostgreSQL** wiki!

## 📊 Benchmarks

SVS Vamana + LeanVec vs. pgvector HNSW at ~95% recall, measured with VectorDBBench on AWS r8i.4xlarge (fp32, k=100, 5 to 50 concurrent clients).

| Release | Peak QPS vs. HNSW: Cohere 1M (768D) | Peak QPS vs. HNSW: OpenAI 500K (1536D) | Details |
|---|---|---|---|
| **v0.1.0** (latest) | **3.80x** | **3.01x** | [View results →](https://github.com/intel/SVS-Extension-for-PostgreSQL/wiki/Benchmark-%E2%80%90-v0.1.0) |
| stable-PoC | 3.80x | 2.86x | [View results →](https://github.com/intel/SVS-Extension-for-PostgreSQL/wiki/Benchmark-%E2%80%90-stable%E2%80%90PoC) |

> Each number is the highest QPS ratio across all tested concurrency levels for that dataset. Each benchmark page also reports bare SVS Vamana (no compression) and p99 latency.