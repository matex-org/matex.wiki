MaTEx-TensorFlow provides a user-transparent distributed memory implementation of TensorFlow using MPI.

The code is available in 
    src/deeplearning/tensorflow

Deep Learning (DL) algorithms have become the de facto choice for data analysis. Several DL implementations -- primarily limited to a single compute node -- such as Caffe, TensorFlow, Theano and Torch have become readily available. Distributed DL implementations capable of execution on large scale systems are becoming important to address the computational needs of large data produced by scientific simulations and experiments. Yet, the adoption of distributed DL faces significant impediments: 1) Most implementations require DL analysts to modify their code significantly -- which is a show-stopper, 2) Several distributed DL implementations are geared towards cloud computing systems -- which is inadequate for execution on massively paper supercomputers.

This software release aims to alleviate the transition between single node DL frameworks and full distributed high performance DL frameworks. We provide a distributed memory DL implementation by incorporating required changes in the TensorFlow runtime itself. This dramatically reduces the entry barrier for using distributed TensorFlow implementation. We use Message Passing Interface (MPI) -- which provides performance portability, especially since MPI specific changes are abstracted from users. Lastly -- and arguably most importantly -- we make our implementation available for broader use, under the umbrella of Machine Learning Toolkit for Extreme Scale (MaTEx) at http://hpc.pnl.gov/matex.

This git folder has all the requirements to install and run the alpha release of MPI enabled tensorflow. This version is based on the 1.0.0 release of tensorflow. It is based on modified parts of the back end of tensorflow with MPI enabled operators and it will transparently parallelize the tensorflow applications, as long as the data is initialize partitioned across the computational resources. This packages contains wheels for both CPU and GPU versions.
MaTEx TensorFlow supports data parallelism (input dataset is split in compute nodes and the model/gradients are averaged at each step using MPI All-to-all reduction). 

Please read the arxiv paper (User-transparent Distributed TensorFlow - https://arxiv.org/abs/XXXX.XXXX) for more details.