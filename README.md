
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

Train the Burgers sine example:

```bash
CUDA_VISIBLE_DEVICES=0 uv run bash relaxnn/run_main.sh
```

Training settings are in `relaxnn/config/burgers.py`. Set `CUDA_VISIBLE_DEVICES=-1` to use the CPU.

Evaluate the latest checkpoint:

```bash
MPLBACKEND=Agg CUDA_VISIBLE_DEVICES=0 uv run python -m relaxnn.evaluate \
    path/to/run --target_t 0.5
```

Replace `path/to/run` with the training output directory, for example `_output/relaxnn/burgers/sine/collection_points/5000/<timestamp>`. Plots are saved in its `slice_pool/` folder.

Reference data: [Clawpack](https://www.clawpack.org/), with details in [data information.txt](data/clawpack_data/data%20information.txt). WPINN code: [wpinn branch](https://github.com/zhounan-sjtu/relaxnn/tree/wpinn).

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
* Zheng Ma | [@wudyma](https://github.com/wudyma)


License
-------

[Apache License 2.0](LICENSE)
