<!-- Name: NetlistSyntax -->

This electronic circuit simulator has a SPICE-like syntax.

Circuits are described in text files called _netlists_.

Each line in a netlist file falls in one of these categories:

 * The title.
 * A element declaration.
 * A analysis declaration.
 * A directive declaration (eg. `.ic` or `.end`).
 * A comment. Comments start with `*`.
 * A continuation line. Continuation lines start with `+`.
 * Blank line (ignored).

*Table of Contents*

1. [Title](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-title)
1. [Elements](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-elements)
   1. [Linear elements](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-linear-elements)
      1. [Resistors](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-resistors)
      1. [Capacitors](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-capacitors)
      1. [Inductors](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-inductors)
      1. [Mutual Inductors](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-mutual-inductors)
      1. [Voltage-controlled switch](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-voltage-controlled-switch)
      1. [Independent sources](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-independent-sources)
         1. [Voltage source](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-voltage-source)
         1. [Current source](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-current-source)
      1. [Dependent sources](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-dependent-sources)
         1. [Voltage controlled voltage source (vcvs)](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-voltage-controlled-voltage-source-vcvs)
         1. [Voltage controlled current source (vccs)](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-voltage-controlled-current-source-vccs)
   1. [Non-linear elements](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-non-linear-elements)
      1. [Diode](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-diode)
      1. [MOS Transistor](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-mos-transistor)
      1. [User-defined elements](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-user-defined-elements)
1. [Other](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-other)
1. [Subcircuit calls](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-subcircuit-calls)
1. [Device models](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-device-models)
   1. [Rudimentary EKV 3.0 MOS model](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-rudimentary-ekv-30-mos-model)
   1. [Square-law MOS model](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-square-law-mos-model)
   1. [DIODE model](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-diode-model)
   1. [TANH(x)-shaped switch model](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-tanhx-shaped-switch-model)
1. [Types of analyses](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-types-of-analyses)
   1. [Operating point (OP)](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-operating-point-op)
   1. [DC sweep](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-dc-sweep)
   1. [Transient analysis](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-transient-analysis)
   1. [AC](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-ac)
   1. [Periodic Small Signal](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-periodic-small-signal)
   1. [Symbolic small-signal and Transfer function](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-symbolic-small-signal-and-transfer-function)
1. [Other directives](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-other-directives)
   1. [End](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-end)
   1. [Ends](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-ends)
   1. [Ic](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-ic)
   1. [Include](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-include)
   1. [Subckt](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-subckt)
   1. [Plot](https://github.com/ahkab/ahkab/wiki/Help:-Netlist-Syntax#wiki-plot)

## Title
The title is a special type of comment and it is **always the first line in the file**.

*Do not put any other directive here, it will be silently ignored.*

## Elements

**General syntax:**

In general, an element is declared with the following general syntax:

`<K><description_string> <n1> <n2> [value] [<option>=<value>] [...] ...`

Where:

 * `<K>` is a character, a unique identifier for each type of element (e.g. R for resistor)
 * `<description_string>` is a string without spaces (e.g 1)
 * `<n1>`, a string, is the node of the circuit to which the anode of the element is connected.
 * `<n2>`, a string, is the node of the circuit to which the cathode of the element is connected.
 * `[value]` if supported, is the 'value' of the element, in mks (e.g. R1 1 0 500k)
 * `<option>=<value>` are the parameters of the element

**Notes:**

Nodes may have any label, without spaces, except the _reference_ _node_ (GND) which has to be `0`.

## Linear elements

### Resistors

**General syntax:**

`R<string> n+ n- <value>`

* `n+` and `n-` are the element nodes.
* `value` is the element resistance. It may any non-zero value (negative values are supported too).

**Example:**
```
R1 1 0 1k
RAb_ input output 1e6
```

### Capacitors

**General syntax:**

`C<string> n+ n- <value> [ic=<value>]`

* `n+` and `n-` are the element nodes.
* `value` is the capacitance in Farads.
* `ic=<value>` is an optional attribute that can be set to provide an initial value for a transient simulation. See also the discussion of the UIC=<value> parameter in TRAN simulations.

**Example:**

```
C1 1 0 1u
Cfeedback out+ in- 1e6
```

### Inductors

**General syntax:**

`L<string> n+ n- <value> [ic=<float>]`

* `n+` and `n-` are the element nodes.
* `value` is the inductance in Henry.
* `ic=<value>` is an optional attribute that can be set to provide an initial value for a transient simulation. See also the discussion of the UIC=<value> parameter in TRAN simulations.

**Example:**
```
L1 1 0 1u
Lchoke inA inB 1e6
```

### Mutual Inductors

**General syntax:**

Either:

`K<string> <inductor1> <inductor2> <value>`

or

`K<string> <inductor1> <inductor2> k=<value>`

* `<inductor1>` and `<inductor2>` are the coupled inductors. They need to be specified before the coupling can be inserted.
* `value` is the coupling factor, `k`. It is a needs to be less than 1.

More information is available in the [MutualInductors] page.

**Example:**
```
L1 1 0 1u
L2 3 4 5u
K1 L1 L2 0.6
```

### Voltage-controlled switch
**General syntax:**

`S<string> n+ n- ns+ ns- <model_id>`

* `n+` and `n-` are the nodes corresponding to the output port, where the switch opens and closes the connection.
* `ns+` and `ns-` are the nodes corresponding to the driving port, where the voltage setting the switch status is read.
* `model_id` is the model describing the switch operation. Notice that even if an ideal switch is a (piece-wise) linear element, its model implementation may not be, depending on the implementation details of the transition region.

## Independent sources

### Voltage source

**General syntax:**

`v<string> n1 n2 [type=vdc vdc=float] [type=vac vac=float] [type=....]`

Where the third type (if added) is one of:
* Sinusoidal source:
`type=sin vo=<float> va=<float> freq=<float> td=<float> theta=<float>`
* Exp. source
`type=exp v1=<float> v2=float td1=float tau1=<float> td2=<float> tau2=<float>`
* Pulsed source
`type=pulse v1=<float> v2=<float> td=<float> tr=<float> tf=<float> pw=<float> per=<float>`

### Current source
**General syntax:**

`i<string> n1 n2 [type=idc idc=float] [type=iac iac=float] [type=....]`

The declaration of the time variant part is the same as stated above for voltage sources, except that `vo` becomes `io`, `va` becomes `ia` and so on.

## Dependent sources

### Voltage-controlled voltage source (vcvs)
**General syntax:**

`E<string> n+ n- ns+ ns- <value>`

* `n+` and `n-` are the nodes corresponding to the output port, where the voltage is forced.
* `ns+` and `ns-` are the nodes corresponding to the driving port, where the voltage is read.
* `value` is the proportionality factor, ie: `V(n+) - V(n-) = value*[V(sn+) - V(sn-)]`.

### Voltage-controlled current source (vccs)

**General syntax:**

`G<string> n+ n- ns+ ns- <value>`

* `n+` and `n-` are the nodes corresponding to the output port, where the current is forced.
* `ns+` and `ns-` are the nodes corresponding to the driving port, where the voltage is read.
* `value` is the proportionality factor, ie: `I(n+,n-) = value*[V(sn+) - V(sn-)]`.

## Non-linear elements

The simulator has a few non-linear components built-in. Others may easily be added as external modules.

### Diode

**General syntax:**

`D<string> N+ N- <model_id> [<AREA=float> <T=float> <IC=float> <OFF=boolean>]`

**Parameters:**

* `N+`: anode.
* `N-`: cathode.
* `<model_id>`: the ID of the diode model.
* `AREA`: The area of the PN junction.
* `T`: the temperature of operation, if different from the circuit temperature.
* `IC`: initial condition statement (voltage).
* `OFF`: Consider the diode to be initially off in transient analyses.

### MOS Transistor

**General syntax:**

`M<string> nd ng ns nb <model_id> w=<float> l=<float>`

**Parameters:**

A MOS device declaration requires:
 * `nd`: the drain node.
 * `ng`: the gate node.
 * `ns`: the source node.
 * `nb`: the bulk node.
 * `model_id`: this is a string that links this device to a `.model` declaration in the netlist. The model is actually responsible of the operation of the device.
 * `w`: gate width, in meters.
 * `l`: gate length, in meters.

## User-defined elements

**General syntax:**

`Y<X> <n1> <n2> module=<module_name> type=<type> [<param1>=<value1> ...]`

Ahkab can parse user-defined elements. In order for this to work, you should write a Python module that supplies the element class. The simulator will attempt to load the module `<module_name>` and it will then look for a class named `<type>` within.

See doc(netlist_parser.parse_elem_user_defined) for further information.

## Other

### Subcircuit calls

**General syntax:**

`X<string> name=<subckt_label> [<subckt_node1>=<node_a> <subckt_node2>=<node_b> ... ]`

Insert a subcircuit, connected as specified.

All nodes in the subcircuit specification must be connected to a circuit node. The call can be placed before or after the corresponding .subckt directive.
# Device models

## Rudimentary EKV 3.0 MOS model

**General syntax:**

`.model ekv <model_id> TYPE=<n/p> [TNOM=<float> COX=<float> GAMMA=<float> NSUB=<float> PHI=<float> VTO=<float> KP=<float> TOX=<float> VFB=<float> U0=<float> TCV=<float> BEX=<float>]`

The EKV model was developed by Matthias Bucher, Christophe Lallement, Christian Enz, Fabien Théodoloz, François Krummenacher at the Electronics Laboratories, Swiss Federal Institute of Technology (EPFL), Lausanne, Switzerland.

It is described here:
2.6 - http://legwww.epfl.ch/ekv/pdf/ekv_v262.pdf
3.0 - http://www.nsti.org/publications/MSM/2002/pdf/346.pdf

The authors are in no way responsible for any bug that is (very likely) present in my implementation. :)

The model is missing:
 * *channel length modulation*
 * complex mobility reduction
 * RSCE
 * transcapacitances
 * quasistatic implementation

It does identify weak, moderate and strong inversion zones, it is fully symmetrical, it treats N and P devices equally.

## Square-law MOS model

**General syntax:**

`.model mosq <model_id> TYPE=<n/p> [TNOM=<float> COX=<float> GAMMA=<float> NSUB=<float> PHI=<float> VTO=<float> KP=<float> TOX=<float> VFB=<float> U0=<float> TCV=<float> BEX=<float>]`

This is a square-law MOS model without velocity saturation (and second order effects like punch-through and such).

## DIODE model
**General syntax:**

`.model diode <model_id> [IS=<float> N=<float> ISR=<float> NR=<float> RS=<float> CJ0=<float> M=<float> VJ=<float> FC=<float> CP=<float> TT=<float> BV=<float> IBV=<float> KF=<float> AF=<float> FFE=<float> TEMP=<float> XTI=<float> EG=<float> TBV=<float> TRS=<float> TTT1=<float> TTT2=<float> TM1=<float> TM2=<float>]`

The diode model implements the [Shockley diode equation](http://en.wikipedia.org/wiki/Shockley_diode_equation#Shockley_diode_equation). Currently the capacitance modeling part is missing.

The most important parameters are:

| *Parameter* | *Default value* | *Description* |
|:---|---:|:---|
| IS | 1e-14  A | Specific current |
| N | 1.0 | Emission coefficient |
| ISR | 0.0 A | Recombination current |
|NR | 2.0 | Recombination coefficient |
| RS | 0.0 ohm | Series resistance per unit area |

please refer to the SPICE documentation and the `diode.py` file for the others.

## TANH(x)-shaped switch model

This model implements a voltage-controlled switch where the transition is modeled with a tanh(x) characteristic.

**General syntax:**

There are two possible syntaxes:

`.model SW <model_id> VT=<float> VH=<float> RON=<float> ROFF=<float>`

`.model SW <model_id> VON=<float> VOFF=<float> RON=<float> ROFF=<float>`

Hysteresis is supported through the parameter `VH`. When set, the two thresholds become `VT+VH` and `VT-VH` (distance `2*VH`!).

When `VON` and `VOFF` are specified instead of `VT` and `VH`, the latter two are set from the former according to the relationships:

* `VT = (VON-VOFF)/2 + VOFF`
* `VH = 1e-3*VT`

**Parameters and default values:**

| *Parameter* | *Default value* | *Description* | *Restrictions* |
|:---|---:|:---|:---|
| VT | 0 V | Threshold voltage ||
| VH | 0 V | Hysteresis voltage |Must be positive|
| RON | 1 ohm | ON-state resistance |Must be non-zero|
| ROFF | 1/gmin | OFF-state resistance |Must be non-zero|

# Types of analyses

## Operating point (OP)

This analysis tries to find a DC solution through a pseudo Newthon Rahpson (NR) iteration method.

**General syntax:**

`.op [guess=<bool> ic_label=<string>]`

**Parameters:**

* `guess`: Set `guess` to `False` to disable the initial guess algorithm.
* `ic_label`: the ID of an initial condition (IC) to be used to as initial guess. This may be useful for particularly troublesome circuits.

**Notes:**

* A non-linear circuit may have zero, a discrete number or infinite OPs. Which one is found depends on the circuit and on the initial guess supplied to the method.

* The program has an algorithm built in that tries to generate a "smart" initial guess to speed up convergence. When that fails, or is disabled from command line (see --help), the initial guess is set to all zeros.

The user may supply a better guess, if known. This can be done adding a .ic directive somewhere in the netlist file and setting `guess=<ic_label>` where `<ic_label>` matches the .ic's `name=<ic_label>`.

The `t = 0` value is automatically added as dc value to every time-variant independent source without a explicit dc value.

## DC sweep

Performs a DC sweep.

**General syntax:**

`.DC src=<string> start=<float> stop=<float> step=<float> [type=<string>]`

**Parameters:**

 * `src`: the id of the source to be swept (`V12`, `Ibias` etc...). Only independent current and voltage sources may be specified here.
 * `start`: start value.
 * `stop`: stop value.
 * `type`: select either a linear (`"LIN"`, the default) or logarithmic (`"LOG"`) sweep.
 * `step`: sets the value of the source from an iteration (k) to the next (k+1):
   * if `type=log`, S(k+1) = S(k)*step
   * if `type=linear`, S(k+1) = S(k) + step

## Transient analysis

Performs a transient analysis.

**General syntax:**

`.TRAN tstep=<float> tstop=<float> [tstart=<float> uic=0/1/2/3 [ic_label=<string>] method=<string>]`

**Parameters:**

* `tstep`: the initial step, which will never be exceeded. By default, the program will try to adjust it to keep the estimate error within bounds.
* `tstop`: stop time.
* `tstart`: the starting point, defaults to zero.
* `UIC`: a flag meaning Use Initial Conditions. It is used to specify the state of the circuit at time `t = tstart`.  Possible values are `0`, `1`, `2` or `3`, which have the following meanings:
  * `uic=0`: all node voltages and currents through v/h/e/sources will be assumed to be zero at `t = tstart`. This is the default.
  * `uic=1`: the status at `t = tstart` is the last result from a previously computed OP analysis.
  * `uic=2`: the status at `t = tstart` is the last result from a OP analysis, corrected setting the values of currents through inductors and voltages on capacitors specified in their `ic=<float>` parameter. Note that it may not be possible to satisfy all conditions at the same time. Conflicts will result in interpolations. Checking is recommended running the simulator at full verbosity.
  * `uic=3`: Load a user supplied ic. This requires a `.ic` directive somewhere in the netlist and the `.ic`'s name and `ic_label` must match.
* `method`: the integration method to be used in the transient analysis. Built-in methods are: `implicit_euler`, `trap`, `gear2`, `gear3`, `gear4`, `gear5` and `gear6`. Defaults to `trap`. May be overridden by the value specified on the command line with the option: ` -t METHOD` or ` --tran-method=METHOD`.

**Notes:**

* High order methods are slower per iteration, but they often can afford a longer step with comparable error, hence they are actually faster in many cases.

* If a transient analysis stops because of a step size too small, use a low order method (ie/trap) and set ` --t-max-nr` to a high value (eg 1000).

## AC

Performs an AC analysis.

**General syntax:**

`.AC start=<float> stop=<float> nsteps=<int> [type=<string>]`

**Parameters:**

 * `start`: the start _angular_ _frequency_ of the sweep,
 * `stop`: the final angular frequency,
 * `nsteps`: the number of intervals to be used to discretize the frequency interval,
 * `type`: an optional flag to select a logarithmic (`"LOG"`, the default) or a linear sweep (`"LIN"`).

**Note:**

If the circuit is non-linear, a successful Operating Point (OP) is required to linearize the circuit. If none is available, an OP analysis will be initiated.


## Periodic Steady State

A PSS analysis tries to determine the periodic steady state (PSS) solution of the circuit.

**General syntax:**

`.PSS period=n [points=<int> step=<int> method=<string> autonomous=<bool>]`

**Parameters:**

 * `period`: the period of the solution. To be specified only in not autonomous circuits (which are somehow clocked).
 * `points`: Set the numer of point many time points to use to discretize the solution. If step is set, this is automatically computed.
 * `step`: Time step on the period. If points is set, this is automatically computed.
 * `method`: the PSS algorithm to be employed. Options are: `"shooting"` (default) and `"brute-force"`.
 * `autonomous`: If set to `True` currently the simulator halts, autonomous circuits are not supported.

 **Note:**

 Autonomous circuits are not supported, yet.


## Symbolic small-signal and Transfer function

Performs a small-signal analysis of the circuit, optionally including AC elements and transistors output resistances (slows down the solution).

**General syntax:**

`.symbolic [tf=<source_name> ac=bool r0s=<bool>]`

**Parameters:**

  * `tf`: Specify here the source ID to calculate transfer functions in the Laplace domain, having as input `<source_name>`. If the source is specified, all results are differentiated with respect to the source value.
  * `ac`: If set to True, capacitors and inductors will be included. Defaults to False to speed up complex circuits.
  * `r0s`: If set to `True`, the equivalent output resistances of the transistors (r0s = 1/gds) will be taken into account.

Results are printed to stdout.

**Notes:**

* In the results, the imaginary unit is shown as `I`, the angular frequency as `w`.

* We rely on the excellent sympy library for symbolic computations. The library is under development and might take a long time to solve medium-big netlists. Improvements are on their way, meanwhile: please be patient and specify your circuits smartly to reduce the number of equations.

# Other directives

## End

Force the parser to stop reading the netlist.

**General syntax:**

`.end`

**Note:**

Everything after this line is disregarded.

## Ends

Marks the end of a subcircuit block.

**General syntax:**

`.ends`


## Ic

The specification of a state of the circuit.

**General syntax:**

`.ic name=<ic_label> [v(<node>)=<value> i(<element_name>)=<value> ... ]`

Every node voltage or current (through appropriate elements) may be specified. If not set, it will be set to `0`.

Notice that setting a inappropriate or inconsistent ic will create convergence problems.

**Note:**

To use a ic in a transient analysis, set '`UIC=3`' and '`IC_LABEL=<ic_label>`'.

## Include

`.include <filename>`

Include a file. It's equivalent to copy & paste the contents of the file to the bottom of the netlist.

## Subckt

`.subckt <subckt_label> [node1 node2 ... ]`

Subcircuits are netlist block that may be called anywhere in the circuit using a subckt call. They can have other subckt calls within - but beware of recursively calling the same subcircuit!

They can hold other directives, but the placement of the directive doesn't change its meaning (ie if you add a .op line in the subcircuit or outside of it it's the same).

They can't be nested and have to be ended by a `.ends` directive.

## Plot

Plot the results! The plot will be saved to a local 'PNG' file.

`.plot simulation_type=<string> [variable1 variable2 ... ]`

**Parameters:**

 * `simulation_type`:  which simulation from which the data is to be plotted. Currently the available options are `"tran"`, `"pss"`, `"ac"` and `"dc"`.
 * `variable`**N** might be:
   * a voltage, syntax `V(<node>)` or `V(<node2>, <node1>)`, where the second will plot the difference of the node voltages `V(<node2>)` and `V(<node1>)`. Eg `V(in)` or `V(2,1)`.
   * a current, syntax `I(<source name>)`, eg. `I(V2)` or `I(Vsupply)`.

**Note:**

Plotting is possible only if matplotlib is available.
