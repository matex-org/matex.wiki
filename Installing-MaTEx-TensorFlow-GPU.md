If you are using GPU enabled Tensorflow, you should set up the CUDNN_HOME, CUDA_HOME, MPI_HOME and PYTHONHOME
environment variables to point where the CUDNN library, the CUDA SDK, the MPI development files and Python 3.4 home directory should be found (the head folder not the lib one).

For example, for bash shells:

```
$ export CUDA_HOME=/where/nvcc/resides
$ export CUDNN_HOME=/where/cudnn/resides
$ export MPI_HOME=/where/mpi.h/lives
$ export PYTHONHOME=/where/tensorflow/packages/will/be/installed 

```
After all the preparation is complete. You can start your installation from the root folder of your code:

Installing for bash shells

```
$ cd gpu/py3.x
$ source ./install_mpi_tf.sh
```

Installing for C-shells

```
$ cd gpu/py3.x
$ source ./install_mpi_tf.csh
```

Afterwards, you will be in a virtual python environment that
encapsulates the tensorflow changes (Your
shell prompt should look differently).

```
[py_distro] $
```


Note for DGX-1 and CUDA 8 users
--------------------------------

The default wheel uses CUDA 7.5. However, we have provided an option to install the wheel that support CUDA 8 and CUDNN 5.1. You just need to pass the parameter 8 to the installation script:

```
$ cd gpu/py3.x
$ source ./install_mpi_tf.csh 8
```