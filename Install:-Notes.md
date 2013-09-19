<!-- Name: Install_Notes -->
## Requirements
The program requires:
* the **Python 2 interpreter** (at least v.2.6, also see `[0]`), 
* **numpy**, 
* **matplotlib**, 
*  and **sympy**. 

***

[Numpy](http://numpy.scipy.org/) is needed for all the numeric computations. On a Debian system, python and numpy may be installed running:

 `# aptitude install python python-numpy`

***

Plotting requires [matplotlib](http://matplotlib.sourceforge.net/):

 `# aptitude install python-matplotlib`

***

The symbolic analysis capabilities rely on [sympy](http://code.google.com/p/sympy/). Any version of sympy will do if you are interested only in numeric simulations, but, if you run symbolic simulations, *sympy version 0.7.3 or higher* is needed.

 `# aptitude install python-sympy`

`[0]` Python 3 is currently unsupported, but since all the dependencies support it, porting is possible, albeit it has a low priority for the time being.

## Install

The project is hosted on GitHub: to run ahkab, you can [download a tarball containing the source code](https://github.com/ahkab/ahkab/archive/master.zip) or check out the code [as explained here](https://github.com/ahkab/ahkab). 

If you don't have [git](http://git-scm.com/) already installed:

 `# aptitude install git`

Alternatively, using subversion is also possible.

You can install the module for your user on your *UNIX system with the distutils script provided:

 `python setup.py install --prefix=~/.local`

## Runtime

ahkab can be run from **the command line** or **inside a python script**. For the following to work, you need to add a link named `ahkab` to `ahkab/__main__.py` to your `$PATH`. See the wiki for more information.

A typical command line is:

 `$ ahkab -o graph.dat <netlist file>`

See `ahkab --help` for command line switches.
 
## Thanks
Many thanks to the developers of the above libraries, their effort made this project possible. :)