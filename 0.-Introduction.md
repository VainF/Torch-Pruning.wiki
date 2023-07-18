
<div align="center">
<img src="https://github.com/VainF/Torch-Pruning/raw/master/assets/intro.png" width="50%">
</div>


**Welcome to the Torch-Pruning Tutorial!**

Torch-Pruning (TP) is a simple tool for structural pruning. It aims at minimizing the human effort during pruning with the help of DepGraph, a non-deep graph method to model the complicated dependency in networks.

TP enables structural pruning for a wide range of neural networks, including [Large Language Models (LLMs)](https://github.com/horseee/LLM-Pruner), [Diffusion Models](https://github.com/VainF/Diff-Pruning), [Vision Transformers](https://github.com/VainF/Torch-Pruning/blob/master/benchmarks/prunability), [Yolov7](https://github.com/VainF/Torch-Pruning/blob/master/benchmarks/prunability/readme.md#3-yolo-v7), [yolov8](https://github.com/VainF/Torch-Pruning/blob/master/benchmarks/prunability/readme.md#2-yolo-v8), FasterRCNN, SSD, KeypointRCNN, MaskRCNN, ResNe(X)t, ConvNext, DenseNet, ConvNext, RegNet, FCN, DeepLab, etc. Different from [torch.nn.utils.prune](https://pytorch.org/tutorials/intermediate/pruning_tutorial.html) that zeroizes parameters through masking, Torch-Pruning deploys a (non-deep) graph algorithm called DepGraph to remove parameters and channels physically.

This tutorial is still under development!