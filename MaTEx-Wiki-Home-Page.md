MaTEx is a collection of parallel machine learning and data mining (MLDM) algorithms, targeted for desktops, supercomputers and cloud computing systems. MaTEx provides a handful of widely used algorithms in Clustering, Classification and Association Rule Mining (ARM).

MaTEx provides high performance implementations of Deep Learning algorithms (Deep Neural Networks, Convolutional Neural Networks and Autoencoders). The implementations use MPI for inter-node communication and multi-threading/CUDA (cuDNN) for intra-node execution, by using Google TensorFlow as the baseline.

MaTEx also supports K-means, Spectral Clustering algorithms for Clustering, Support Vector Machines, KNN algorithms for Classification, and FP-Growth for Association Rule Mining.

MaTEx uses state-of-the-art programming models such as Message Passing Interface (MPI), CUDA and multi-threading models for targeting massively parallel systems readily available on modern desktops, supercomputers and cloud computing systems.

MaTEx is available as an open source software on github: github page

MaTEx bundles required software for parallel computing such as mpich-3.1. These package are automatically built, if they are not found on your system. Please refer to the support page for more details.