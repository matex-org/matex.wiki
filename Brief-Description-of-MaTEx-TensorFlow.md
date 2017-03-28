MaTEx-TensorFlow provides a distributed memory implementation of TensorFlow using MPI.

The code is available in src/deeplearning/tensorflow

MaTEx TensorFlow supports data parallelism (input dataset is split in compute nodes and the model/gradients are averaged at each step using MPI All-to-all reduction). 
Please read the arxiv paper (User-transparent Distributed TensorFlow - https://arxiv.org/abs/XXXX.XXXX) for more details.