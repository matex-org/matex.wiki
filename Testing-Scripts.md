Python scripts to assist in building and training deep learning algorithms in TensorFlow.
Additionally, Bash scripts are included to provide tests for these Python scripts and for MaTEx TensorFlow 
itself.

Required Packages (All should be installed when MaTEx TensorFlow is installed)
-----------------
* MaTEx TensorFlow, either CPU or GPU version
* Keras 1.2.2 (not compatible with Keras 2.0)
* mpi4py 2.0.0+
* NumPy 1.12.1+
* Six 1.10.0+

keras_nets.py provides classes for the following networks:
* LeNet3
* AlexNet
* GoogLeNet
* InceptionV3
* ResNet50

e.g.
```python
net = AlexNet()

...

feed_dict={net.x: data, net.y_:labels}

...

loss = categorical_crossentropy(net.y_, net.y)
```

Each of which has properties x, a placeholder for data, y_, a placeholder for labels, and y, the predicted output.

Testing Scripts, Backend Scripts, and Data
---

Run test1.sh and test4.sh on 1 and 4 nodes.

```
sbatch test1.sh
sbatch test4.sh
```

Additional files used for testing:
* pnetcdf.py: helper functions for loading PNetCDF files
* mnist.csv: MNIST Dataset as a CSV for testing
* mnist_train.nc, mnist_test.nc: MNIST Dataset as PNetCDFs for testing
* keras_layers.py: helper Keras layers for constructing networks in keras_nets.py
* test1.sh: testing script for 1 node
* test4.sh: testing script for 4 nodes
* lenet3.py: testing script which trains LeNet3 network
* time_test.py: testing script computing timings for ImageNet model networks
