# FMSC

Official MATLAB implementation of the ACM MM'24 paper [**One-Stage Fair Multi-View Spectral Clustering**](https://doi.org/10.1145/3664647.3681162).

## Overview

Multi-view spectral clustering combines complementary information from different views, but optimizing clustering quality alone may produce partitions that disproportionately represent protected groups. Conventional two-stage methods also separate spectral embedding from discretization, making it difficult to jointly account for clustering quality and fairness in the final assignments.

**FMSC** addresses these issues through a graph-theoretic view of fairness. In a protected-group graph, samples from the same protected group are connected. The paper relates fair partitions to the total average degree of the resulting cluster subgraphs, leading to a fairness regularizer that encourages each cluster to preserve the overall protected-group proportions.

<p align="center">
  <img src="FMSC_overview.png" width="850" alt="Protected-group graph with fair and unfair partitions" />
</p>

*Protected-group graph and fair/unfair partitions (Figure 1 of the paper).*

Let $Y$ be the discrete cluster-indicator matrix and $P$ the protected-group indicator matrix. The fairness regularizer is

$$
\mathcal{R}_{\mathrm{fair}}(Y)=\operatorname{Tr}\!\left(Y^\top PP^\top Y(Y^\top Y)^{-1}\right)=\sum_{k=1}^{c}\sum_{j=1}^{t}\frac{|\pi_k\cap\mathcal{G}_j|^2}{|\pi_k|}.
$$

Because this term has a form compatible with the ratio-cut objective, it can be integrated directly into multi-view spectral clustering:

$$
\min_{Y\in\mathrm{Ind},\,\boldsymbol{\alpha}}\operatorname{Tr}\!\left[Y^\top\left(\sum_{i=1}^{v}\alpha_i^2L^{(i)}+\lambda PP^\top\right)Y(Y^\top Y)^{-1}\right],\qquad\sum_{i=1}^{v}\alpha_i=1,\quad\alpha_i\geq0.
$$

Here, $L^{(i)}$ is the normalized graph Laplacian of view $i$, $\alpha_i$ is its learned weight, and $\lambda$ balances clustering quality and fairness. $\mathrm{Ind}$ denotes valid one-hot assignments to nonempty clusters.

FMSC alternates between directly updating discrete assignments and learning view weights, producing the final partition **without a separate discretization or post-processing stage**. The paper evaluates both clustering performance and fairness against fair-clustering and multi-view clustering baselines.

## Citation

```bibtex
@inproceedings{li2024one,
  title     = {One-Stage Fair Multi-View Spectral Clustering},
  author    = {Rongwen Li and Haiyang Hu and Liang Du and Jiarong Chen and Bingbing Jiang and Peng Zhou},
  booktitle = {Proceedings of the 32nd ACM International Conference on Multimedia},
  pages     = {1407--1416},
  year      = {2024},
  doi       = {10.1145/3664647.3681162}
}
```
