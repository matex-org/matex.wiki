## MaTEx Deep Learning Performance

### Experimental Testbed and Software Description: 

1) Eight nodes, each of which has an Intel 20-core Haswell, InfiniBand FDR with OpenMPI 1.8.3, NVIDIA K40m GPUs using CUDA 7.5 and cuDNN 4.

2) Twenty nodes, each of which has an Intel 20-core IvyBridge, InfiniBand FDR with OpenMPI 1.8.4

### Neural Networks

We test AlexNet, GoogLeNet, InceptionV3 and ResNet50 networks.  

MLP consists of two layers of 800 features each.

CNN consists of two convolution layers of 16 and 32 features, with 5x5 windows, stride of 2, and after each a 2x2 max pooling layer, followed by a fully connected layer of 500 features.

### Results

![On Testbed 1]()

![On Testbed 2]()