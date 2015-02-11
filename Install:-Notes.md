<!-- Name: Install_Notes -->
## Requirements
The program requires:
* the **Python 2** or **Python 3** interpreter (at least v.2.6 for Python2, at least v.3.3 for Python3), 
* **numpy>=1.7.0**,
* **scipy>=0.14.0**, 
*  and **sympy>=0.7.5**. 

Strongly recommended:
* **matplotlib>=1.1.1**, 
* **nose** for running the test suite.

Please try to use an up-to-date version of the libraries instead of the bare minimum required.

***

[Numpy and Scipy](http://www.scipy.org/) are needed for all the numeric computations. On a Debian system, Python, Numpy and Scipy may be installed running:

 `# aptitude install python python-numpy python-scipy`

***

The symbolic analysis capabilities rely on the amazing [sympy](http://www.sympy.org/). Any version of sympy will do if you are interested only in numeric simulations, but, if you run symbolic simulations, *sympy version 0.7.5 or higher* is needed.

 `# aptitude install python-sympy`

***

Plotting requires [matplotlib](http://matplotlib.sourceforge.net/):

 `# aptitude install python-matplotlib`


## Install

The project is hosted on GitHub and [on PyPI](https://pypi.python.org/pypi/ahkab/): to run ahkab, you can:
* run `pip install ahkab --user`,
* [download a tarball containing the source code](https://github.com/ahkab/ahkab/archive/master.zip),
* or check out the latest code [as explained here](https://github.com/ahkab/ahkab). 

If you choose not to use PIP, you will need to install the module manually for your user on your *UNIX system with the `distutils` script provided:

 `python setup.py install --prefix=~/.local`

## Runtime

ahkab can be run from **the command line** or **inside a python script**. For the following to work, you need to add A link named `ahkab` should be added to `~/.local/bin` automatically by `distutils` when you run the command above. 

A typical command line is:

 `$ ahkab -o graph.dat <netlist file>`

See `ahkab --help` for command line switches.
 
## Thanks
Many thanks to the developers of the above libraries, their effort made this project possible. :)