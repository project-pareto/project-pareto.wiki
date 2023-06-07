# Howtos for Jupyter

## Debug environment/kernel issues in Jupyter notebooks

Jupyter kernels are set at the global level (of the user account of the machine where Jupyter is running), and therefore can cause hard-to-find bugs if the kernel does not correspond to the Python executable of the Conda environment where the `jupyter` process was started.

To account for this, displaying the path of the Python interpreter executable "from inside" can be useful for debugging. In a Jupyter notebook, add the following in or at the end of any code cell, and run it:

```py
import sys; sys.executable
```