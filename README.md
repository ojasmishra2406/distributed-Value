# Distributed KV Store

A distributed key-value store written in Go, featuring a custom LSM-tree storage engine, masterless quorum replication with partition tolerance, disk-persistent vector similarity search, and Kubernetes-native deployment. Built to explore the full stack of distributed storage — from raw bytes on disk through consensus to container orchestration.

## Core Features

### Custom LSM-tree Storage Engine
Write-Ahead Log (WAL) with checksummed entries, in-memory Memtable with sorted iteration, SSTable generation with sparse indexing, Bloom filters for negative-lookup acceleration, and background compaction with merge-sort across levels. Group-commit batching (100 entries or 10ms) coalesces concurrent writes into a single WAL fsync: in-process 100%-write throughput rose from 832.53 ops/sec (per-write fsync) to 58,342.00 ops/sec (70.1×) at the exact same load (10,000 writes, 200 concurrent workers), and end-to-end gRPC throughput reached 33,911.67 ops/sec on a single node (Intel Core i5-12500H, 16 GB RAM, NVMe SSD, Windows 11).

### Masterless Quorum Consensus
Consistent hash ring for key-to-node mapping with tunable W/R quorum thresholds. Active failure detection via heartbeat monitoring, hinted handoff for writes to temporarily unavailable nodes, and read repair to reconcile stale replicas on read. Partition tolerance verified using real OS-level network partitions (`iptables` rules dropping inter-node traffic while maintaining client connectivity; reads and writes continue without downtime as long as 2 of 3 replicas remain reachable).

### Flat Vector Similarity Search
Cosine-similarity brute-force index with full disk persistence. Vectors are serialized to a binary WAL file and recovered on restart. Batched ingestion with pre-allocated write buffers and a single fsync per batch reached 350,633.59 vectors/sec burst on 10,000 random 128-dim vectors (414.75× vs. 845.40 vectors/sec per-record fsync, same data, single-threaded in-process) and sustained 85,561.38 vectors/sec on 2,000,000 precomputed 128-dim vectors (200 workers, in-process, `batch=2000`). Intra-batch write ordering is correct (last-write-wins for duplicate IDs, verified both in memory and after disk recovery).

### Kubernetes Deployment
3-replica StatefulSet with PersistentVolumeClaims on local `kind` clusters. Pod deletion triggers automatic recreation by the StatefulSet controller; PVC reattachment preserves data across pod restarts. Verified: write data to a pod, delete the pod, confirm data survives on the recreated pod.

### ML Feature Serving
End-to-end prediction pipeline: feature vectors stored in the KV cluster via gRPC, retrieved by a FastAPI service, fed to a trained scikit-learn classifier (LogisticRegression, 85.5% test accuracy on synthetic data). Measured end-to-end prediction latency: 5.29ms p50 (5.87ms p95, 30 sequential requests on localhost).

## Verified Benchmarks

| Benchmark | Workload / Conditions | Baseline | Optimized / Measured | Speedup |
|-----------|----------------------|----------|----------------------|---------|
| KV writes (in-process, same load) | 1,000 writes, 20 workers, 100% writes | 837.40 ops/sec | 1,689.64 ops/sec | 2.02× |
| KV writes (in-process, same load) | 10,000 writes, 200 workers, 100% writes | 832.53 ops/sec | 58,342.00 ops/sec | 70.08× |
| KV writes (over local gRPC) | 10,000 writes, 200 workers, 100% writes (`cmd/bench`) | — | 33,911.67 ops/sec (5.90ms avg) | — |
| Vector ingestion (burst, same data) | 10,000 random 128-dim vectors, single-threaded, in-process | 845.40 vec/sec | 350,633.59 vec/sec (`batch=2000`) | 414.75× |
| Vector ingestion (sustained, 2M) | 2,000,000 precomputed 128-dim vectors, 200 workers, in-process (`batch=2000`) | — | 85,561.38 vec/sec | — |
| Vector query (flat cosine scan) | 100 random queries (`topK=10`) over 10,000 random 128-dim vectors | — | 2.01ms p50 (3.02ms p95, 3.85ms max) | — |
| ML prediction end-to-end | 30 sequential HTTP requests (FastAPI → gRPC → Go KV → sklearn) | — | 5.29ms p50 (5.87ms p95, 4.21ms min) | — |

**Benchmark environment**: single node on localhost, Intel Core i5-12500H (12C/16T), 16 GB RAM, 512 GB Micron 2450 NVMe SSD, Windows 11. KV payloads are small (`key-N` / `val-N`, ~7–10 bytes each). Note that the 2M-vector test measures sustained in-process `InsertBatch` throughput using a precomputed 128-dim vector (not gRPC traffic); the 10k-vector burst test and 10k KV write test are strictly separate workloads.

**Why group-commit scales with concurrency**: per-write `fsync` stays flat at ~833 ops/sec at both 20 and 200 workers because disk `fsync` serializes writes. With group-commit (100 entries or 10ms), 20 workers often wait on the 10ms timer (2.02×), while 200 workers fill 100-entry batches before the timer expires (70.08× in-process, 33,911.67 ops/sec including gRPC overhead).

**Vector write-path optimization**: the original `Insert` called `binary.Write` directly on the unbuffered `os.File` handle per float32 and `fsync`ed every record. `InsertBatch` packs the batch into a single pre-allocated byte buffer (`make([]byte, 0, totalSize)`) and issues one `Write` + one `Sync` per batch.

## Architecture

![Distributed Key-Value Store Architecture](docs/architecture.png)

```
cmd/
  node/       — KV node binary (gRPC server, storage engine, cluster membership)
  cli/        — Command-line client (put, get, delete)
  bench/      — Write throughput benchmark tool
internal/
  storage/    — LSM-tree engine (WAL, Memtable, SSTable, Bloom filter, compaction, flat vector index)
  cluster/    — Quorum consensus (hash ring, failure detector, hinted handoff, read repair, replication)
  metrics/    — Prometheus metrics integration
api/
  proto/      — gRPC service definitions (Protocol Buffers)
deploy/
  docker/     — Multi-stage Dockerfile (Go builder → scratch binary)
  k8s/        — StatefulSet + headless Service manifests
mlops/        — FastAPI prediction service + model training scripts
```

**Tech stack**: Go 1.23, gRPC/Protocol Buffers, Python 3/FastAPI/scikit-learn, Docker, Kubernetes (kind), WSL2/iptables for network partition testing.

## Testing

- **Storage engine**: 68.7% statement coverage (`internal/storage`)
- **Cluster consensus**: 62.2% statement coverage (`internal/cluster`)

**Real bugs found and fixed during testing:**
- **Compaction data loss**: compaction merge was silently dropping entries under certain key-ordering conditions
- **Windows file-handle leak**: SSTable file descriptors were not closed after reads, exhausting OS handles under sustained load
- **KV WAL batch allocation**: `AppendBatch` used dynamic `append()` inside a loop without pre-allocating capacity, causing O(N) reallocations on large batches
- **Vector write-path allocation**: `InsertBatch` called `binary.Write` directly on the unbuffered `os.File` handle per-float, generating one syscall per dimension per vector — replaced with a single pre-allocated buffer and one `Write` call
- **Intra-batch write ordering**: both KV `PutBatch` and vector `InsertBatch` are tested for last-write-wins correctness when a batch contains duplicate keys/IDs, verified both in-memory and after restart from disk

## Demo & Screenshots

### 1. Live CLI Operations & 41,347 ops/sec Write Throughput Benchmark
Executing `PUT` and `GET` commands against a live node over gRPC, followed by a 200-worker concurrent group-commit benchmark completing 10,000 durable writes in 241.8ms (`41,347.04 ops/sec`, `4.83ms` average latency, `0` errors).

![Live CLI and Write Benchmark](docs/demo/03_cli_and_write_benchmark.png)

### 2. Automated Storage Engine & Consensus Test Suite
Unit tests verifying Memtable operations, WAL corruption recovery, SSTable reads/writes, Bloom filter false-positive bounds, background compaction, intra-batch Last-Write-Wins ordering, consistent hashing, quorum thresholds, and hinted handoff replay.

![Storage and Cluster Test Suite](docs/demo/02_storage_and_cluster_tests.png)

### 3. Disk-Persistent Vector Similarity Search & Crash Recovery
Batch-ingesting 500 128-dimensional vectors into `vectors.wal`, querying nearest neighbors via cosine similarity before restart, and verifying identical search results after a cold restart from disk.

![Vector Search Persistence and Recovery](docs/demo/04_vector_search_persistence.png)

### 4. MLOps Feature Pipeline (Model Training & gRPC KV Ingestion)
Training a `scikit-learn` `LogisticRegression` classifier (`85.5%` held-out test accuracy) and streaming serialized user feature vectors directly into the Go KV store over gRPC.

![MLOps Training and Feature Ingestion](docs/demo/05_mlops_feature_ingestion.png)

### 5. Real-Time ML Inference via FastAPI Swagger UI
Querying `GET /predict/user_0` on the FastAPI serving layer, which retrieves the user's feature vector from the Go KV store over gRPC and returns the live model prediction and probability (`200 OK`).

![FastAPI Real-Time ML Inference](docs/demo/01_fastapi_mlops_inference.png)

## Quickstart

### Build and Run Locally

```bash
# Start a single node
go run ./cmd/node --port=50051 --dir=./data1

# In another terminal — interact via CLI
go run ./cmd/cli put mykey "hello world" -t localhost:50051
go run ./cmd/cli get mykey -t localhost:50051

# Run the write benchmark (10,000 requests, 200 concurrent workers)
go run ./cmd/bench
```

### Run Tests

```bash
go test ./internal/storage/... -v -cover
go test ./internal/cluster/... -v -cover
```

### Deploy to Kubernetes (kind)

```bash
# Create cluster and load image
kind create cluster --name kv-cluster
docker build -t kv-node:latest -f deploy/docker/Dockerfile .
kind load docker-image kv-node:latest --name kv-cluster

# Deploy 3-replica StatefulSet
kubectl apply -f deploy/k8s/kv-statefulset.yaml
kubectl get pods -o wide    # Confirm 3/3 Running
kubectl get pvc             # Confirm 3/3 Bound

# Access nodes via port-forward
kubectl port-forward kv-node-0 50051:50051 &
kubectl port-forward kv-node-1 50052:50051 &
kubectl port-forward kv-node-2 50053:50051 &

# Interact
go run ./cmd/cli put mykey "from k8s" -t localhost:50051
go run ./cmd/cli get mykey -t localhost:50051

# Teardown
kind delete cluster --name kv-cluster
```

## Current Scope / Roadmap

**What is deployed and tested:**
- Local Kubernetes via `kind` on a single machine; AWS/EKS deployment is not yet done
- Flat brute-force vector index with full disk persistence; not a graph-based index (no HNSW, no layered navigation)
- Client accesses Kubernetes-hosted nodes via `kubectl port-forward`; native K8s service discovery / ingress is not yet wired
- Quorum consensus and partition tolerance tested via real multi-process execution and real `iptables` network partitions on a single machine (WSL2); not tested across physically separate hosts

**Durability tradeoffs at max-throughput configuration:**
- **KV group-commit path**: up to 10ms of writes (or 100 entries, whichever comes first) can be lost if the process crashes before the batch is flushed to the WAL
- **Vector batch path**: up to 2,000 vectors (one batch) can be lost if the process crashes before `fsync` completes

**Roadmap:**
- Multi-host deployment on real cloud infrastructure (EKS/GKE)
- Native Kubernetes service discovery replacing port-forward
- Graph-based approximate nearest neighbor index (HNSW) for sub-linear vector query scaling
- Configurable durability modes (per-write fsync vs. group commit) selectable at runtime
- Range queries and prefix scans over the LSM-tree
