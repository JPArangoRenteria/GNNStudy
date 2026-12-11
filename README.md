# GNNStudy

An experimental study of graph neural networks and reinforcement learning for access-point (AP) scheduling in wireless MAC environments.

The project compares scheduling policies on random interference graphs and evaluates how graph-aware decisions affect throughput, collisions, delay, and queue stability.

## Experiments

This repository includes two Colab notebooks:

| Notebook | Purpose |
| --- | --- |
| [`GNNClaude.ipynb`](GNNClaude.ipynb) | Comprehensive benchmark comparing GNN+RL, RL-only, GNN-only, and random policies |
| [`Untitled6GNNRL.ipynb`](Untitled6GNNRL.ipynb) | Colab-oriented implementation of a paper-compliant GNN+RL scheduler and comparative study |

### Policies compared

- **GNN + RL:** Uses graph convolutions to produce graph-aware scheduling decisions.
- **RL-only:** Learns scheduling behavior without graph-neighborhood features.
- **GNN-only:** Uses graph representations without reinforcement-learning policy optimization.
- **Random:** Selects valid transmissions randomly as a baseline.

## Environment

Each experiment models:

- Multiple access points in a random interference graph
- Multiple user equipment (UE) devices per access point
- Packet generation and transmission over fixed-length frames
- Neighboring AP collisions
- Packet delay and queue length
- Configurable traffic load and network size

The GNN represents AP connectivity with graph convolutions, while the RL policy learns which ready UE each AP should transmit to.

## Evaluation metrics

- Throughput
- Collision probability
- Packet delay
- Packet drops
- Queue stability
- Policy reward and training convergence

The notebooks include plotting and export helpers for comparing policies and producing summary results.

## Getting started

### Run in Google Colab

1. Open [`GNNClaude.ipynb`](https://colab.research.google.com/github/JPArangoRenteria/GNNStudy/blob/main/GNNClaude.ipynb).
2. Run the setup cells to install the dependencies.
3. Run the experiment cells to train and evaluate the policies.

For a smaller, Colab-friendly run, open [`Untitled6GNNRL.ipynb`](https://colab.research.google.com/github/JPArangoRenteria/GNNStudy/blob/main/Untitled6GNNRL.ipynb).

### Run locally

Create a Python environment and install Jupyter with the notebook dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter torch torchvision torchaudio
python -m pip install torch-geometric networkx numpy pandas matplotlib tqdm
```

Then start Jupyter and open either notebook:

```bash
jupyter notebook
```

For GPU acceleration, install a CUDA-enabled PyTorch build compatible with your system before installing PyTorch Geometric.

## Reproducibility

The experiments set fixed random seeds and expose configuration dictionaries for network size, traffic probability, frame length, training episodes, learning rate, and reward weights.

The comprehensive notebook also includes configuration grids and helpers for multi-seed evaluation.

## Project structure

```text
GNNStudy/
├── GNNClaude.ipynb          # Comprehensive benchmark
├── Untitled6GNNRL.ipynb     # Colab-oriented comparative study
└── README.md
```

## Technologies

- Python
- PyTorch
- PyTorch Geometric
- NetworkX
- NumPy
- Pandas
- Matplotlib
