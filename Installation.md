### Requirements
Torch-Pruning only relies on PyTorch and Numpy. PyTorch>=1.12 is recommended. 
If you are interested in the benchmark in this repository, additional packages are required.
```bash
pip install -r requirements.txt  # install dependencies
```

### Install

* Through pip:
```bash
pip install --upgrade torch-pruning
```
* Manually Installation:
```bash
git clone https://github.com/VainF/Torch-Pruning.git
cd Torch-Pruning                 # change dir to torch_pruning
python setup.py install          # install torch_pruning
```
* Or just copy the Torch-Pruning/torch_pruning module into your own projects.

### Validate

```python
python -c "import torch_pruning"
```

### Uninstall
```bash
pip uninstall torch_pruning
```
