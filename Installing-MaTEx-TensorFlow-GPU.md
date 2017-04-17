If you are using GPU enabled Tensorflow, you should set up the CUDNN_HOME, CUDA_HOME, MPI_HOME and PYTHONHOME
environment variables to point where the CUDNN library, the CUDA SDK, the MPI development files and Python 3.4 home directory should be found (the head folder not the lib one).

From the root folder of your code:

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
