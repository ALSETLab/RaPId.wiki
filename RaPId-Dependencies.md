## Introduction
RaPId toolbox is dependent on using FMUs to simulate the system and modify the system's parameters. Therefore the following dependencies and compability issues therefore exists.
## Software requirements
RaPId has the following software requirements:

1. Matlab (only versions from 2011b are supported)
2. FMI Toolbox ([Modelon](http://www.modelon.com/products/fmi-toolbox-for-matlab/))
3. Simulink (optional, possible to use Matlab ODE-solvers)
3. The following optional toolboxes (to take advantage of all algorithms):
  + Optimization Toolbox (optional)
  + Global Optimization Toolbox (optional)
  + Statistics Toolbox (optional)
  + Signal Processing Toolbox (optional)
  + Image Processing Toolbox (optional)

## FMU compatbility

1. There must exist a DLL-file for the FMU corresponding to the computer architecture that Matlab and/or simulink is using, i.e. 64-bit DLL for a 64-bit version of Matlab and vice versa for 32-bit Matlab.
2. The DLL-files are created when the FMU is exported, **be aware that some tools only support 32-bit FMU exported for now - if you are using these tools you will only be able to use 32-bit Matlab**.
3. RaPId Toolbox currently only use "Model Exchange" FMU (in the future this may be expanded to co-simulation).


## Current FMU compability chart for RaPId


| FMU-version \ Matlab-version | 64-bit Matlab R2015b | 32-bit Matlab 2012b |
| ----------------| ---------------- | ---------------- |
| Dymola 2016 32-bit | No | Yes<sup>[1](#foot1)</sup> |
| Dymola 2016 64-bit | Yes<sup>[1](#foot1)</sup><sup>[2](#foot2)</sup> | Yes<sup>[1](#foot1)</sup><sup>[2](#foot2)</sup> |
| JModelica.org | No | Yes |

<a name="foot1">1</a>: Dymola generated FMUs may, for some users, yield lower performance and/or crashes due to the licence checking at each simulation.<br>
<a name="foot2">2</a>: If the corresponding binary or binaries are selected in the FMI settings menu.
