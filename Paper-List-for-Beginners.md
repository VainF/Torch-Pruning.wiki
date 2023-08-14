## Welcome to the Torch-Pruning Paper List!

This list is designed for beginners who are interested in learning more about the details of Torch-Pruning & DepGraph.

[DepGraph](https://openaccess.thecvf.com/content/CVPR2023/html/Fang_DepGraph_Towards_Any_Structural_Pruning_CVPR_2023_paper.html) is not a pruning algorithm itself; rather, it serves as a grouping algorithm used to analyze the dependency in networks. To enable pruning, DepGraph should be combined with existing pruning methods like [Magnitude Pruning](https://arxiv.org/abs/1608.08710) or [Taylor Pruning](https://arxiv.org/pdf/1611.06440.pdf). 

## Must-read Papers

| Title & Authors | Figure | Links |
|:----|  :----: | :---:|
|[![Publish](https://img.shields.io/badge/Conference-ICLR'17-blue)]()<br>[Pruning Convolutional Neural Networks for Resource Efficient Inference](https://arxiv.org/pdf/1611.06440.pdf) <br> *Pavlo Molchanov, Stephen Tyree, Tero Karras, Timo Aila, Jan Kautz* <br><br> "We propose a new formulation for pruning convolutional kernels in neural networks to enable efficient inference. We interleave greedy criteria-based pruning with finetuning by backpropagation—a computationally efficient procedure that maintains good generalization in the pruned network. We propose a new criterion based on Taylor expansion that approximates the change in the cost function induced by pruning network parameters." | <img width="1000" src="https://github.com/VainF/Torch-Pruning/assets/18592211/68c179a6-68f7-40f7-9e6f-4a8d1bac2827"> | [Torch-Pruning Implementation](https://github.com/VainF/Torch-Pruning/blob/78774ae010b0ebddfca6583ba2df4ceea9c8a3b1/torch_pruning/pruner/importance.py#L36) |
|[![Publish](https://img.shields.io/badge/Conference-ICLR'17-blue)]() <br> [Pruning Filters for Efficient ConvNets](https://arxiv.org/abs/1608.08710) <br> *Hao Li, Asim Kadav, Igor Durdanovic, Hanan Samet, Hans Peter Graf* <br><br> "We present an acceleration method for CNNs, where we prune filters from CNNs that are identified as having a small effect on the output accuracy. By removing whole filters in the network together with their connecting feature maps, the computation costs are reduced significantly. In contrast to pruning weights, this approach does not result in sparse connectivity patterns. Hence, it does not need the support of sparse convolution libraries and can work with existing efficient BLAS libraries for dense matrix multiplications." | <img width="1000" src="https://github.com/VainF/Torch-Pruning/assets/18592211/fa7ee002-3c4a-48ff-9f6b-03cb17b6e8c8"> | [Torch-Pruning Implementation](https://github.com/VainF/Torch-Pruning/blob/78774ae010b0ebddfca6583ba2df4ceea9c8a3b1/torch_pruning/pruner/importance.py#L221) |


