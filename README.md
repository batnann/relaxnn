
Relaxation Neural Networks(RelaxNN)
=============
A deep learning framework for solving the nonlinear hyperbolic systems.  
![image](fig/relaxation.png)

This repository contains the official implementation for the paper: [Capturing Shock Waves by Relaxation Neural Networks](https://arxiv.org/abs/2404.01163)

Table of Contents
-----------------

-   [Installation](#installation)
-   [Quickstart](#quickstart)
-   [Citation](#citation)
-   [Authors](#authors)
-   [License](#license)


Installation
---------------

The verified Linux environment uses:

* Python 3.13.9
* PyTorch 2.11.0
* NumPy 2.4.4

The project requires Python 3.12 or newer; `.python-version` selects Python 3.13 by default. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and Git first. The commands below use Bash and should be run from the repository root after cloning.

Training uses `torch.compile`, so a C++ compiler such as `g++` must be available. The first training run includes compilation time before the initial losses are logged.

Clone the repository and install the dependencies recorded in `uv.lock`:

```bash
git clone https://github.com/zhounan-sjtu/relaxnn.git
cd relaxnn
uv python install 3.13
uv sync --locked
```

The reference data needed by the default configurations are included in `data/clawpack_data/`; a separate Clawpack installation is not required to run these examples.

Quickstart
-----

First, check the training pipeline with a two-epoch Burgers sine run on the CPU:

```bash
RUN_ID="smoke-$(date +%Y%m%d-%H%M%S)"
CUDA_VISIBLE_DEVICES=-1 RUN_ID="$RUN_ID" uv run bash relaxnn/run_main.sh \
    --config.TrainConfig.epochs=2 \
    --config.TrainConfig.history_every=1 \
    --config.TrainConfig.log_every=1
```

This short run checks that the code executes; it does not reproduce the paper's accuracy. The script defaults to `relaxnn/config/burgers.py`, model `burgers`, and random seed `1`.

The run directory contains `config.json`, `history.csv`, training logs, and the final checkpoint under `model_state_dict/`. For the short run above, evaluate that checkpoint in the same terminal:

```bash
RUN_DIR="_output/relaxnn/burgers/sine/collection_points/5000/$RUN_ID"
MPLBACKEND=Agg CUDA_VISIBLE_DEVICES=-1 uv run python -m relaxnn.evaluate \
    "$RUN_DIR" --target_t 0.5 --checkpoint_epoch 2
```

The comparison plot is saved to `$RUN_DIR/slice_pool/epoch_2_t_0.5.png`. `--target_t` is required; omit `--checkpoint_epoch` to select the latest checkpoint. `history.csv` records training losses, MAE, and relative L2 error.

To run the full default experiment (300,000 epochs) on the first NVIDIA GPU:

```bash
CUDA_VISIBLE_DEVICES=0 uv run bash relaxnn/run_main.sh
```

Set `CUDA_VISIBLE_DEVICES` to the GPU index available on your machine, or to `-1` to use the CPU. Set it explicitly when using the shell scripts, which otherwise default to GPU index `3`. GPU execution also requires an NVIDIA driver compatible with the installed PyTorch build.

To select another configuration, use `CONFIG_PATH` and `MODEL`, for example:

```bash
CUDA_VISIBLE_DEVICES=0 CONFIG_PATH=relaxnn/config/euler.py MODEL=euler_v3 \
    uv run bash relaxnn/run_main.sh
```

Output paths, model settings, and training schedules are defined in the selected configuration file. Evaluation requires the run directory containing `config.json` and a saved checkpoint.

Reference data were generated with [Clawpack](https://www.clawpack.org/). Dataset parameters and column descriptions are in [data information.txt](data/clawpack_data/data%20information.txt). The optional WPINN implementation is maintained on the [wpinn branch](https://github.com/zhounan-sjtu/relaxnn/tree/wpinn).

Citation
-------

```
@misc{zhou2024capturing,
      title={Capturing Shock Waves by Relaxation Neural Networks}, 
      author={Nan Zhou and Zheng Ma},
      year={2024},
      eprint={2404.01163},
      archivePrefix={arXiv},
      primaryClass={math.NA}
}
```


Authors
-------

* Nan Zhou | [@batnan](https://github.com/zhounan-sjtu)
* Zheng Ma | [@mazheng](https://github.com/mazhengcn)


License
-------

[Apache License 2.0](LICENSE)
