Installation for GPU
--------------------

If you are using GPU enabled Tensorflow, you should set up the CUDNN_HOME
environment variable to point where the CUDNN should be found (the head
folder not the lib one).

From the root folder of your code:

Installing for bash shells

```
$ cd distro_tf_gpu
$ source ./install_mpi_tf.sh
```

Installing for C-shells

```
$ cd distro_tf_gpu
$ source ./install_mpi_tf.csh
```

Afterwards, you will be in a virtual python environment that
encapsulates the tensorflow changes (Your
shell prompt should look differently).

```
[py_distro] $
```
