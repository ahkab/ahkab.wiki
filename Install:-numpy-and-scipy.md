## How to install numpy and scipy on a debian-based system

Debian ships with the `python-numpy` and `python-scipy` packages. As of writing, the versions of `numpy` and `scipy` available in Debian Stable are 1.6.2 and 0.10.1, while the up-to-date versions are 1.8.0 and 0.13.0, respectively.

It is well worth to update the system.

Installing the packages system-wide with `pip` would overwrite the files installed through `apt` and potentially lead to trouble. Much better to have independent, user-only libraries available on request.

### Install the numpy and scipy build dependencies.

As **root**:

```bash
apt-get build-dep python-scipy
```
`numpy` and `scipy` can run faster if they're built with the *accelerated basic linear algebra subroutines* (BLAS) libraries support.

As **root**:

```bash
apt-get install liblapack-dev libatlas-base-dev
```

### Install python-virtualenv and create a local virtual environment.

As **root**:

```bash
 apt-get install python-virtualenv
 exit
```

As **normal user**:

```bash
virtualenv ~/<your virtualenv path of choice>
source ~/<your virtualenv path of choice>/bin/activate
```

### Build numpy and scipy

After sourcing the `virtualenv` activation path, as shown above, you can run all of the following as **normal user**, since none of it will affect the packages installed on your system but they will be local to your environment.

Export the libaries path and call `pip` to compile `numpy` and `scipy`:

```bash
export LAPACK=/usr/lib/liblapack.so
export ATLAS=/usr/lib/libatlas.so
export BLAS=/usr/lib/libblas.so
pip install numpy
pip install scipy
```

You can check you compiled numpy and scipy with **BLAS** libraries installed with `show_config()`:

```bash
$ python -c 'import numpy; numpy.show_config()'
```

On my system I get:

```
atlas_threads_info:
    libraries = ['lapack', 'ptf77blas', 'ptcblas', 'atlas']
    library_dirs = ['/usr/lib/atlas-base/atlas', '/usr/lib/atlas-base']
    define_macros = [('ATLAS_INFO', '"\\"3.8.4\\""')]
    language = f77
    include_dirs = ['/usr/include/atlas']
blas_opt_info:
    libraries = ['ptf77blas', 'ptcblas', 'atlas']
    library_dirs = ['/usr/lib/atlas-base']
    define_macros = [('ATLAS_INFO', '"\\"3.8.4\\""')]
    language = c
    include_dirs = ['/usr/include/atlas']
atlas_blas_threads_info:
    libraries = ['ptf77blas', 'ptcblas', 'atlas']
    library_dirs = ['/usr/lib/atlas-base']
    define_macros = [('ATLAS_INFO', '"\\"3.8.4\\""')]
    language = c
    include_dirs = ['/usr/include/atlas']
lapack_opt_info:
    libraries = ['lapack', 'ptf77blas', 'ptcblas', 'atlas']
    library_dirs = ['/usr/lib/atlas-base/atlas', '/usr/lib/atlas-base']
    define_macros = [('ATLAS_INFO', '"\\"3.8.4\\""')]
    language = f77
    include_dirs = ['/usr/include/atlas']
lapack_mkl_info:
  NOT AVAILABLE
blas_mkl_info:
  NOT AVAILABLE
mkl_info:
  NOT AVAILABLE
```

### Troubleshooting

For some reason, the gf77 atlas lib is not found on machine I own, and installing scipy fails. I do not understand why, but correcting LD_LIBRARY_PATH manually fixed it.

```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/lapack:/usr/lib/atlas-base
```