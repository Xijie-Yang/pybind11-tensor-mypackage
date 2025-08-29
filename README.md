# A Minimum Example Running C++ Functions on PyTorch Tensors Using pybind11

## Create Environment

```sh
conda create -y -n 250829-pybind11-tensor python=3.11
conda activate 250829-pybind11-tensor
```

## Build This Package

```sh
# https://pybind11.readthedocs.io/en/stable/compiling.html#modules-with-setuptools
# To use pybind11 inside your setup.py, you have to have some system to ensure that pybind11 is installed when you build your package.
pip install pybind11
# https://pytorch.org/get-started/previous-versions/
pip install torch==2.7.1 torchvision==0.22.1 --index-url https://download.pytorch.org/whl/cu118

pip install .
```

## Use This Package

```sh
python main.py
```
