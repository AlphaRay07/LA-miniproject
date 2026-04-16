# Spectral Graph Clustering using Graph Laplacian

## 1. Overview

This project implements **spectral clustering** using the **graph Laplacian and eigen decomposition** to identify communities in a graph.

The workflow is demonstrated in two stages:
- A **small 4-node graph** for conceptual clarity
- A **large synthetic social network (~351 nodes)** for practical clustering

---

## 2. Core Objective

Partition graph nodes into clusters using:
- Graph structure
- Eigenvalues and eigenvectors of the Laplacian matrix

---

## 3. Mathematical Foundations

### 3.1 Adjacency Matrix (A)

- Represents connections between nodes
- Size: \( n \times n \)
- \( A[i][j] = 1 \) if edge exists, else 0

---

### 3.2 Degree Matrix (D)

- Diagonal matrix
- Each diagonal element = degree of node

\[
D[i][i] = \sum_j A[i][j]
\]

---

### 3.3 Graph Laplacian (L)

\[
L = D - A
\]

Properties:
- Symmetric
- Positive semi-definite
- Smallest eigenvalue = 0

---

### 3.4 Eigen Decomposition

Solve:

\[
Lx = \lambda x
\]

Where:
- \( \lambda \) = eigenvalues
- \( x \) = eigenvectors

---

### 3.5 Fiedler Value & Vector

- **Second smallest eigenvalue** → Fiedler value
- **Corresponding eigenvector** → Fiedler vector

Used for graph partitioning.

---

## 4. Algorithm Pipeline

1. Construct adjacency matrix
2. Compute degree matrix
3. Compute Laplacian matrix
4. Perform eigen decomposition
5. Sort eigenvalues and eigenvectors
6. Extract Fiedler vector
7. Partition nodes based on sign
8. Visualize clusters

---

## 5. Implementation Breakdown

---

### 5.1 Import Libraries

```python
import numpy as np
import scipy.io
import matplotlib.pyplot as plt
from scipy.linalg import eigh
