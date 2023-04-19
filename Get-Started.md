## Setup Torch-Pruning

### Install
* Through pip:
```bash
pip install torch-pruning
```
* Manually Installation:
```bash
git clone https://github.com/VainF/Torch-Pruning.git
cd Torch-Pruning                 # change dir to torch_pruning
pip install -r requirements.txt  # install dependencies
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
