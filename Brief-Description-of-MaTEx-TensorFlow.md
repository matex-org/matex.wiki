MaTEx-TensorFlow provides a user-transparent distributed memory implementation of TensorFlow using MPI.

For more details, please read our Arxiv paper (User-transparent Distributed TensorFlow - https://arxiv.org/abs/1704.04560).

Features:
This git folder has all the requirements to install and run the alpha release of MPI enabled tensorflow. This version is based on the 1.0.0 release of TensorFlow. It is based on modified parts of the back end of tensorflow with MPI enabled operators and it will transparently parallelize the tensorflow applications, as long as the data is initialize partitioned across the computational resources. This package contains wheels for both CPU and GPU versions.
MaTEx TensorFlow supports data parallelism (input dataset is split in compute nodes and the model/gradients are averaged at each step using MPI All-to-all reduction). 
