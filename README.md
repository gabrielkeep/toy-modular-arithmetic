# Toy Modular Arithmetic

Study notebook for understanding modular addition and small neural-network experiments on a controlled arithmetic task.

## Project Goal

The central task is to model modular addition:

```text
y = (a + b) mod 17
```

The notebook builds intuition from hand-computed examples, constructs a small synthetic dataset, wraps it in PyTorch dataset/data loader utilities, and trains/evaluates a compact neural model. The project is intentionally small so the behavior of the model is easier to inspect than it would be on a large external dataset.

## Repository Contents

- `script.ipynb`: main exploratory notebook for the modular arithmetic task.
- `environment.yml`: Conda environment designed to work on Linux/Ubuntu and other platforms.
- `.gitignore`: excludes generated Arrow datasets, caches, local environments, and model checkpoints.

## Data

The local `data/` directory is not committed to GitHub. It contains generated Arrow/cache files, including files larger than GitHub's normal file-size limit.

To reproduce the work on another machine, open `script.ipynb` and rerun the notebook cells that create the synthetic modular-addition dataset.

## Environment Setup On Ubuntu/Linux

Install Miniconda or Anaconda, then create the environment from this file:

```bash
conda env create -f environment.yml
conda activate toy
python -m ipykernel install --user --name toy --display-name "Python (toy)"
```

Then start Jupyter:

```bash
jupyter lab
```

Open `script.ipynb` and select the `Python (toy)` kernel.

## Notes

- The environment uses CPU-only PyTorch through the `pytorch` channel.
- If the Linux machine has an NVIDIA GPU and CUDA configured, remove `cpuonly` from `environment.yml` and install the CUDA-enabled PyTorch build recommended for that machine.
- Large generated files and checkpoints should stay outside Git. If a trained model needs to be shared later, use GitHub Releases, Hugging Face Hub, cloud storage, or Git LFS.
