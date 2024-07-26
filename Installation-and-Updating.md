# Overview
Generally, the installation will follow these steps:

0. Installing dependencies, including the Rust compiler and maturin
1. Cloning and entering the repository directory
2. Compiling the Rust code for your OS
3. Installing the package through Python

These steps may differ depending on your OS. I will outline some of the steps here for Linux, though on Windows and MacOS the steps will be similar.

## Installation (Linux)
### Step 0. Installing Dependencies
#### Rust
Before beginning, it is important to install the Rust compiler. A detailed description on installing the Rust compiler can be found [here](https://www.rust-lang.org/tools/install), however the simplest way is by using `rustup`, which can be accomplished by executing
```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
If you already have rust installed, make sure it is up-to-date by running `rustup update`.

#### Python
After Rust is installed, it is important to make sure Python is also installed. This code requires Python3.11+. This version of python can be installed many ways depending on your distro, so I will leave that to the user to figure out. This code also requires pip to be installed, which can be done after python is installed by executing
```sh
python3 -m ensurepip --default-pip
```
If this does not work, there are a few ways to acquire pip which are outlined [here](https://packaging.python.org/en/latest/tutorials/installing-packages/). It is worth noting that pip may be maintained by your distro.

The typical dependencies will be installed when you install the package directly in a future step, however if you intend to use the CUDA functionality there are a few extra steps which must first be taken. Assuming you have an nvidia GPU, the CUDA toolkit must be installed from [here](https://developer.nvidia.com/cuda-toolkit). At the time of writing this page (July 2024), it is suggested that either version 11 or 12 is used, as this will have the best compatibility with CuPy, and also the automatic pip configuration.

#### Maturin
In order to compile the Rust code on your machine for us with python code, you will need the PyO3 module `maturin`. Details on the package and installation can be found [here](https://github.com/PyO3/maturin), however it can typically just be installed via
```sh
pip install maturin
```

### Step 1. Cloning
This step should be straightforward for those familiar with git and github, however for those who are not, it can simply be accomplished by executing the command
```sh
git clone https://github.com/baf57/tpx3_toolkit && cd tpx3_toolkit
```

### Step 2. Compiling
Compiling the Rust code is also simple, though likely not as familiar to most users as clone the repository. To compile the Rust code, the following command can be run from within the `tpx3_toolkit` root directory
```sh
maturin develop --release
```
Note that whenever any modifications to the Rust code are performed, this command will need to be re-executed in order for them to be reflected in python.

### Step 3. Final Installation
#### Without CUDA
After the Rust code is compiled, the package can be installed. It is recommended that a [virtual environment](https://docs.python.org/3/library/venv.html) is utilized in order to better maintain universal system packages and minimize dependency conflicts. To install the package execute
```sh
pip install -e /path/to/tpx3_toolkit
```
from within the directory where you would like to use the toolkit. Note that `/path/to/tpx3_toolkit` is simply the full path to the tpx3_toolkit root directory (where you cloned the repository to on your computer in step 1 above). This command should install all dependencies. Further note that, the `-e` flag allows for easier updating in the future, though is not explicitly needed.

#### With CUDA
If parallelization benefits utilizing CUDA are desired, then there is an alternative installation. First, it is necessary to know which version of the CUDA toolkit is installed. This can be determined by executing
```sh
nvidia-smi
```
and noting the "CUDA version" on the first line of output.
If version 11 is installed, then the package can be installed by executing
```sh
pip install -e /path/to/tpx3_toolkit[CUDA11]
```
Alternatively, if version 12 is installed, then executing
```sh 
pip install -e /path/to/tpx3_toolkit[CUDA12]
```
should be used instead. Versions below 11 are not supported, although versions above 12 can go to the [CuPy website](https://docs.cupy.dev/en/stable/install.html) in order to get more specific information on installation. The `-e` flag again is optional, though recommended, as described above.

## Updating (Linux)
If the installation instructions are followed as above (specifically the use of the `-e` flag), updating the package is as simple as executing
```sh
cd \path\to\tpx3_toolkit && git pull
```
If, however, the `-e` flag was not used, or if the package dependencies list updates, it may be necessary to repeat step 3 as outlined above. In either case, it cannot hurt to repeat step 3.
