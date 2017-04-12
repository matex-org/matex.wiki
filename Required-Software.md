The required software package are given below:

- GCC 4.9.2 or above
- OpenMPI 1.8.3 or above
- Python 3.4.2
- Autoconf, Make and m4
- Virtualenv and PIP 8 or above
- Access to the internet during the installation
- TCSH or Bash shell
- Linux Kernel above 3 **
- For GPU enabled clusters: CUDNN 4 and CUDA 7.5

Please note that the kernel requirement is in asterick. That is because it is
a tensorflow requirement that can be circumvented by our scripts and setup
(more on that later).

Moreover, be aware that the CUDA environment when using an GPU cluster MUST
be functional. This means that the correct binaries and libraries are in the
correct place and pointed by the correct environment (i.e PATH and
LD_LIBRARY_PATH).
