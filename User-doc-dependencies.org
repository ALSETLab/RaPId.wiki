** Introduction
RaPId toolbox is dependent on using FMUs to simulate the system and modify the system's parameters. The following dependencies therefore exists:
1. RaPId requires that the following software is installed
+ Matlab (only versions from 2011b are supported)
+ FMI Toolbox ([[http://www.modelon.com/products/fmi-toolbox-for-matlab/]])
+ Optimization Toolbox (optional)
+ Global Optimization Toolbox (optional)
+ Statistics Toolbox (optional)
+ Signal Processing Toolbox (optional)
+ Image Processing Toolbox (optional)


2. There must exist a DLL-file for the FMU corresponding to the computer architecture that Matlab and/or simulink is using, i.e. 64-bit DLL for a 64-bit version of Matlab and vice versa for 32-bit Matlab. 
3. The DLL-files are created when the FMU is exported, *be aware that some tools only support 32-bit FMU exported for now - if you are using these tools you will only be able to use 32-bit Matlab*.
4. RaPId Toolbox currently only use "Model Exchange" FMU (in the future this may be expanded to co-simulation).


** Current compability chart for RaPId 
|FMU-version\Matlab-version| 64-bit Matlab R2015b | 32-bit Matlab 2012b |
|Dymola 2016 32-bit|No|Yes*|
|Dymola 2016 64-bit|Yes*|Yes*|
|JModelica.org|No|Yes|


*: Dymola generated FMUs may yield lower performance and/or crashes.