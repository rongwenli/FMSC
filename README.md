# One-Stage Fair Multi-View Spectral Clustering

This is the official MATLAB implementation of the ACM MM'24 paper titled [**"One-Stage Fair Multi-View Spectral Clustering"**](https://doi.org/10.1145/3664647.3681162).

## Overview

Conventional multi-view spectral clustering may overlook fairness across protected groups. FMSC introduces a graph-theoretic perspective that connects group fairness with average degree and incorporates fairness directly into multi-view spectral clustering. The method mainly combines:

- **Fairness-aware regularization:** a regularizer with a ratio-cut form that integrates into the clustering objective.
- **One-stage clustering:** joint optimization of view weights and discrete cluster assignments, without an additional post-processing step.

## Installation

You can download the code by:

```bash
git clone https://github.com/rongwenli/MM24-FMSC.git
cd MM24-FMSC
```

The implementation requires **MATLAB**, the **Statistics and Machine Learning Toolbox** (`kmeans`), and the **Deep Learning Toolbox** (`ind2vec`).

## Running

Open MATLAB and set the repository root as the current folder. Add the dataset directory, create the output folder, and run the demo:

```matlab
addpath('dataset');
if ~exist('result', 'dir')
    mkdir('result');
end
run_FMSC
```

The demo uses **COIL20-3v** by default. To use another dataset in `dataset/`, change `data_name` in `run_FMSC.m`. The data should contain:

- `X`: a cell array of view-specific feature matrices, with samples in rows.
- `y`: ground-truth cluster labels for evaluation.
- `g`: protected-group labels.

The script constructs a graph for each view, initializes cluster assignments, and evaluates FMSC over a range of fairness regularization weights. You can adjust `knn_size`, `t`, and `lambda_range` in the script. Evaluation results (**ACC, NMI, Balance, MNCE**) are saved under `result/`.

## Citation

You can cite our work by:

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
