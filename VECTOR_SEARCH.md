# Vector Search — Interview Reference

---

## Table of Contents
1. [Embeddings](#1-embeddings)
2. [Why B-Tree Fails for Vectors](#2-why-b-tree-fails-for-vectors)
3. [Similarity Measures](#3-similarity-measures)
4. [Approximate Nearest Neighbor (ANN) Search](#4-approximate-nearest-neighbor-ann-search)
5. [HNSW — Hierarchical Navigable Small World](#5-hnsw--hierarchical-navigable-small-world)
6. [K-Means Clustering](#6-k-means-clustering)
7. [IVF — Inverted File Index](#7-ivf--inverted-file-index)
8. [Product Quantization (PQ)](#8-product-quantization-pq)
9. [IVF + PQ Combined](#9-ivf--pq-combined)
10. [How Vector Databases Scale](#10-how-vector-databases-scale)
11. [Common Interview Questions](#11-common-interview-questions)

---

## 1. Embeddings

An **embedding** is a dense numeric vector that represents the meaning or content of data (text, images, audio) in a high-dimensional space. Similar items end up geometrically close together.

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')

sentences = [
    "The dog chased the ball.",
    "A puppy ran after a ball.",
    "The stock market crashed today.",
]

embeddings = model.encode(sentences)
print(embeddings.shape)   # (3, 384) — 3 sentences, 384-dimensional vectors

# "dog chased the ball" and "puppy ran after a ball" will be close
# "stock market crashed" will be far from both
```

### Key Properties

| Property | Meaning |
|---|---|
| **Dense** | Every dimension has a value (unlike sparse one-hot vectors) |
| **Fixed size** | All embeddings from the same model have the same dimension (e.g. 384, 768, 1536) |
| **Semantic** | Similar meaning → small distance in vector space |
| **Opaque** | Individual dimensions don't have human-readable meaning |

### Common Embedding Models

| Model | Dimensions | Used For |
|---|---|---|
| `text-embedding-3-small` (OpenAI) | 1536 | Text semantic search |
| `all-MiniLM-L6-v2` | 384 | Lightweight text search |
| `CLIP` | 512 | Text + image (multimodal) |
| `ResNet` (CNN features) | 2048 | Image similarity |

---

## 2. Why B-Tree Fails for Vectors

B-trees work on **sorted, low-dimensional keys** like integers or strings. Vector search breaks both of these assumptions.

### The Curse of Dimensionality

In high-dimensional space, the concept of "nearby" breaks down:

```python
import numpy as np

# In 2D, points cluster visibly — distance is meaningful
# In 768D, every point is roughly the same distance from every other point

dims = [2, 10, 100, 768]
for d in dims:
    # Sample 1000 random unit vectors
    vecs = np.random.randn(1000, d)
    vecs /= np.linalg.norm(vecs, axis=1, keepdims=True)

    # Compute all pairwise distances
    dists = np.linalg.norm(vecs[:, None] - vecs[None, :], axis=-1)
    dists = dists[dists > 0]  # exclude self
    print(f"d={d:4d}  min={dists.min():.3f}  max={dists.max():.3f}  "
          f"ratio={dists.max()/dists.min():.2f}")

# d=   2  min=0.041  max=1.998  ratio=48.73  (huge spread)
# d=  10  min=0.522  max=1.993  ratio=3.82
# d= 100  min=1.259  max=1.627  ratio=1.29
# d= 768  min=1.374  max=1.430  ratio=1.04   (nearly identical distances)
```

As dimensions grow, the ratio of max-to-min distance collapses toward 1. This means:
- A B-tree range query (`WHERE distance < 0.1`) would return almost nothing or almost everything — it can't prune effectively
- You can't sort vectors along one axis to skip large portions of the dataset
- The only option is examining most of the space, making B-tree traversal useless

### Why Standard Indexes Don't Work

| Index Type | Assumption | Problem in High Dimensions |
|---|---|---|
| B-tree | Scalar, sortable key | Can't sort a 768D vector meaningfully |
| Hash index | Exact equality | Vector search is "approximately close", never exact |
| Range query | Nearby keys are close in sort order | No such ordering exists in high-D space |

**The solution:** purpose-built ANN indexes (HNSW, IVF) that accept approximate results in exchange for speed.

---

## 3. Similarity Measures

### Euclidean Distance (L2)

Straight-line distance in space. Sensitive to vector magnitude — two vectors pointing the same direction but with different lengths are considered dissimilar.

**Math:**
```
d(a, b) = sqrt( Σ (aᵢ - bᵢ)² )
```

```python
import numpy as np

a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, 5.0, 6.0])

# Manual
euclidean = np.sqrt(np.sum((a - b) ** 2))

# NumPy shorthand
euclidean = np.linalg.norm(a - b)

print(euclidean)   # 5.196
```

**Use when:** coordinates have physical meaning (GPS, image pixels, tabular numeric features). Magnitude matters.

---

### Cosine Similarity

Measures the **angle** between two vectors, ignoring their magnitude. Two vectors pointing the same direction have cosine similarity = 1, even if one is 10x longer.

**Math:**
```
cosine_sim(a, b) = (a · b) / (||a|| × ||b||)

Range: [-1, 1]
  1  = identical direction
  0  = orthogonal (unrelated)
 -1  = opposite directions
```

```python
import numpy as np

a = np.array([1.0, 2.0, 3.0])
b = np.array([2.0, 4.0, 6.0])   # same direction, different magnitude

def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

print(cosine_similarity(a, b))   # 1.0 — perfect similarity despite different lengths

# Realistic text embedding example
from sentence_transformers import SentenceTransformer
model = SentenceTransformer('all-MiniLM-L6-v2')

e1 = model.encode("I love programming")
e2 = model.encode("Coding is my passion")
e3 = model.encode("The weather is cold today")

print(cosine_similarity(e1, e2))   # ~0.85 — very similar
print(cosine_similarity(e1, e3))   # ~0.10 — unrelated
```

**Use when:** semantic text search, recommendation systems, document similarity — anywhere direction encodes meaning but scale doesn't.

---

### Dot Product

Cosine similarity **without** normalizing. When both vectors are unit-length (normalized to magnitude 1), dot product equals cosine similarity — but it's faster because it skips the division.

**Math:**
```
dot(a, b) = Σ aᵢ × bᵢ
```

```python
import numpy as np

a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, 5.0, 6.0])

dot = np.dot(a, b)   # 1*4 + 2*5 + 3*6 = 32

# If vectors are pre-normalized (||a|| = ||b|| = 1), dot product == cosine similarity
a_norm = a / np.linalg.norm(a)
b_norm = b / np.linalg.norm(b)
print(np.dot(a_norm, b_norm))    # same as cosine_similarity(a, b)
```

**Use when:** your embedding model already normalizes its output (e.g. OpenAI `text-embedding-3`). Pre-normalize once at index time, then use raw dot product for all searches — saves computation at query time.

---

### Comparison Table

| Metric | Measures | Magnitude Matters? | Best For |
|---|---|---|---|
| Euclidean (L2) | Straight-line distance | Yes | Physical space, tabular data, image pixels |
| Cosine similarity | Angle between vectors | No | Semantic text search, NLP, recommendations |
| Dot product | Alignment + magnitude | Yes (unless normalized) | Pre-normalized embeddings — fastest at query time |

---

## 4. Approximate Nearest Neighbor (ANN) Search

**Exact nearest neighbor** search computes distance from the query to every vector — O(n). With 100M vectors at 768 dims each, this is billions of floating-point operations per query. Too slow.

**ANN search** accepts a small accuracy tradeoff in exchange for orders-of-magnitude speedup. Instead of guaranteed best results, you get very likely best results in O(log n) or better.

### Key Parameters

| Parameter | What It Controls |
|---|---|
| **k** | Number of nearest neighbors to return (top-k) |
| **recall** | Fraction of true nearest neighbors actually returned (0–1). Higher = more accurate, slower |
| **latency** | Time per query |

There is always a **recall vs latency tradeoff** — you tune index parameters to find the right balance for your use case.

---

## 5. HNSW — Hierarchical Navigable Small World

HNSW is the most popular ANN algorithm. It builds a multi-layer graph where vectors are nodes and edges connect nearby vectors. Search navigates the graph greedily, drilling down from coarse to fine layers.

### Layer Structure

```
Layer 2 (sparse — few nodes, long-range links):
    [A] ─────────────────── [F]
     │                       │
     └───────── [C] ─────────┘

Layer 1 (medium density):
    [A] ──── [B] ──── [C] ──── [D]
              │                 │
             [E] ──────────── [F]

Layer 0 (dense — ALL vectors, short-range links):
    [A]─[B]─[C]─[D]─[E]─[F]─[G]─[H]─[I]─[J]...
    Every vector is here with close neighbors connected
```

### How Search Works

1. **Start at the top layer** with a random entry point
2. **Greedily navigate** — at each node, move to whichever neighbor is closest to the query
3. **When stuck** (no neighbor is closer than current node), drop down one layer
4. **Repeat** until you reach layer 0
5. **At layer 0**, perform a local beam search and return top-k results

The top layers act like a highway — you skip large distances fast. Lower layers refine the answer locally.

### Code Example

```python
import numpy as np
import hnswlib

DIM = 128
NUM_VECTORS = 100_000

# Generate random vectors to index
data = np.random.rand(NUM_VECTORS, DIM).astype(np.float32)

# Build HNSW index
index = hnswlib.Index(space='cosine', dim=DIM)
index.init_index(
    max_elements=NUM_VECTORS,
    ef_construction=200,   # higher = better recall during build, slower build
    M=16                   # number of bidirectional edges per node
)
index.add_items(data)

# Set query-time recall parameter
index.set_ef(50)   # ef >= k; higher = better recall, higher latency

# Query: find 5 nearest neighbors
query = np.random.rand(1, DIM).astype(np.float32)
labels, distances = index.knn_query(query, k=5)

print("Nearest neighbor indices:", labels)
print("Distances:", distances)
```

### Key Parameters

| Parameter | Effect |
|---|---|
| `M` | Edges per node. Higher M → better recall, more memory, slower build |
| `ef_construction` | Search width during index build. Higher → better index quality, slower build |
| `ef` (query time) | Search width during query. Higher → better recall, higher latency |

### HNSW Tradeoffs

| Pros | Cons |
|---|---|
| Excellent recall (95–99%+) | Entire graph must fit in RAM |
| Fast queries — O(log n) | High memory cost (~100 bytes/vector) |
| Supports incremental inserts | Deletes require full rebuild (in most implementations) |
| No offline training required | Build time can be slow for very large datasets |

**Best for:** latency-sensitive applications where the dataset fits in RAM (real-time recommendations, semantic search serving).

---

## 6. K-Means Clustering

K-means is foundational to IVF and PQ. Understanding it deeply helps you explain both.

### What It Is

K-means is an **unsupervised** algorithm that partitions data into **k clusters**. Each cluster has a **centroid** (center point). Every data point belongs to the cluster whose centroid is nearest.

### Goals

- **Minimize within-cluster variance** — points inside a cluster should be as similar to each other as possible
- **Maximize between-cluster variance** — different clusters should be as different as possible

### Algorithm — Step by Step

```
1. Pick k random points as initial centroids
2. Assign every point to its nearest centroid (by Euclidean distance)
3. Recompute each centroid as the mean of its assigned points
4. Repeat steps 2–3 until centroids stop moving (convergence)
```

### Code Example

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans

# Generate sample data — 3 natural clusters
np.random.seed(42)
cluster_1 = np.random.randn(100, 2) + [0, 0]
cluster_2 = np.random.randn(100, 2) + [5, 5]
cluster_3 = np.random.randn(100, 2) + [10, 0]
data = np.vstack([cluster_1, cluster_2, cluster_3])

# Fit K-means with k=3
kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)
kmeans.fit(data)

labels    = kmeans.labels_        # which cluster each point belongs to
centroids = kmeans.cluster_centers_  # [3, 2] — one centroid per cluster

print("Centroids:\n", centroids)

# Predict which cluster a new point belongs to
new_point = np.array([[4.5, 4.5]])
print("Nearest cluster:", kmeans.predict(new_point))  # → cluster 1 (near [5,5])
```

### The Elbow Method — Choosing k

You don't always know the right k. The elbow method plots **inertia** (total within-cluster sum of squared distances) vs k. The "elbow" — where inertia stops dropping sharply — is a good k choice.

```python
inertias = []
k_values = range(1, 11)

for k in k_values:
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    km.fit(data)
    inertias.append(km.inertia_)

plt.plot(k_values, inertias, 'bo-')
plt.xlabel('k')
plt.ylabel('Inertia')
plt.title('Elbow Method — choose k at the bend')
plt.show()
# The curve bends at k=3 → that's our answer
```

### K-Means Interview Points

| Topic | Key Point |
|---|---|
| **Sensitivity to initialization** | Random init can give poor results; use `k-means++` (smarter init, default in sklearn) |
| **Convergence** | Guaranteed to converge, but to a local minimum — run multiple times (`n_init`) |
| **Assumes spherical clusters** | Struggles with elongated or non-convex clusters |
| **Scales poorly with k and dims** | Each iteration is O(n × k × d); large k or high dims is slow |
| **Hard assignment** | Each point belongs to exactly one cluster (unlike soft/fuzzy clustering) |

---

## 7. IVF — Inverted File Index

IVF uses K-means to partition the vector space into regions. Instead of searching all vectors, you only search the most relevant clusters.

### How Indexing Works

```
1. Run K-means on all vectors → get nlist centroids
2. Assign each vector to its nearest centroid
3. Store a posting list per centroid: centroid → [vector_id, vector_id, ...]

Structure (like a hash map):
  centroid_0  →  [id:4, id:17, id:89, ...]
  centroid_1  →  [id:2, id:23, id:56, ...]
  centroid_2  →  [id:8, id:31, id:72, ...]
  ...
```

### How Retrieval Works

```
1. Compute distance from query vector to all nlist centroids
2. Pick the nprobe closest centroids
3. Search only the posting lists of those nprobe clusters
4. Return top-k results across all searched clusters
```

### Code Example (FAISS)

```python
import numpy as np
import faiss

DIM      = 128
N        = 100_000
NLIST    = 100    # number of clusters (Voronoi cells)
NPROBE   = 10     # clusters to search at query time

# Training data
data = np.random.rand(N, DIM).astype(np.float32)

# Build IVF index (flat = exact search within each cluster)
quantizer = faiss.IndexFlatL2(DIM)              # used to assign vectors to clusters
index     = faiss.IndexIVFFlat(quantizer, DIM, NLIST, faiss.METRIC_L2)

# Must train before adding — K-means runs here
index.train(data)
index.add(data)

# Set nprobe — trade recall for speed
index.nprobe = NPROBE

# Query
query = np.random.rand(1, DIM).astype(np.float32)
distances, indices = index.search(query, k=5)

print("Top-5 indices:", indices)
print("Distances:", distances)
```

### Key Parameters

| Parameter | Effect |
|---|---|
| `nlist` | Number of clusters. More clusters → smaller posting lists, faster search, but needs more training data (rule of thumb: `nlist = sqrt(N)`) |
| `nprobe` | Clusters searched per query. Higher → better recall, higher latency. `nprobe=1` is fastest; `nprobe=nlist` = exact search |

### Recall vs Latency Tuning

```python
# Sweep nprobe to find your recall/latency sweet spot
for nprobe in [1, 5, 10, 20, 50, 100]:
    index.nprobe = nprobe
    D, I = index.search(query, k=5)
    # measure recall against brute-force ground truth
    # measure latency with time.time()
    print(f"nprobe={nprobe}: results={I}")
```

### IVF vs HNSW

| | HNSW | IVF |
|---|---|---|
| Memory | High (entire graph in RAM) | Lower (only load searched clusters) |
| Recall | Very high (95–99%) | Good (tunable via nprobe) |
| Latency | Very fast | Fast, tunable |
| Dataset size | Up to ~10M (RAM-bound) | Scales to billions (disk-friendly) |
| Training required | No | Yes (K-means) |
| Incremental inserts | Supported | Requires rebuild for best results |

---

## 8. Product Quantization (PQ)

PQ is a **compression technique** that dramatically reduces memory usage. Instead of storing raw 768-dim float vectors (~3KB each), you store a short code (~16–64 bytes). It's almost always used together with IVF.

### Core Idea — Compress by Splitting

```
Original vector (D=8 dims):
[ 0.1, 0.8, 0.3, 0.5 | 0.9, 0.2, 0.6, 0.4 ]
  ─── subvector 1 ──   ─── subvector 2 ───

For each subvector independently:
  - Run K-means with k=256 centroids
  - Replace the subvector with the index of its nearest centroid (0–255)
  - That index fits in 1 byte

Compressed representation:
  [ 142 | 87 ]   ← just 2 bytes instead of 32 bytes of floats
```

### Step-by-Step

```
1. Split every D-dimensional vector into m equal subvectors (D/m dims each)

2. For each chunk position 1..m:
     Run K-means → get k=256 centroids ("codewords")
     This is the codebook for that chunk

3. Encode each vector:
     For each chunk: find nearest centroid → store its index (1 byte if k=256)
     Result: m bytes per vector instead of D×4 bytes

4. At query time (Asymmetric Distance Computation — ADC):
     For each chunk, precompute distances from query chunk to all 256 centroids
     → lookup table of size [m × 256]
     For any database vector: distance ≈ sum of m table lookups
     → no actual dot products needed, just table reads
```

### Code Example (FAISS)

```python
import numpy as np
import faiss

DIM = 128
N   = 100_000
M   = 16    # number of subvectors (DIM must be divisible by M)
NBITS = 8   # bits per subvector index → 2^8 = 256 centroids per codebook

data = np.random.rand(N, DIM).astype(np.float32)

# Pure PQ index (no IVF — searches all PQ codes)
index = faiss.IndexPQ(DIM, M, NBITS)
index.train(data)   # runs K-means for each of the M subspaces
index.add(data)

query = np.random.rand(1, DIM).astype(np.float32)
distances, indices = index.search(query, k=5)
print(indices)

# Memory comparison:
# Raw float32: 128 dims × 4 bytes = 512 bytes/vector × 100K = 51 MB
# PQ (M=16):   16 bytes/vector    × 100K = 1.6 MB  → 32x compression
```

### PQ Tradeoffs

| Pros | Cons |
|---|---|
| 10–100x memory reduction | Distances are approximate → recall can drop |
| Fast distance computation (table lookups) | Requires training (K-means per subspace) |
| Fits huge datasets in RAM | Reconstruction is lossy |
| Pairs well with IVF | Works best with enough training data |

---

## 9. IVF + PQ Combined

IVF handles coarse partitioning (which clusters to search). PQ handles fine compression (how to store vectors cheaply). Together they scale to billions of vectors.

```
Query vector
     │
     ▼
1. IVF: compare query to nlist centroids → pick nprobe clusters
     │
     ▼
2. Load PQ codes only for vectors in those clusters (small — already compressed)
     │
     ▼
3. PQ ADC: use lookup tables to approximate distances quickly
     │
     ▼
4. Return top-k results
```

### Code Example (FAISS IVFPQ)

```python
import numpy as np
import faiss

DIM    = 128
N      = 1_000_000
NLIST  = 1000   # IVF clusters
M      = 16     # PQ subvectors
NBITS  = 8      # 256 centroids per subvector

data = np.random.rand(N, DIM).astype(np.float32)

quantizer = faiss.IndexFlatL2(DIM)
index     = faiss.IndexIVFPQ(quantizer, DIM, NLIST, M, NBITS)

index.train(data)   # K-means for IVF clusters + K-means for each PQ subspace
index.add(data)
index.nprobe = 20   # search 20 clusters per query

query = np.random.rand(1, DIM).astype(np.float32)
D, I = index.search(query, k=10)
print("Top-10:", I)

# Memory: 1M vectors × 16 bytes = 16 MB (vs 512 MB for raw float32)
```

---

## 10. How Vector Databases Scale

### Architecture Overview

```
Client Query
     │
     ▼
┌─────────────────┐
│   Query Router  │  ← determines which shards to hit
└────────┬────────┘
         │
   ┌─────┴──────┐
   ▼            ▼
[Shard 1]   [Shard 2]   ...   [Shard N]
 HNSW/IVF    HNSW/IVF          HNSW/IVF
   │            │                  │
   └────────────┴──────────────────┘
                │
         Merge + Re-rank
                │
         Top-k results
```

### Scaling Strategies

| Strategy | How | When |
|---|---|---|
| **Sharding** | Split the vector dataset across multiple nodes; query all shards in parallel, merge results | Dataset too large for one machine |
| **Replication** | Copy the full index to multiple nodes; route queries to any replica | High query throughput, low latency |
| **Disk-based index** | Store most of the index on SSD (e.g., DiskANN); load only searched portions into RAM | Dataset too large for RAM |
| **Quantization (PQ/SQ)** | Compress vectors before indexing; fit more in RAM | Memory-constrained environments |
| **Filtering + ANN** | Pre-filter by metadata (`WHERE category = 'electronics'`), then ANN on the subset | Multi-attribute search (common in e-commerce) |

### Popular Vector Databases

| Database | Index Types | Notes |
|---|---|---|
| **FAISS** (Meta) | IVF, HNSW, PQ, IVFPQ | Library (not a full DB), best for research / custom systems |
| **Pinecone** | HNSW + proprietary | Managed, serverless, easy to scale |
| **Weaviate** | HNSW | Open source, supports hybrid search (vector + keyword) |
| **pgvector** (Postgres) | HNSW, IVF | Vectors inside Postgres — great if you already use Postgres |
| **Qdrant** | HNSW | Rust-based, supports payload filtering |
| **Milvus** | HNSW, IVF, PQ | Designed for billion-scale |

### pgvector Quick Example

```sql
-- Enable the extension
CREATE EXTENSION vector;

-- Create a table with an embedding column
CREATE TABLE documents (
    id      BIGSERIAL PRIMARY KEY,
    content TEXT,
    embedding VECTOR(1536)   -- OpenAI text-embedding-3-small output dim
);

-- Insert a document with its embedding
INSERT INTO documents (content, embedding)
VALUES ('Apple released a new chip', '[0.12, 0.45, ...]');

-- Create an HNSW index for fast ANN search
CREATE INDEX ON documents USING hnsw (embedding vector_cosine_ops);

-- Find the 5 most similar documents to a query embedding
SELECT id, content,
       1 - (embedding <=> '[0.11, 0.44, ...]') AS cosine_similarity
FROM documents
ORDER BY embedding <=> '[0.11, 0.44, ...]'   -- <=> = cosine distance
LIMIT 5;

-- Operators:
-- <=>  cosine distance
-- <->  Euclidean distance (L2)
-- <#>  negative dot product
```

---

## 11. Common Interview Questions

**Q: What is an embedding?**
A dense, fixed-size numeric vector that represents the semantic content of data. Produced by a neural network (e.g. a transformer). Similar items produce similar vectors — geometrically close in high-dimensional space.

**Q: Why can't you use a B-tree for vector search?**
B-trees rely on a sortable, scalar key. In high-dimensional space, the curse of dimensionality causes all pairwise distances to converge — there's no meaningful sorted order to exploit. A B-tree range query would return almost nothing or almost everything, giving no pruning benefit. You need purpose-built ANN indexes.

**Q: What's the difference between cosine similarity and dot product?**
Cosine similarity normalizes both vectors first (divides by their magnitudes), so it measures only the angle between them regardless of length. Dot product measures both direction and magnitude. When vectors are already unit-normalized, they are equivalent — but dot product is faster since it skips the division. Most embedding models produce normalized vectors, so dot product is preferred at query time.

**Q: What is HNSW and how does it work?**
HNSW is a graph-based ANN index. Vectors are nodes; edges connect nearby vectors. It has multiple layers — the top layer is sparse (long-range connections for fast coarse navigation), the bottom layer contains all vectors (short-range connections for fine search). A query starts at the top, greedily moves toward the nearest neighbor at each step, drops a layer when stuck, and returns results from layer 0. Complexity is O(log n).

**Q: What is IVF and how does nprobe affect recall vs latency?**
IVF clusters vectors using K-means. Each cluster has a centroid and a posting list of member vectors. At query time, you find the `nprobe` closest centroids and only search those clusters. Higher `nprobe` → you search more clusters → better recall but higher latency. Lower `nprobe` → faster but may miss true nearest neighbors in other clusters.

**Q: What is Product Quantization?**
PQ compresses vectors by splitting them into m subvectors and replacing each subvector with the index of its nearest K-means centroid (typically 1 byte each). Distances are approximated at query time using precomputed lookup tables (ADC). Result: 10–100x memory reduction with fast approximate distance computation. Paired with IVF (IVFPQ) for large-scale search.

**Q: What is recall in the context of ANN search?**
Recall@k = fraction of the true k nearest neighbors that your ANN index actually returns. A recall of 0.95 means 95 out of every 100 true nearest neighbors appear in your results. Higher recall requires more computation (higher `ef` in HNSW, higher `nprobe` in IVF). The goal is to find the nprobe/ef setting that gives acceptable recall at your latency target.

**Q: How would you design a vector search system for 1 billion documents?**
1. Generate embeddings offline and store them
2. Use IVFPQ — IVF handles coarse partitioning, PQ compresses vectors so they fit in RAM
3. Shard the index across multiple nodes; query all shards in parallel
4. Replicate shards for high query throughput
5. Tune `nlist` (≈ sqrt(N) ≈ 32K), `nprobe`, and PQ params (M, nbits) based on recall/latency requirements
6. Use a managed solution like Milvus or Pinecone if you don't want to operate the infra

**Q: What's the tradeoff between HNSW and IVF?**
HNSW delivers higher recall and faster queries but requires the entire graph in RAM (~100 bytes/vector). IVF uses less memory (especially with PQ compression) and scales to larger datasets, but requires training (K-means) and has lower recall at the same speed. For RAM-fitting datasets with latency requirements: HNSW. For billion-scale or memory-constrained systems: IVF or IVFPQ.
